
The interface contains socket I/O functions with coroutine.

### See Also

* CppCon 2017 : Gor Nishanov "Naked coroutines live(with networking)"

## Dependency

The interface uses [GSL(Guideline Support Library)](https://github.com/microsoft/gsl) and some of this library's features.
For GSL itself, please see [the GSL section in the C++ Core Guidelines](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md#gsl-guidelines-support-library).

```c++
#include <coroutine/yield.hpp>
#include <gsl/gsl>
```

## Variables

### `constexpr`

The header defines 2 `constexpr` variable.

```c++
static constexpr bool is_winsock = /* true or false */;
static constexpr bool is_netinet = /* true or false */;
```

## Types

### `io_control_block`

This is an alias of `OVERLAPPED` struct. For netinet, it's struct follows the `OVERLAPPED`.

```c++
// follow the definition of Windows `OVERLAPPED`
struct io_control_block {
    uint64_t internal; // uint32_t errc; int32_t flag;
    uint64_t internal_high;
    union {
        struct {
            int32_t offset; // socklen_t addrlen;
            int32_t offset_high;
        };
        void* ptr;
    };
    int64_t handle; // int64_t sd;
};
```

### `endpoint_t`

Helper type for socket address usage.
Notice that the type contains `sockaddr_storage`.

```c++
union endpoint_t final {
    sockaddr_storage storage{};
    sockaddr addr;
    sockaddr_in in4;
    sockaddr_in6 in6;
};
```

### `io_task_t`

This is an alias of `coroutine_handle<void>`.
The coroutine frame becomes an user data in the underlying system's API

```c++
//  1 task item == 1 resumable function
using io_task_t = std::experimental::coroutine_handle<void>;
```

### `io_buffer_t`

The type is a view to the bytes(storage for read/write operation). 
Be aware that it doesn't have ownership.

See [`gsl::span<T>`](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md#gslview-views) for its usage.

```c++
using io_buffer_t = gsl::span<std::byte>;
static_assert(sizeof(io_buffer_t) <= sizeof(void*) * 2);
```

### `io_work_t`

It is a struct to describe 1 I/O request to the underlying system's API

```c++
class io_work_t : public io_control_block {
    io_task_t   task{};
    io_buffer_t buffer{};
    endpoint_t* ep{};

  public:
     bool ready() const noexcept;
     uint32_t error() const noexcept;
};
static_assert(sizeof(io_work_t) <= 64);
```

After `co_await`, `error()` returns the stored error from I/O operation.
For its usage, see the examples in I/O operation functions.

## Operations

### Remarks

The library doesn't use cancel/scatter/gather operations.

The library doesn't provide create/destroy/option for the socket.  
Such an abstraction is tedious and distracts to understand both interface design and internal codes.
It just expects that the given socket is non-block and async one, and it works as designed only for the case.

Test helper codes below contain socket functions. You can copy-and-paste them :)

* [test/test_network.h](https://github.com/luncliff/coroutine/blob/master/test/test_network.h)
* [test/test_network.cpp](https://github.com/luncliff/coroutine/blob/master/test/test_network.cpp)

### `wait_io_tasks`

Acquires currently **resumable** I/O coroutines.

This function is for non-windows platform.
Over Windows API, the implementation resumes I/O coroutines automatically.
So it always yields **nothing**.

Also, the library **does not guarantee** that all coroutines(I/O tasks) will be fetched at once. 
Therefore it is strongly recommended for user to have another method to detect that watching I/O coroutines are returned.
User must repeat the resuming loop **without break** so that there is no leak of event.

```c++
auto wait_io_tasks(std::chrono::nanoseconds timeout) noexcept(false)
    -> coro::enumerable<io_task_t>;
```

#### Example

Use it with [the `constexpr` variables](#variables).

```c++
void io_polling_example()
{
    if constexpr (is_winsock == false)
    {
        // the library doesn't guarantee they will be fetched at once
        // so user have to repeat enough to finish all i/o tasks
        for (auto task : wait_io_tasks(10ms))
            task.resume();
    }
}
```

### `send_to`

Request to internal API to send a buffer to specific endpoint
and return a refernce of concrete `io_work_t` that can be used for `co_await`.

```c++
class io_send_to final : public io_work_t {
  public:
    bool await_ready() const noexcept;
    void await_suspend(io_task_t t) noexcept(false);
    int64_t await_resume() noexcept;
};
static_assert(sizeof(io_send_to) == sizeof(io_work_t));

[[nodiscard]] 
auto send_to(uint64_t sd, const sockaddr_in& remote,           //
             io_buffer_t buf, io_work_t& work) noexcept(false) //
    -> io_send_to&;

[[nodiscard]] 
auto send_to(uint64_t sd, const sockaddr_in6& remote,          //
             io_buffer_t buf, io_work_t& work) noexcept(false) //
    -> io_send_to&;
```

#### Params

* `sd`: a **bound** socket descriptor
* `remote`: remote address to send `buf`
* `buf`: data(span of `std::byte`) to send
* `work`: I/O request holder. Down-casted to `io_send_to`

#### Return

* `send_to`: lvalue reference to an awaitable type(`io_send_to`)
* `await_resume`: 
    * success: the length of sent bytes in `int64_t`
    * failure: the error code will be stored to given `work`

#### Example

The following code shows how `send_to` can be used.

```c++
auto example(uint64_t sd, const sockaddr_in& remote, 
             int64_t& ssz) -> no_return
{
    io_work_t work{};
    array<byte, 1000> storage{};

    ssz = co_await send_to(sd, remote, storage, work);
    if (auto ec = work.error())
        FAIL(system_category().message(ec));

    REQUIRE(ssz == storage.size());
}
```

### `recv_from`

Request to internal API to receive through a socket from the unspecified endpoint
and return a refernce of concrete `io_work_t` that can be used for `co_await`.

```c++
class io_recv_from final : public io_work_t {
  public:
    bool await_ready() const noexcept;
    void await_suspend(io_task_t t) noexcept(false);
    int64_t await_resume() noexcept;
};
static_assert(sizeof(io_recv_from) == sizeof(io_work_t));

[[nodiscard]] 
auto recv_from(uint64_t sd, sockaddr_in6& remote, io_buffer_t buf, //
               io_work_t& work) noexcept(false)                    //
    -> io_recv_from&;

[[nodiscard]] 
auto recv_from(uint64_t sd, sockaddr_in& remote, io_buffer_t buf, //
               io_work_t& work) noexcept(false)                   //
    -> io_recv_from&;
```

#### Params

* `sd`: a **bound** socket descriptor
* `remote`: memory to store sender's address
* `buf`: data(span of `std::byte`) to receive
* `work`: I/O request holder. Down-casted to `io_recv_from`

#### Return

* `recv_from`: lvalue reference to an awaitable type(`io_recv_from`)
* `await_resume`: 
    * success: the length of received bytes in `int64_t`
    * failure: the error code will be stored to given `work`

#### Example

The following code shows how `recv_from` can be used.

```c++
auto example(uint64_t sd, sockaddr_in& remote, 
             int64_t& rsz) -> no_return
{
    io_work_t work{};
    array<byte, 1000> storage{};

    rsz = co_await recv_from(sd, remote, storage, work);
    if (auto ec = work.error())
        FAIL(system_category().message(ec));

    REQUIRE(rsz > 0);
}
```

### `send_stream`

Request to internal API to send to the connected peer
and return a refernce of concrete `io_work_t` that can be used for `co_await`.

```c++
class io_send final : public io_work_t {
  public:
    bool await_ready() const noexcept;
    void await_suspend(io_task_t t) noexcept(false);
    int64_t await_resume() noexcept;
};
static_assert(sizeof(io_send) == sizeof(io_work_t));

[[nodiscard]] 
auto send_stream(uint64_t sd, io_buffer_t buf, uint32_t flag, //
                 io_work_t& work) noexcept(false)             //
    -> io_send&;
```

#### Params

* `sd`: a descriptor of the **connected** socket
* `buf`: data(span of `std::byte`) to receive
* `flag`: operation flag for the underlying system's API
* `work`: I/O request holder. Down-casted to `io_send`

#### Return

* `send_stream`: lvalue reference to an awaitable type(`io_send`)
* `await_resume`: 
    * success: the length of received bytes in `int64_t`
    * failure: the error code will be stored to given `work`

#### Example

The following code shows how `send_stream` can be used.

```c++
auto example(int64_t sd, int64_t& ssz) -> no_return
{
    io_work_t work{};
    array<byte, 1000> storage{};

    ssz = co_await send_stream(sd, storage, 0, work);
    if (auto ec = work.error())
        FAIL(system_category().message(ec));

    REQUIRE(ssz > 0);
}
```

### `recv_stream`

Request to internal API to receive through the connected socket
and return a refernce of concrete `io_work_t` that can be used for `co_await`.

```c++
class io_recv final : public io_work_t {
  public:
    bool await_ready() const noexcept;
    void await_suspend(io_task_t t) noexcept(false);
    int64_t await_resume() noexcept;
};
static_assert(sizeof(io_recv) == sizeof(io_work_t));

[[nodiscard]] 
auto recv_stream(uint64_t sd, io_buffer_t buf, uint32_t flag, //
                 io_work_t& work) noexcept(false)             //
    -> io_recv&;
```

#### Params

* `sd`: a descriptor of the **connected** socket
* `buf`: data(span of `std::byte`) to receive
* `flag`: operation flag for the underlying system's API
* `work`: I/O request holder. Down-casted to `io_recv`

#### Return

* `recv_stream`: lvalue reference to an awaitable type(`io_recv`)
* `await_resume`: 
    * success: the length of received bytes in `int64_t`
    * failure: the error code will be stored to given `work`

#### Example

The following code shows how `recv_stream` can be used.

```c++
auto example(int64_t sd, int64_t& rsz) -> no_return
{
    io_work_t work{};
    array<byte, 1000> storage{};

    rsz = co_await recv_stream(sd, storage, 0, work);
    if (auto ec = work.error())
        FAIL(system_category().message(ec));

    REQUIRE(rsz > 0);
}
```

## Usage Pattern

User must use 2 parts to use the interface. 

* I/O coroutine
* I/O polling subroutine

### 1 I/O Reqeust == 1 Coroutine

Each I/O request flows sequentially. Polling subroutine will yields coroutines with finished(errored) I/O.

```c++
auto user_io_coroutine(uint64_t socket) -> some_return_type
{
    io_work_t work{};       // control block object
    io_buffer_t buf{};    // { byte*, size_t }
    endpoint_t remote{};

    // this is the only allowed usage pattern
    int64_t sz = co_await io_request(socket, remote, buf, work)
    if(sz == -1)
    {
        // ec is updated after the request
        auto ec = work.error();   
        // ...
    }
    // ...
}
```

The request can be one of following functions.

| Interface     | Description      |
|:--------------|:--------------|
| `send_to`     | Send to a specific endpoint(`sockaddr`)   |
| `recv_from`   | Receive a packet and set the sender's endpoint(`sockaddr`) |
| `send_stream` | Send to the socket's connected peer |
| `recv_stream` | Receive from the socket's connected peer  |

### Continuation of I/O Coroutines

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


## Examples

* `resolve`
    * [IPv6 Multicast](https://github.com/luncliff/coroutine/blob/master/test/net_get_addrinfo_ip6_multicast.cpp)
    * [TCPv6 Connect](https://github.com/luncliff/coroutine/blob/master/test/net_get_addrinfo_tcp6_connect.cpp)
    * [UDPv6 v4 mapped](https://github.com/luncliff/coroutine/blob/master/test/net_get_addrinfo_udp6_v4mapped.cpp)
* [`send_stream`/`recv_stream` (`wait_io_tasks`)](https://github.com/luncliff/coroutine/blob/master/test/net_echo_tcp.cpp)
* [`send_to`/`recv_from` (`wait_io_tasks`)](https://github.com/luncliff/coroutine/blob/master/test/net_echo_udp.cpp)

