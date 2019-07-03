
> This document is under progress...

This document covers compiler specific issues.

### See Also

* [`<coroutine/frame.h>`](https://github.com/luncliff/coroutine/blob/1.4.2/interface/coroutine/frame.h)
* [Exploring the C++ coroutine](https://1drv.ms/p/s!AvzH7Qt0Bc-UiMBkndclZxyCkg9lZg)
* [Github Issues in this repo](https://github.com/luncliff/coroutine/issues?utf8=%E2%9C%93&q=frame+)

## Compiler Awareness

The file declares some variables for `if constexpr` support.

```c++
static constexpr auto is_msvc = // true or false ...
static constexpr auto is_clang = // true or false ...
static constexpr auto is_gcc = // true or false ...
```

### Compiler Intrinsic

For MSVC, the library rely on 2 intrinsic functions and 1 adapter function.

```c++
extern "C" size_t   _coro_resume(void*);
extern "C" void     _coro_destroy(void*);
extern "C" size_t   _coro_done(void*); // <- leads compiler error

// adapter for _coro_done
bool _coro_finished(const msvc_frame_prefix*) noexcept; 
```

For Clang, the library rely on 3 intrinsic functions.

```c++
extern "C" bool __builtin_coro_done(void*);
extern "C" void __builtin_coro_resume(void*);
extern "C" void __builtin_coro_destroy(void*);
```

### Coroutine Frame Prefix

The file also defines frame prefix types to help debugging of coroutine frame.

```c++
template <typename T>
constexpr auto aligned_size_v = ((sizeof(T) + 16 - 1) & ~(16 - 1));

using procedure_t = void(__cdecl*)(void*);
```

The following type is for MSVC.

```c++
struct msvc_frame_prefix final
{
    procedure_t factivate;
    uint16_t index;
    uint16_t flag;
};
static_assert(aligned_size_v<msvc_frame_prefix> == 16);
```

The following type is for Clang and Clang-cl.

```c++
struct clang_frame_prefix final
{
    procedure_t factivate;
    procedure_t fdestroy;
};
static_assert(aligned_size_v<clang_frame_prefix> == 16);
```
