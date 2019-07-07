
```c++
#include <coroutine/return.h>
using namespace coro;
```

## References

* [N4820](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/n4820.pdf) Working Draft
* [N4736](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/n4736.pdf) Working Draft

## Background

One of the entry barriers for the coroutine function is to write a return type.
The return type's `promise_type` must fulfills the **Coroutine Promise Requirement** (Actually it's  `coroutine_traits<R>::promise_type`, but just let me skip the detail for now). To save your time, start with [the article of Lewiss Baker](https://lewissbaker.github.io/2018/09/05/understanding-the-promise-type).
I also wrote about it [with N4402](https://luncliff.github.io/posts/Exploring-MSVC-Coroutine.html#promise--compilers-requirement), and [with my talk in C++ Korea (see the page 60)](https://onedrive.live.com/view.aspx?resid=94CF05740BEDC7FC!139364&ithint=file%2cpptx&authkey=!AJ3XJWccgpIPZWY). In my opinion, N4402 was short enough and explains well about the role of those requirements.

## Contents

Currently, this library provides 2 types.

```c++
#include <coroutine/return.h>
using namespace coro;
```

* [`no_return`](./return-no_return.md)
* [`frame`](./return-frame.md)

You may noticed that there is no `task<T>`. I don't have a plan to support the type for 2 reasons.

* To encourage use of [https://github.com/lewissbaker/cppcoro](https://github.com/lewissbaker/cppcoro) which already implemented it
* To encourage use of the suspension(`co_await` and `co_yield`) insead of the return(`co_return`)

In my perspective, the coroutine is a routine with multiple entry points and multiple suspend points.
Therefore we should be familiar with the suspension and have concern about its usage rather than just using return(the last suspension).

