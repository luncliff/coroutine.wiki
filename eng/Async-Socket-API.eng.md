```c++
#include <coroutine/net.h>
```

The document explains how to use async socket I/O functions.

### See Also

  * note: [Feature Implementation Note](https://github.com/luncliff/coroutine/wiki/Async-Socket-Implementation-Note.eng)
  * impl: [Winsock Overlapped I/O](https://github.com/luncliff/coroutine/blob/1.4/modules/windows/net.cpp)
  * impl: [`epoll`](https://github.com/luncliff/coroutine/blob/1.4/modules/linux/net.cpp)
  * impl: [`kqueue`](https://github.com/luncliff/coroutine/blob/1.4/modules/darwin/net.cpp)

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

## Examples

  * `send_to`
  * `recv_from`
  * `send_stream`
  * `recv_stream`

### Sending to a specific endpoint

```c++
// some example code comes...
```

desctiption about the code

```c++
// some example code comes...
```

desctiption about the code

### Receiving a packet

```c++
// some example code comes...
```

desctiption about the code

```c++
// some example code comes...
```

desctiption about the code


### Sending to the connected peer

```c++
// some example code comes...
```

desctiption about the code

```c++
// some example code comes...
```

desctiption about the code

### Receiving from the connected peer

```c++
// some example code comes...
```

desctiption about the code

```c++
// some example code comes...
```

desctiption about the code