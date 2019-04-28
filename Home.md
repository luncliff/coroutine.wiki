
* Version: [1.4.2](https://github.com/luncliff/coroutine/tree/1.4.2), [Release Note](https://github.com/luncliff/coroutine/releases/tag/1.4.2)

Notice that the version it is **not compatible** with previous versions.

**I'm working on this wiki!**  
If you have opinion for these docs, please create an issue and claim your idea. 
Let me hear you and write more helpful contents. :D

## Deveoper Notes

I had a presentation in [C++ Korea Facebook Group](https://www.facebook.com/groups/cppkorea/)'s [5th Seminar](https://github.com/CppKorea/CppKoreaSeminar5th).  
You can download and share it :)

* PDF: [Exploring The C++ Coroutine](./ppt/[Eng]ExploringTheCppCoroutine.pdf) / [한국어](./ppt/[Kor]ExploringTheCppCoroutine.pdf)
* OneDrive: [Eng](https://1drv.ms/p/s!AvzH7Qt0Bc-UiMBkndclZxyCkg9lZg) / [한국어](https://1drv.ms/p/s!AvzH7Qt0Bc-UiMBjVGbkgsjdGJhgVw)


## Examples

With WandBox and Compiler Explorer

* [switching threads](/luncliff/coroutine/wiki/example-switching-threads)
* [`promise_type::await_transform`](/luncliff/coroutine/wiki/example-await_transform)

## Following The C++ Standard
```c++
namespace std::experimental
```

### Coroutine Handle
```c++
#include <coroutine/frame.h>
```

* [`coroutine_handle<P>`](/luncliff/coroutine/wiki/frame.h-coroutine_handle)
  * [Frame prefix](/luncliff/coroutine/wiki/frame.h-compiler_specific)
* [`coroutine_traits<R, P...>`](/luncliff/coroutine/wiki/frame.h-coroutine_traits)
* [`suspend_never` and `suspend_always`](/luncliff/coroutine/wiki/frame.h-suspend_types)


## Library Features

```c++
namespace coro
```

### Function Return Type
```c++
#include <coroutine/return.h>
```

* [`no_return`](/luncliff/coroutine/wiki/return.h-no_return)
* [`frame`](/luncliff/coroutine/wiki/return.h-frame)

### Yield
```c++
#include <coroutine/yield.hpp>
```

* [`enumerable<T>`](/luncliff/coroutine/wiki/yield.hpp-enumerable)
* [`sequence<T>`](/luncliff/coroutine/wiki/yield.hpp-sequence)

### Network I/O
```c++
#include <coroutine/net.h>
```

* [Overview](/luncliff/coroutine/wiki/net.h-overview)
* Working with the system's API
  * [Winsock 2](/luncliff/coroutine/wiki/net.h-winsock2)
  * [Epoll](/luncliff/coroutine/wiki/net.h-epoll)
  * [KQueue](/luncliff/coroutine/wiki/net.h-kqueue)

### Channel
```c++
#include <coroutine/channel.hpp>
```

* [Concept](/luncliff/coroutine/wiki/channel.hpp-concept)
* [Read & Write](/luncliff/coroutine/wiki/channel.hpp-read_write)
* [Select](/luncliff/coroutine/wiki/channel.hpp-select)

## Utilities
### Concurrency
```c++
#include <coroutine/concrt.h>
```
* Windows
  * [`latch`](/luncliff/coroutine/wiki/concrt.h-latch)
  * [`section`](/luncliff/coroutine/wiki/concrt.h-section)
  * [`ptp_work`](/luncliff/coroutine/wiki/concrt.h-ptp_work)
* POSIX
  * [`section`](/luncliff/coroutine/wiki/concrt.h-section)