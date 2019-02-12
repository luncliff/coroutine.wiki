
> Socket I/O 함수들과 내부 구현에 대한 설명

## Feature Note

### User Code's Pattern

1회의 입출력 처리를 수행하는 경우, 사용자는 라이브러리를 다음과 같이 사용하여야 한다.

**라이브러리는 소켓 개체를 생성하는 함수를 제공하지 않는다**. 다만 제공받은 소켓 개체가 Non-block, Async 소켓일 것으로 기대하며, 그러한 경우에만 이하의 명세대로 동작한다.

```c++
auto user_io_coroutine(int64_t socket) -> some_return_type
{
    io_work_t work{};       // control block object
    buffer_view_t buf{};    // { byte*, size_t }
    endpoint_t remote{};

    // this is the only allowed usage pattern
    int64_t sz = co_await some_io_request(socket, remote, buf, work)
    if(sz == -1)
    {
        auto errc = work.error();   // errc will be same value
                                    // unless another request is made
        // ...
    }
    // ...
}

auto example_io_polling(bool& all_io_finished)
{
    using namespace std::chrono_literals;
    // ...
    while (all_io_finished == false)
        for (auto task : wait_io_tasks(10ms)) // timeout with <chrono>
            task.resume();
    // ...
}
```

#### 1 I/O Reqeust == 1 Coroutine

각각의 I/O 처리 Coroutine은 Sequential한 (`user_io_coroutine`와 같은) 형태로 작성되며, 라이브러리는 I/O 처리가 완료된 요청들을 바탕으로 해당 요청에 관련된 Coroutine들을 반환한다.

#### Continuation of I/O Request

사용자는 자신이 생성한 모든 I/O Coroutine들의 종료를 확인할 때까지 반복적으로 `wait_io_tasks`를 사용해 확인할 수 있다. `wait_io_tasks`는 0개 이상의 Coroutine Handle을 반환한다.


### `co_await`의 적용

Coroutine Proposal에 근거해 `co_await`가 적용된 코드는 아래와 같은 형태일 것이라 기대된다.

> **세부적인 코드는 Core Coroutine TS의 적용으로 인해 변경될 수 있다.**

```c++
auto user_io_coroutine(int64_t socket) -> some_return_type
{
    io_work_t work{};       // control block object
    buffer_view_t buf{};    // { byte*, size_t }
    endpoint_t remote{};

    // 1. make i/o request
    auto& op = some_io_request(socket, remote, buf, work);
    // 2. operation result is available?
    if(op.ready() == false) 
    {
        op.suspend();   // 3. prepare suspension
        // ---- suspend point ----
    }
    // ---- resumed after i/o processing ----

    int64_t sz = op.resume();   // 4. i/o result is now available
    if(sz == -1)
    {
        auto errc = work.error();   // errc can be fetched multiple times
                                    // unless another request is made
        // ...
    }
}
```

결과적으로 위의 주석과 같이, 1회의 입출력에는 최대 4개의 함수가 관여한다.

  1. I/O 요청 생성
  2. I/O 요청 상태 검사
  3. I/O 완료 시점까지 중단하기 위한 처리 수행
  4. I/O 결과를 획득

라이브러리 함수들의 호출 절차는 1~4 순서로 수행되어야만 하며, 이 호출 순서가 변경된 경우의 동작은 정의하지 않는다 (undefined). 

## Overlapped I/O

Windows API 에서는 Overlapped I/O + Completion Routine을 사용하여 구현되었다.

### Expect & Ensures

내부적으로 Winsock API 초기화와 해제를 수행하지 않는다. 사용자는 이 라이브러리를 사용하기에 앞서 `WSAStartup`를 호출하고, 더 이상 사용하지 않는 시점에는 `WSACleanup`을 호출해야 한다.

```c++

WSADATA wsa_data{};

// global final action with GSL(Guideline Support Library)
auto ensure_net_api_release = gsl::finally([]() noexcept {
    // check and release
    if (wsa_data.wVersion != 0)
        ::WSACleanup();

    wsa_data.wVersion = 0;
});

void load_network_api() noexcept(false)
{
    using namespace std;
    if (wsa_data.wVersion) // already initialized
        return;

    // init version 2.2
    if (::WSAStartup(MAKEWORD(2, 2), &wsa_data))
    {
        auto errc = WSAGetLastError();
        throw system_error{errc, system_category(), "WSAStartup"};
    }
}
```

#### Socket

라이브러리가 실행인자로 전달받는 소켓 개체는 비동기 입출력이 가능(`WSA_FLAG_OVERLAPPED`)해야 한다. 

```c++
int64_t socket_create(const addrinfo& hint)
{
    // use address hint in test class
    int64_t sd = ::WSASocketW(hint.ai_family, 
                              hint.ai_socktype,
                              hint.ai_protocol,
                              nullptr, 0,
                              WSA_FLAG_OVERLAPPED);
    if (sd == INVALID_SOCKET)
        fail_with_error_message(WSAGetLastError());

    return sd;
}
```

라이브러리는 사용중인 `SOCKET` 개체가 해제되는 경우, 아래와 같은 방법을 따른다고 전제한다.

```c++
void socket_close(int64_t sd)
{
    shutdown(sd, SD_BOTH);
    closesocket(sd);
}
```

#### Control Flow and Data

각 인터페이스 함수들에 해당하는 시스템 함수 집합은 아래 표와 같다.

| interface     | internal      |
|:--------------|:--------------|
| `send_to`     | `WSASendTo`   |
| `recv_from`   | `WSARecvFrom` |
| `send_stream` | `WSASend`     |
| `recv_stream` | `WSARecv`     |


`io_work_t`는 `OVERLAPPED` 구조체를 포함한다.

```c++
struct io_work_t : public OVERLAPPED
{
    coroutine_task_t task{};
    buffer_view_t buffer{};
    union {
        sockaddr* addr{};
        sockaddr_in6* from6;
        const sockaddr_in6* to6;
        sockaddr_in* from;
        const sockaddr_in* to;
    };
};
```

내부적으로 Completion Routine 호출을 사용하여 I/O Coroutine들을 재개(resume)하기 때문에,  
Windows 구현에서 `wait_io_tasks`는 언제나 0개의 Coroutine Handle을 반환한다.

### Concurrent I/O control

  1. I/O Request
  2. I/O Progress Check
  3. I/O Suspend
  4. I/O Resume
  
#### Request

실제 Request는 발생하지 않으며, 사용자가 전달한 실행인자(argument)들을 Winsock API에 맞게 변환하는 작업을 수행한다.

```c++
auto send_to(uint64_t sd, const sockaddr_in6& remote, buffer_view_t buffer,
             io_work_t& work) noexcept(false) -> io_send_to&
{
    static_assert(sizeof(SOCKET) == sizeof(uint64_t));
    static_assert(sizeof(HANDLE) == sizeof(SOCKET));

    work.buffer = buffer;
    work.to6 = std::addressof(remote);
    work.Internal = sd;
    work.InternalHigh = sizeof(remote);

    // lead to co_await operations with `io_send_to` type
    return *reinterpret_cast<io_send_to*>(std::addressof(work));
}
```

#### Progress Check

다른 플랫폼과 달리 언제나 Suspend 절차로 연결된다.

```c++
bool io_work_t::ready() const noexcept
{
    return false; // trigger `await_suspend`
}
```

#### Suspend

Coroutine Handle이 생성된 이후에 I/O 요청을 발생시킨다. 현재 버전에서는 단순한 사용자 코드를 강제하기 위해서 Scatter/Gather를 지원하지 않는다.

```c++
void io_send_to::suspend(coroutine_task_t rh) noexcept(false)
{
    const auto addrlen = gsl::narrow_cast<socklen_t>(InternalHigh);
    const auto flag = DWORD{0};
    const auto sd = gsl::narrow_cast<SOCKET>(Internal);
    auto bufs = make_wsa_buf(buffer);

    task = rh; // coroutine for the i/o callback

    ::WSASendTo(sd, &bufs, 1,                 //
                nullptr, flag, addr, addrlen, //
                zero_overlapped(this), onWorkDone);

    const auto ec = WSAGetLastError();
    if (ec == NO_ERROR || ec == ERROR_IO_PENDING)
        return; // ok. expected for async i/o

    throw std::system_error{ec, std::system_category(), "WSASendTo"};
}

int64_t io_send_to::resume() noexcept
{
    return gsl::narrow_cast<int64_t>(InternalHigh);
}
```

#### Resume (by Completion Routine)

I/O가 완료된 이후, 해당 I/O Coroutine은 Completion Routine에 의해서 resume된다. resume 하기에 앞서 필요한 정보는 io_work로 전달된다.

```c++
void CALLBACK onWorkDone(DWORD errc, DWORD sz,
                         LPWSAOVERLAPPED pover,
                         DWORD flags) noexcept
{
    UNREFERENCED_PARAMETER(flags);
    io_work_t* work = reinterpret_cast<io_work_t*>(pover);

    work->Internal = errc;   // -> return of `await_resume()`
    work->InternalHigh = sz; // -> return of `work.error()`

    work->task.resume();
}
```

> 보통의 경우 `Internal, InternalHigh`는 `errc`, `sz`와 동일한 값을 가지고 있다. 다만 이를 Completion Routine에서 확실히 할 뿐이다. (x64 기준)

### Limitations

현재 버전에서 라이브러리는 진행중인 I/O에 대한 cancel 처리를 지원하지 않는다.


## Epoll

Linux API 에서는 Epoll을 사용하여 구현되었다.

### Expect & Ensures

#### Socket

라이브러리가 실행인자로 전달받는 소켓 개체는 비동기 입출력(`O_NONBLOCK`)이 가능해야 한다. 

```c++
int64_t socket_create(const addrinfo& hint)
{
    int64_t sd = socket(hint.ai_family, 
                        hint.ai_socktype, 
                        hint.ai_protocol);
    if (sd == -1)
        FAIL(strerror(errno));
    return sd;
}

void socket_set_option_nonblock(int64_t sd)
{
    // make non-block/async
    REQUIRE(fcntl(sd, F_SETFL, O_NONBLOCK | O_ASYNC) != -1);
}
```

라이브러리는 사용중인 `socket` 개체가 해제되는 경우, 아래와 같은 방법을 따른다고 전제한다.

```c++
void socket_close(int64_t sd)
{
    shutdown(sd, SHUT_RDWR);
    close(sd);
}
```

#### Control Flow and Data

각 인터페이스 함수들에 해당하는 시스템 함수 집합은 아래 표와 같다.

| interface         | internal                                  |
|:------------------|:------------------------------------------|
| `send_to`         | `epoll_ctl`, `sendto`                     |
| `recv_from`       | `epoll_ctl`, `recvfrom`                   |
| `send_stream`     | `epoll_ctl`, `send`                       |
| `recv_stream`     | `epoll_ctl`, `recv`                       |
| `wait_io_tasks`   | `epoll_wait`, `epoll_create1`, `close`    |

### Concurrent I/O control

  1. I/O Request
  2. I/O Progress Check
  3. I/O Suspend
  4. I/O Polling and Resume

#### Request 

이 과정은 Windows, MacOS 구현과 동일한 방법을 사용한다.

```c++
auto recv_from(uint64_t sd, sockaddr_in6& remote, buffer_view_t buffer,
               io_work_t& work) noexcept(false) -> io_recv_from&
{
    work.sd = sd;
    work.from6 = addressof(remote);
    work.addrlen = sizeof(sockaddr_in6);
    work.buffer = buffer;
    return *reinterpret_cast<io_recv_from*>(addressof(work));
}
```

#### Progress Check

현재는 매 요청마다 `fcntl`을 사용해 non blocking을 검사하는 방법을 사용하고 있다.
이는 사용자 실수에 의해 blocking socket이 전달된 경우에 대응하기 위함이며, 이 경우 suspend를 사용하지 않으므로 epoll 인터페이스를 거치지 않도록 설계되었다.

```c++
bool io_work_t::ready() const noexcept
{
    // non blocking operation is expected
    // going to suspend
    if (fcntl(sd, F_GETFL, 0) & O_NONBLOCK)
        return false;

    // not configured. return true
    // and bypass the epoll
    return true;
}
```

#### Suspend

Non blocking socket에 대한 I/O 요청이 suspend를 수행하면, 이후 resume을 위한 Coroutine Handle은 user data로써 epoll에 전달된다.
현재 진행중인 `recv`가 있을 때 추가적인 `recv` 요청이 발생한 경우, 라이브러리는 **진행중인 I/O에 대한 cancel 요청을 수행하지 않는다**.

```c++
struct event_data_t
{
    int fd;
    const size_t capacity;
    unique_ptr<epoll_event[]> events;

    // ...
    void try_add(uint64_t sd, epoll_event& req) noexcept(false)
    {
        int op = EPOLL_CTL_ADD, ec = 0;
    TRY_OP:
        ec = epoll_ctl(fd, op, sd, &req);
        if (ec == 0)
            return;
        if (errno == EEXIST)
        {
            op = EPOLL_CTL_MOD; // already exists. try with modification
            goto TRY_OP;
        }

        throw system_error{errno, system_category(), "epoll_ctl"};
    }
};

void io_recv_from::suspend(coroutine_task_t rh) noexcept(false)
{
    errc = 0;

    epoll_event req{};
    req.events = EPOLLIN | EPOLLONESHOT | EPOLLET;
    req.data.ptr = rh.address();

    inbound.try_add(sd, req); // throws if epoll_ctl fails
}
```

#### Polling and Resume

epoll 인터페이스를 사용하는 경우, file에 하나의 event(즉, data)만을 binding 할 수 있기 때문에 `send`, `send_to`를 위한 inbound와 `recv`, `recv_from`을 위한 outbound를 구분하여 polling을 수행한다.

```c++
event_data_t inbound{}, outbound{};

auto wait_io_tasks(nanoseconds timeout) noexcept(false)
    -> enumerable<coroutine_task_t>
{
    const int half_time = duration_cast<milliseconds>(timeout).count() / 2;

    for (auto coro : inbound.wait(half_time))
        co_yield coro;
    for (auto coro : outbound.wait(half_time))
        co_yield coro;
}
```

### Limitations

현재 버전에서 라이브러리는 진행중인 I/O에 대한 cancel 처리를 지원하지 않는다.

## Kqueue

### Expect & Ensures

#### Socket

Socket에 대한 기대사항은 Epoll 기반 구현과 동일하다.

#### Control Flow and Data

각 인터페이스 함수들에 해당하는 시스템 함수 집합은 아래 표와 같다.

| interface         | internal                          |
|:------------------|:----------------------------------|
| `send_to`         | `kevent64`, `sendto`              |
| `recv_from`       | `kevent64`, `recvfrom`            |
| `send_stream`     | `kevent64`, `send`                |
| `recv_stream`     | `kevent64`, `recv`                |
| `wait_io_tasks`   | `kqueue`, `kevent64`, `close`     |

### Concurrent I/O control

  1. I/O Request
  2. I/O Progress Check
  3. I/O Suspend
  4. I/O Polling and Resume

#### Request 

argument copy(packing)

```c++
auto send_stream(uint64_t sd, buffer_view_t buffer, uint32_t flag,
                 io_work_t& work) noexcept(false) -> io_send&
{
    static_assert(sizeof(socklen_t) == sizeof(uint32_t));

    work.sd = sd;
    work.addrlen = flag;
    work.buffer = buffer;
    return *reinterpret_cast<io_send*>(addressof(work));
}
```

#### Progress Check

이 구현은 Linux의 epoll과 동일하다. 사용자의 실수로 blocking socket이 전달된 경우에 kqueue 인터페이스를 사용하지 않는다.

```c++
bool io_work_t::ready() const noexcept
{
    // non blocking operation is expected
    // going to suspend
    if (fcntl(sd, F_GETFL, 0) & O_NONBLOCK)
        return false;

    // not configured. return true
    // and bypass to the blocking I/O
    return true;
}

uint32_t io_work_t::error() const noexcept
{
    return errc;
}
```

#### Suspend

Coroutine Handle을 사용자 데이터로 하지 않고 `io_work`를 전달한다. I/O 요청은 1회성으로 전달된다.

```c++
void io_send::suspend(coroutine_task_t rh) noexcept(false)
{
    static_assert(sizeof(void*) <= sizeof(uint64_t));
    task = rh;

    // one-shot, write registration (edge-trigger)
    kevent64_s req{};
    req.ident = sd;
    req.filter = EVFILT_WRITE;
    req.flags = EV_ADD | EV_ENABLE | EV_ONESHOT;
    req.fflags = 0;
    req.data = 0;
    req.udata = reinterpret_cast<uint64_t>(static_cast<io_work_t*>(this));

    auto ec = kevent64(kq.fd, &req, 1, // change
                       nullptr, 0, 0, nullptr);
    if (ec == -1)
        throw system_error{errno, system_category(), "kevent64"};
}
```

#### Polling and Resume

`wait_io_tasks`는 단순히 `kevent64`에서 반환한 사용자 데이터(`io_work`)에 저장된 Coroutine Handle들을 차례로 가져온다. 현재는 `kevent64`에서 제공하는 추가 정보를 전달하지 않고, 전달하기 위한 수 있는 구조만을 유지한다.

```c++
struct kqueue_data_t
{
    int fd;
    const size_t capacity;
    unique_ptr<kevent64_s[]> events;
    // ...
};

kqueue_data_t kq{};

auto wait_io_tasks(nanoseconds timeout) noexcept(false)
    -> enumerable<coroutine_task_t>
{
    timespec ts{};
    const auto sec = duration_cast<seconds>(timeout);
    ts.tv_sec = sec.count();
    ts.tv_nsec = (timeout - sec).count();

    // wait for events ...
    auto count = kevent64(kq.fd, nullptr, 0,            //
                          kq.events.get(), kq.capacity, //
                          0, &ts);
    if (count == -1)
        throw system_error{errno, system_category(), "kevent64"};

    for (auto i = 0; i < count; ++i)
    {
        auto& ev = kq.events[i];
        auto& work = *reinterpret_cast<io_work_t*>(ev.udata);
        // need to pass error information from
        // kevent to io_work
        co_yield work.task;
    }
}
```

사용자 코드에서 resume이 호출된 후 실제 I/O 결과 획득이 발생한다.

```c++
int64_t io_send::resume() noexcept
{
    const auto flag = addrlen;
    const auto sz = send(sd, buffer.data(), buffer.size_bytes(), flag);
    errc = sz < 0 ? errno : 0; // -> io_work::error
    return sz;
}
```

### Limitations

현재 버전에서 라이브러리는 진행중인 I/O에 대한 cancel 처리를 지원하지 않는다.
