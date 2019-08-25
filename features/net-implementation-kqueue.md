
> This document is under progress ...

## KQueue

For Mac OS(Darwin) platform, it uses `kqueue`.

* [modules/darwin/net.cpp](https://github.com/luncliff/coroutine/blob/master/modules/darwin/net.cpp)


### Expect & Ensures

#### Socket

All expectations for socket object are same with [epoll based implementation](./net-implementation-epoll.md).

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
auto send_stream(uint64_t sd, io_buffer_t buffer, uint32_t flag,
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
