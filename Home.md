
* Version: [1.4.2](https://github.com/luncliff/coroutine/tree/1.4.2), [Release Note](https://github.com/luncliff/coroutine/releases/tag/1.4.2)

Notice that the version it is **not compatible** with previous versions.

**I'm working on this wiki!**  
If you have opinion for these docs, please create an issue and claim your idea. 
Let me hear you and write more helpful contents. :D

### Developer's Note

* C++ Korea 5th Seminar
   * [Exploring The C++ Coroutine](https://1drv.ms/p/s!AvzH7Qt0Bc-UiMBkndclZxyCkg9lZg) [(한국어)](https://1drv.ms/p/s!AvzH7Qt0Bc-UiMBjVGbkgsjdGJhgVw) -  [Page for PDF](https://github.com/luncliff/coroutine/wiki/Exploring-the-Cpp-Coroutine:-Approach,-Compiler-and-Issues)

### Code Snippets
When I write short example, they will be exported through the [WandBox](https://wandbox.org/) and the [Compiler Explorer](https://godbolt.org/)

* [switching threads](/luncliff/coroutine/wiki/example-switching-threads)
* [`promise_type::await_transform`](/luncliff/coroutine/wiki/example-await_transform)

### Articles
* [Awaitable event using coroutine, `epoll`, and `eventfd`](https://github.com/luncliff/coroutine/wiki/Awaitable-event-using-coroutine,-epoll,-and-eventfd)

## Library Feaetures

I've used the C++ coroutine [since 2017.02](https://github.com/luncliff/luncliff.github.io/blob/master/posts/Exploring-MSVC-Coroutine.md).  
Currently working to follow the C++ 20 and writing examples in my style.

### Coroutine Handle

Works related to `<coroutine>` header are placed in 1 file.

```c++
#include <coroutine/frame.h>
using namespace std::experimental;
```

* [`coroutine_handle<P>`](/luncliff/coroutine/wiki/frame.h-coroutine_handle)
  * [Frame prefix](/luncliff/coroutine/wiki/frame.h-compiler_specific)
* [`coroutine_traits<R, P...>`](/luncliff/coroutine/wiki/frame.h-coroutine_traits)
* [`suspend_never` and `suspend_always`](/luncliff/coroutine/wiki/frame.h-suspend_types)

### Function Return Type
```c++
#include <coroutine/return.h>
using namespace coro;
```

* [`no_return`](/luncliff/coroutine/wiki/return.h-no_return)
* [`frame`](/luncliff/coroutine/wiki/return.h-frame)

### Yield
```c++
#include <coroutine/yield.hpp>
using namespace coro;
```

* [`enumerable<T>`](/luncliff/coroutine/wiki/yield.hpp-enumerable)
* [`sequence<T>`](/luncliff/coroutine/wiki/yield.hpp-sequence)

### Network I/O

The socket async I/O related features are adopting [Guideline Support Library](https://github.com/microsoft/gsl).  
The type/functions don't have namespace for now. (They are global)

```c++
#include <coroutine/net.h>
using namespace gsl;
```

* [Overview](/luncliff/coroutine/wiki/net.h-overview)
* Working with the system's API
  * [Winsock 2](/luncliff/coroutine/wiki/net.h-winsock2)
  * [Epoll](/luncliff/coroutine/wiki/net.h-epoll)
  * [KQueue](/luncliff/coroutine/wiki/net.h-kqueue)

### Channel

```c++
#include <coroutine/channel.hpp>
using namespace coro;
```

* [Concept](/luncliff/coroutine/wiki/channel.hpp-concept)
* [Read & Write](/luncliff/coroutine/wiki/channel.hpp-read_write)
* [Select](/luncliff/coroutine/wiki/channel.hpp-select)

### Concurrency Utilities

```c++
#include <coroutine/concrt.h>
using namespace concrt;
```

* Windows
  * [`latch`](/luncliff/coroutine/wiki/concrt.h-latch)
  * [`section`](/luncliff/coroutine/wiki/concrt.h-section)
  * [`ptp_work`](/luncliff/coroutine/wiki/concrt.h-ptp_work)
  * `ptp_event`: in progress
* POSIX
  * [`section`](/luncliff/coroutine/wiki/concrt.h-section)
  * `event`: in progress
