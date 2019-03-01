
The document explains implementation of the socket I/O functions

### See Also

* feature: [Async Socket API](https://github.com/luncliff/coroutine/wiki/Async-Socket-API.eng)

### Type Declarations

```c++
#include <experimental/coroutine> // or <coroutine/frame.h>
#include <gsl/gsl>

using coroutine_task_t = std::experimental::coroutine_handle<void>;
using buffer_view_t = gsl::span<gsl::byte>;

union endpoint_t final {
    sockaddr_storage    storage{};
    sockaddr            addr;
    sockaddr_in         in4;
    sockaddr_in6        in6;
};
```

### Code generation from `co_await`

According to the coroutine proposal, code generation from `co_await` operator will be like the following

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

Eventually, 4 functions participate in each request.

  1. I/O Request
  2. I/O Progress Check
  3. I/O Suspend
  4. I/O Resume

The library functions works as expectd if and only if they are invoked in the order. The other case their behavior is undefined.

## [Winsock Overlapped I/O](https://github.com/luncliff/coroutine/blob/1.4/modules/windows/net.cpp)

Overlapped I/O + Completion Routine

### Expect & Ensures

The library doesn't initialize/release Winsock API.  
User code **must** invoke `WSAStartup` and `WSACleanup`.

#### Socket

socket object for the argument must be `WSA_FLAG_OVERLAPPED` flagged.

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

The library assumes that `SOCKET` will be destroyed like the following code.

```c++
void socket_close(int64_t sd)
{
    shutdown(sd, SD_BOTH);
    closesocket(sd);
}
```

#### Control Flow and Data

The table shows all system calls that are used for each interface functions.

| Interface     | Internal      |
|:--------------|:--------------|
| `send_to`     | `WSASendTo`   |
| `recv_from`   | `WSARecvFrom` |
| `send_stream` | `WSASend`     |
| `recv_stream` | `WSARecv`     |


`io_work_t` containes [`OVERLAPPED` struct](https://docs.microsoft.com/en-us/windows/desktop/api/minwinbase/ns-minwinbase-_overlapped). 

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

Since it uses completion routine to resume I/O coroutines,  
`wait_io_tasks` will always return 0 coroutine handle.

```c++
// file: <coroutine/net.h>

// - Note
//      This function is only non-windows platform.
//      Over windows api, it always yields nothing.
auto wait_io_tasks(std::chrono::nanoseconds timeout) noexcept(false)
    -> enumerable<coroutine_task_t>;
```

### Concurrent I/O control

  1. I/O Request
  2. I/O Progress Check
  3. I/O Suspend
  4. I/O Resume
  
#### Request

The interface function converts given arguments to invoke Winsock API.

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

Always leads to suspend procedure.

```c++
bool io_work_t::ready() const noexcept
{
    return false; // trigger `await_suspend`
}
```

#### Suspend

Actual request comes after `coroutine_handle` is forwarded.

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

Completion routine resumes its coroutine frame. `io_work` works as a receiver for the operation results.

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

In general(x64), `Internal` and `InternalHigh` already have same value with `errc`, `sz`. The routine just ensures it.

### Limitations

Current version doesn't provide interface for I/O cancel.


## [Epoll](https://github.com/luncliff/coroutine/blob/1.4/modules/linux/net.cpp)

For Linux platform, it uses `epoll`.

### Expect & Ensures

#### Socket

Socket object for the argument must be `O_NONBLOCK` flagged.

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

The library assumes that all socket descriptors will be destroyed like the following code.

```c++
void socket_close(int64_t sd)
{
    shutdown(sd, SHUT_RDWR);
    close(sd);
}
```

#### Control Flow and Data

The table shows all system calls that are used for each interface functions.

| Interface         | Internal                                  |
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

This step works just like Winsock based implementation.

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

`fcntl` checks the socket's flag for non blocking. If the socket is not flagged non-block, `co_await` will bypass the suspend step(which uses `epoll`) and it will directed to blocking I/O.

```c++
bool io_work_t::ready() const noexcept
{
    // non blocking operation is expected
    // going to suspend
    if (fcntl(sd, F_GETFL, 0) & O_NONBLOCK)
        return false;

    // not configured. return true and bypass the epoll
    return true;
}
```

#### Suspend

`coroutine_handle` becomes user data of epoll event.  
However, **if there is a pending `recv`, another `recv` request won't cancel the previous one**. Therefore user have to be cautious about managing pending operations for the socket.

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

Since only 1 event can be bound for a file descriptor, the implementation separates inbound and outbound. `send`, `send_to` uses inbound and `recv`, `recv_from` uses the other. `wait_io_tasks` function polls both like the following code.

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

Current version doesn't provide interface for I/O cancel.

## [Kqueue](https://github.com/luncliff/coroutine/blob/1.4/modules/darwin/net.cpp)

For Mac OS(Darwin) platform, it uses `kqueue`.

### Expect & Ensures

#### Socket

All expectations for socket object are same with [epoll based implementation]().

#### Control Flow and Data

The table shows all system calls that are used for each interface functions.

| Interface         | Internal                          |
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

It performs argument copy(packing)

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

The implementation equals to the case of `epoll`. If the socket is not `O_NONBLOCK` flagged, it won't use kqueue API.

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

Every requests will be one shot requests.  
Unlike `epoll` based implementation, it uses `io_work` for user data.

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

`wait_io_tasks` yields iterates `kevent64` list. Each of their user data(`io_work`) holds `coroutine_handle`, so the functuon yields them one by one. Current version doesn't use additional information in `kevent64`, but the structure will be maintained to deliver it on demand.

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

resume operations perform actual i/o request and acquire its result.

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

Current version doesn't provide interface for I/O cancel.
