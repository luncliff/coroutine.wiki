
> This document is under progress ...

Coroutine + Socket Overlapped I/O + Completion Routine

### See Also

* CppCon 2017 : Gor Nishanov "Naked coroutines live(with networking)"
* CppCon 2016 : Kenny Kerr & James McNellis "Putting Coroutines to Work with the Windows Runtime"

## Winsock Overlapped I/O

* [modules/windows/net.cpp](https://github.com/luncliff/coroutine/blob/master/modules/windows/net.cpp)

### Remarks

The library **never** invoke `WSAStartup` and `WSACleanup`. User must do it.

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
    io_buffer_t buffer{};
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
auto send_to(uint64_t sd, const sockaddr_in6& remote, io_buffer_t buffer,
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

