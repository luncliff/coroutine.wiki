
> This document is under progress ...

The document explains how to use async socket I/O functions.

### See Also

* CppCon 2017 : Gor Nishanov "Naked coroutines live(with networking)"

### Example

* [test/net/catch2_socket_echo_tcp.cpp](/luncliff/coroutine/blob/1.4/test/net/catch2_socket_echo_tcp.cpp)
* [test/net/vs_socket_echo_udp.cpp](/luncliff/coroutine/blob/1.4/test/net/vs_socket_echo_udp.cpp)

## Overview

### Pattern

User must use 2 parts to use the interface. 

* I/O coroutine
* I/O polling subroutine

#### 1 I/O Reqeust == 1 Coroutine

Each I/O request flows sequentially. Polling subroutine will yields coroutines with finished(errored) I/O.

```c++
auto user_io_coroutine(int64_t socket) -> some_return_type
{
    io_work_t work{};       // control block object
    buffer_view_t buf{};    // { byte*, size_t }
    endpoint_t remote{};

    // this is the only allowed usage pattern
    int64_t sz = co_await io_request(socket, remote, buf, work)
    if(sz == -1)
    {
        // errc is updated after the request
        auto errc = work.error();   
        // ...
    }
    // ...
}
```

For version 1.4, `io_request` can be one of following functions.

| Interface     | Description      |
|:--------------|:--------------|
| `send_to`     | Send to a specific endpoint(`sockaddr`)   |
| `recv_from`   | Receive a packet and set the sender's endpoint(`sockaddr`) |
| `send_stream` | Send to the socket's connected peer |
| `recv_stream` | Receive from the socket's connected peer  |

#### Continuation of I/O Request

User can pool until all I/O coroutines are finished with `wait_io_tasks` function. It will yield at least 0 coroutine handle.

```c++
auto example_io_polling(bool& all_io_finished)
{
    // timeout with <chrono>
    using namespace std::chrono_literals;

    // ...
    while (all_io_finished == false)
        for (auto coro : wait_io_tasks(10ms)) 
            coro.resume();
    // ...
}
```

### Remarks

**Library doesn't provide create/destroy/option for the socket**. It just expects that the given socket is non-block and async one, and it works as designed only for the case.

Current version doesn't use scatter/gather operation.

## [Examples](https://github.com/luncliff/coroutine/tree/1.4/test/net)

  * `wait_io_tasks`
  * `send_to`
  * `recv_from`
  * `send_stream`
  * `recv_stream`

### [Waiting I/O coroutines](https://github.com/luncliff/coroutine/blob/1.4/test/net/catch2_socket_echo_tcp.cpp#L102)

The library header declares `constexpr` variable to check underlying API.
Since winsock implementation resumes I/O coroutines automatically. However, user must have some method to detect all coroutines are finished. [`wait_group`](https://github.com/luncliff/coroutine/wiki/Wait-Group.eng) can be one of the way.

```c++
void wait_example()
{
  if constexpr (is_winsock == false)
  {
    // unlike windows api, we have to resume tasks manually
    // the library doesn't guarantee they will be fetched at once
    // so user have to repeat enough to finish all i/o tasks
    auto count = 30;
    while (count--)
    {
      for (auto task : wait_io_tasks(10ms))
        task.resume();
    }
  }
}
```

### Sending to a specific endpoint

The following code shows how `send_to` can be used.

```c++
auto coro_send_dgram(int64_t sd, const sockaddr_in& remote, int64_t& ssz) -> return_ignore
{
    using gsl::byte;

    io_work_t work{};
    array<byte, 782> storage{};

    ssz = co_await send_to(sd, remote, storage, work);
    if (auto errc = work.error())
    {
        CAPTURE(errc);
        FAIL(std::system_category().message(errc));
    }
    REQUIRE(ssz == storage.size());
}
```

### Receiving a packet

The following code shows how `recv_from` can be used.

```c++
auto coro_recv_dgram(int64_t sd, sockaddr_in& remote, int64_t& rsz) -> return_ignore
{
    using gsl::byte;

    io_work_t work{};
    array<byte, 1253> storage{};

    rsz = co_await recv_from(sd, remote, storage, work);
    if (auto errc = work.error())
    {
        CAPTURE(errc);
        FAIL(std::system_category().message(errc));
    }
    REQUIRE(rsz > 0);
}
```

### Sending to the connected peer

The following code shows how `send_stream` can be used.

```c++
auto coro_send_stream(int64_t sd, int64_t& ssz) -> return_ignore
{
    using gsl::byte;

    io_work_t work{};
    array<byte, 1523> storage{};

    ssz = co_await send_stream(sd, storage, 0, work);
    if (auto errc = work.error())
    {
        CAPTURE(errc);
        FAIL(std::system_category().message(errc));
    }
    REQUIRE(ssz > 0);
}
```

### Receiving from the connected peer

The following code shows how `recv_stream` can be used.

```c++
auto coro_recv_stream(int64_t sd, int64_t& rsz) -> return_ignore
{
    using gsl::byte;

    io_work_t work{};
    array<byte, 2000> storage{};

    rsz = co_await recv_stream(sd, storage, 0, work);
    if (auto errc = work.error())
    {
        CAPTURE(errc);
        FAIL(std::system_category().message(errc));
    }
    REQUIRE(rsz > 0);
}
``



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
