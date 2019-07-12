
* [Latest Release](https://github.com/luncliff/coroutine/releases/tag/1.4.3) is [1.4.3](https://github.com/luncliff/coroutine/tree/1.4.3)

Welcome to the luncliff/coroutine wiki!  
[**Please explore the pages with this link(GitHub Pages)**](https://luncliff.github.io/coroutine/Home)

If you have opinion for these docs, please create an issue and claim your idea. 
Let me hear you and write more helpful contents. :D

This example project started with [the post in 2017.02](https://github.com/luncliff/luncliff.github.io/blob/master/posts/Exploring-MSVC-Coroutine.md).  

## Developer Note

* Presentations
    * C++ Korea 5th Seminar: [Exploring The C++ Coroutine(Eng)](https://1drv.ms/p/s!AvzH7Qt0Bc-UiMBkndclZxyCkg9lZg) [(한국어)](https://1drv.ms/p/s!AvzH7Qt0Bc-UiMBjVGbkgsjdGJhgVw) - [the PDF is here!](./ppt/Exploring-the-Cpp-Coroutine.md)
* Articles
    * [Awaitable event using coroutine, `epoll`, and `eventfd`](./articles/awaitable-event.md)
    * [Designing the coroutine channel](./articles/designing-the-channel.md)
    * [Combining C++ coroutines and `pthread_create`](./articles/combining-coroutines-and-pthread_create.md)

## First with the C++ 20 Coroutines?

If you're finding any bunch of good **references**, visit the [MattPD's collection](https://gist.github.com/MattPD/9b55db49537a90545a90447392ad3aeb)!

If you want to **run it now**, there is a little [WandBox example](https://wandbox.org/permlink/6FGKZjuzjNYoSmI1)...  
but it's poor for now. I will write a new one and update the link ASAP.

## Library Features

### [Coroutine Handle](./frame-overview.md)

Works related to `<coroutine>` header are placed in 1 file.

```c++
#include <coroutine/frame.h>
using namespace std::experimental;
```

### [Return Types For The Coroutine Functions](./return-overview.md)

Pre-defined return types with this library's namespace, `coro`.

```c++
#include <coroutine/return.h>
using namespace coro;
```

### [Yield](./yield-overview.md)

All types for `co_yield` operator are placed here.

```c++
#include <coroutine/yield.hpp>
using namespace coro;
```

### [Channel](./channel-overview.md)

Have you ever used the Go language? or heard about the CSP(Communicating Sequential Processes)?

```c++
#include <coroutine/channel.hpp>
using namespace coro;
```

* [Concept](./channel-overview.md)
* [Read & Write](./channel-read_write.md)
* [Select](./channel-select.md)

### [Concurrency Utilities](./concrt-overview.md)

Even though the C++ coroutines doesn't require thread features, 
working with existing multi-threaded code is an important issue.
I had to write some utilities for the purpose.

```c++
#include <coroutine/concrt.h>
using namespace concrt;
```

* [Awaitable Event using the coroutine, `epoll`, and `eventfd`](./articles/awaitable-event.md).

### [Network I/O](./net-overview.md)

The socket async I/O related features are adopting [GSL(Guideline Support Library)](https://github.com/microsoft/gsl).  
The types/functions in this interface **don't have their namespace** for now. (They are global !)

```c++
#include <coroutine/net.h> // nesting <gsl/gsl>
using namespace gsl;
```

* [Overview](./net-overview.md)
* Impl note for each system's API
    * [Winsock 2](./net-implementation-winsock2.md)
    * [Epoll](./net-implementation-epoll.md)
    * [KQueue](./net-implementation-kqueue.md)
