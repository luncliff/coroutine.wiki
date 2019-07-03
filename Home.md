
* [Latest Release](https://github.com/luncliff/coroutine/releases/tag/1.4.3) is [1.4.3](https://github.com/luncliff/coroutine/tree/1.4.3)

Welcome to the luncliff/coroutine wiki!  
**[Please explore the pages with this link(GitHub Pages)](https://luncliff.github.io/coroutine/Home)**

If you have opinion for these docs, please create an issue and claim your idea. 
Let me hear you and write more helpful contents. :D

## Developer's Notes

* Presentations
    * C++ Korea 5th Seminar: [Exploring The C++ Coroutine](https://1drv.ms/p/s!AvzH7Qt0Bc-UiMBkndclZxyCkg9lZg) [(한국어)](https://1drv.ms/p/s!AvzH7Qt0Bc-UiMBjVGbkgsjdGJhgVw) - [the PDF is here!](./ppt/Exploring-the-Cpp-Coroutine.md)
* Notes
    * [Awaitable event using coroutine, `epoll`, and `eventfd`](./articles/awaitable-event.md)
    * [Thread selecting functions](./articles/thread-selecting-function.md)
* Examples
    * [`promise_type::await_transform`](./articles/example-of-await_transform.md)


## First with the C++ 20 Coroutine?

If you want **how the feature works**, see the 'Exploring The C++ Coroutine' above.

If you're finding any bunch of good **references**, visit the [MattPD's collection](https://gist.github.com/MattPD/9b55db49537a90545a90447392ad3aeb)!

If you want to **run it now**, there is a little [WandBox example](https://wandbox.org/permlink/6FGKZjuzjNYoSmI1)... but it's poor for now.
I will write a new one and update the link ASAP.

## Library Features

I've used the C++ coroutine [since 2017.02](https://github.com/luncliff/luncliff.github.io/blob/master/posts/Exploring-MSVC-Coroutine.md).  
Currently working to follow the C++ 20 and writing examples in my style.

### Coroutine Handle

Works related to `<coroutine>` header are placed in 1 file.

```c++
#include <coroutine/frame.h>
using namespace std::experimental;
```

* [`coroutine_handle<P>`](./frame-coroutine_handle.md)
    * [Frame prefix](./frame-compiler_specific.md)
* [`coroutine_traits<R, P...>`](./frame-coroutine_traits.md)
* [`suspend_never` and `suspend_always`](./frame-suspend_types.md)

### Return Type for the Coroutine

```c++
#include <coroutine/return.h>
using namespace coro;
```

* [`no_return`](./return-no_return.md)
* [`frame`](./return-frame.md)

### Yield

```c++
#include <coroutine/yield.hpp>
using namespace coro;
```

* [`enumerable<T>`](./yield-enumerable.md)
* [`sequence<T>`](./yield-sequence.md)

### Network I/O

The socket async I/O related features are adopting [Guideline Support Library](https://github.com/microsoft/gsl).  
The type/functions don't have namespace for now. (They are global !)

```c++
#include <coroutine/net.h>
using namespace gsl;
```

* [Overview](./net-overview.md)
* Working with the system's API
    * [Winsock 2](./net-implementation-winsock2.md)
    * [Epoll](./net-implementation-epoll.md)
    * [KQueue](./net-implementation-kqueue.md)

### Channel

```c++
#include <coroutine/channel.hpp>
using namespace coro;
```

* [Concept](./channel-overview.md)
* [Read & Write](./channel-read_write.md)
* [Select](./channel-select.md)

### Concurrency Utilities

```c++
#include <coroutine/concrt.h>
using namespace concrt;
```

* Windows
    * [`latch`](./concrt-latch.md)
    * [`section`](./concrt-section.md)
    * [`ptp_work`](./concrt-ptp_work.md)
    * `ptp_event`
* POSIX
    * [`section`](./concrt-section.md)
    * Event Polling
    * pthread
