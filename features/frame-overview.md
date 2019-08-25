
```c++
#include <coroutine/frame.h>
using namespace std::experimental;
```

## References

* http://open-std.org/JTC1/SC22/WG21/docs/papers/2017/p0664r0.html

>
> ToDo
>
> - organize list in [this issue](https://github.com/luncliff/coroutine/issues/22)
> - add list for the latest ones
>

## Background

C++ Coroutines is **so compiler specific** that we can't compile VC++'s `<experimental/coroutine>` with Clang compiler, and vice versa.
Because this is an example project, I believe I have a duty to show people how to configure projects under those envionments.

The start was [clang-cl](https://llvm.org/devmtg/2014-04/PDFs/Talks/clang-cl.pdf) on Windows, 
and I solved some problems related to the difference between 2 compilers.
For that, there was no way but to add a wrapper header file. 
[`<coroutine/frame.h>`](https://github.com/luncliff/coroutine/blob/master/interface/coroutine/frame.h) file is an adapter to handle coroutine frame's difference between compilers.
(For now, they are [MSVC and Clang](https://github.com/luncliff/coroutine/issues/1)).

**Notice that the file imports `<experimental/coroutine>`**.
Just like below, `<coroutine/frame.h>` activates custom implementation only for specific environments. 

```c++
// <coroutine> header build issue handling
#if defined(__clang__) && defined(_MSC_VER)
// case: clang-cl, VC++
//    Use this library's implementation ...
#else
// case: msvc, VC++
// case: clang, libc++
#  if __has_include(<coroutine>) // C++ 20
#    include <coroutine> 
#  elif __has_include(<experimental/coroutine>) // C++ 17
#    include <experimental/coroutine>  
#  endif
#endif
// ...
```

So in general you don't have to care. Think of `<coroutine/frame.h>` as `<coroutine>` in the future.

```c++
#if __has_include(<coroutine>)
#   include <coroutine>
#else 
#   include <coroutine/frame.h>
#endif
```

If you're really curious, read the file and please review my approach. :)

## Contents

I'm going to cover both the standard and my implementation in this section.  
You can think these items are the supplement of [https://en.cppreference.com/w/cpp](https://en.cppreference.com/w/cpp).

```c++
#include <coroutine/frame.h>
using namespace std::experimental;
```

* [`coroutine_handle<P>`](./frame-coroutine_handle.md)
* [`coroutine_traits<R, P...>`](./frame-coroutine_traits.md)
* [`suspend_never` and `suspend_always`](./frame-suspend_types.md)
* [Note: Compiler Specific Issues](./frame-compiler_specific.md)

