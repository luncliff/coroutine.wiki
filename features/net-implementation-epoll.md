
> This document is under progress ...

## Epoll

For Linux platform, it uses `epoll`.

* [modules/linux/net.cpp](https://github.com/luncliff/coroutine/blob/master/modules/linux/net.cpp)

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
auto recv_from(uint64_t sd, sockaddr_in6& remote, io_buffer_t buffer,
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
