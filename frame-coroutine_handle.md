
> This document is under progress...

### See Also

* [n4736](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/n4736.pdf)
* `<experimental/coroutine>` in VC++
* `<experimental/coroutine>` in libc++ 7 or later

## Coroutine Handle

Defines the templace class `coroutine_handle<T>` in `std::experimental` namespace.


```c++
namespace std::experimental
{
    template <typename PromiseType = void>
    class coroutine_handle;
}
```

### Remarks

#### Working with existing definitions

The header file `<coroutine/frame.h>` is an adapter to support coroutine frame's difference between compilers. 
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

### Template Parameters

**PromiseType** must fulfills the Coroutine Promise Requirement.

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
        coroutine_handle(coroutine_handle const&) noexcept = default;
        coroutine_handle& operator=(coroutine_handle const&) noexcept = default;
        coroutine_handle(coroutine_handle&& rhs) noexcept;
        coroutine_handle& operator=(coroutine_handle&& rhs) noexcept;

        explicit coroutine_handle(std::nullptr_t) noexcept;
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

