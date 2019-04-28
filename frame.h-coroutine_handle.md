
```c++
#include <coroutine/frame.h>
```

The header file is an adapter to support coroutine frame's difference between compilers. 
(For now, MSVC and Clang). The file imports `<experimental/coroutine>`.

```c++
// <coroutine> header build issue handling
#if defined(__clang__) && defined(_MSC_VER)
// case: clang-cl, VC++
//    Use this library's implementation ...
#else
// case: msvc, VC++
// case: clang, libc++
#  if __has_include(<coroutine>) 
#    include <coroutine> // C++ 20 standard
#  elif __has_include(<experimental/coroutine>) 
#    include <experimental/coroutine>  // C++ 17 experimetal
#  endif
#endif
// ...
```

Some helper types, functions, and the templace class `coroutine_handle<T>` are defined in `std::experimental` namespace.

### See Also

  * `<experimental/coroutine>` in libc++ 7 or later
  * `<experimental/resumable>` in VC++

## Key Interface

The most important type in the file is `coroutine_handle`.

```c++
namespace std::experimental
{
    template <typename PromiseType = void>
    class coroutine_handle;
}
```

### Template Parameters

**PromiseType**: It must fulfills the [Resumeable Promise Requirement](https://luncliff.github.io/posts/Exploring-MSVC-Coroutine.html#promise--compilers-requirement)

### Default Operations

The class `coroutine_handle<P>` is **regular type**.

```c++
namespace std::experimental
{
    template <>
    class coroutine_handle<void>
    {
      public:
        coroutine_handle() noexcept = default;
        ~coroutine_handle() noexcept = default;

        explicit coroutine_handle(std::nullptr_t) noexcept;
        coroutine_handle(coroutine_handle const&) noexcept = default;
        coroutine_handle& operator=(coroutine_handle const&) noexcept = default;

        coroutine_handle(coroutine_handle&& rhs) noexcept;
        coroutine_handle& operator=(coroutine_handle&& rhs) noexcept;
        // ...
    };

    static_assert(sizeof(coroutine_handle<void>) == sizeof(void*));
    // ...
}
```

### With Void

Mostly the type will be used with `void` as its promise type. In the case, its member functions are like the following table.

| Function | Description    |
|:-----|:-----|
| `operator bool`   | Tells the coroutine handle is not empty
| `resume`          | Resume the coroutine's control flow. The coroutine must be in suspended state.
| `destroy`         | Destruct the variables in the coroutine frame and the frame
| `done`            | Returns `true` if the coroutine is returned
| `address`         | Acquire the address of the frame 
| `from_address`    | Create a coroutine handle that uses the given address as a frame

```c++
namespace std::experimental
{
    template <>
    class coroutine_handle<void>
    {
      public:
        operator bool() const noexcept;

        void resume() noexcept(false);
        void destroy() noexcept;
        bool done() const noexcept;

        constexpr void* address() const noexcept;
        static coroutine_handle from_address(void* addr) noexcept;
        // ...
    };
}
```

### With Promise

When the promise type is **not `void`**, the template class defines additional functions to work with the `PromiseType`.

| Function | Description    |
|:-----|:-----|
| `from_address`    | Considering the promise type's size, create a coroutine handle from the given address
| `from_promise`    | Create a handle from the reference to promise

```c++
namespace std::experimental
{
    template <typename PromiseType>
    class coroutine_handle : public coroutine_handle<void>
    {
      public:
        using promise_type = PromiseType;
        // ...

        static coroutine_handle from_address(void* addr) noexcept;
        static coroutine_handle from_promise(promise_type& prom) noexcept;
        // ...
    };
}
```

## Non-Member Functions

### Compare Operators

```c++
namespace std::experimental
{
    bool operator==(const coroutine_handle<void> lhs,
                    const coroutine_handle<void> rhs) noexcept;
    bool operator!=(const coroutine_handle<void> lhs,
                    const coroutine_handle<void> rhs) noexcept;

    bool operator<=(const coroutine_handle<void> lhs,
                    const coroutine_handle<void> rhs) noexcept;
    bool operator>=(const coroutine_handle<void> lhs,
                    const coroutine_handle<void> rhs) noexcept;

    bool operator<(const coroutine_handle<void> lhs,
                   const coroutine_handle<void> rhs) noexcept;
    bool operator>(const coroutine_handle<void> lhs,
                   const coroutine_handle<void> rhs) noexcept;
}
```

## Helpers

### Compiler Awareness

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

### Coroutine Traits

The file containes types for compilers' coroutine generation.  
However, unlike libc++ or VC++, the type doesn't allow SFINAE for now.

```c++
namespace std::experimental
{
    // traits to enforce member `promise_type`
    template <typename ReturnType, typename... Args>
    struct coroutine_traits
    {
        using promise_type = typename ReturnType::promise_type;
    };
}
```

### Suspend Types

The file containes definition of suspend helper types that can be used for `initial_suspend` and `final_suspend`.

```c++
namespace std::experimental
{
    class suspend_never
    {
    public:
        constexpr bool await_ready() const noexcept;
        void await_suspend(coroutine_handle<void>) const noexcept;
        constexpr void await_resume() const noexcept;
    };

    class suspend_always
    {
    public:
        constexpr bool await_ready() const noexcept;
        void await_suspend(coroutine_handle<void>) const noexcept;
        constexpr void await_resume() const noexcept;
    };
}
```