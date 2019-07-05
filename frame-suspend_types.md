
Coroutine Promise Requirement requires some awaitable type for the `initial_suspend` and `final_suspend` member functions for `promise_type`.

## `suspend_never`

Awaitable type that **never** suspend.
The control flows through `ready - resume`.

### Definition Example

```c++
namespace std::experimental
{
class suspend_never {
  public:
    constexpr bool await_ready() const noexcept {
        return true;
    }
    constexpr void await_resume() const noexcept {
    }
    void await_suspend(coroutine_handle<void>) const noexcept {
        // Since the class won't suspend, this function won't be invoked
    }
};
} // namespace std::experimental
```

### Known Usages

In this library,

* Type [`enumerable<T>`](./yield-enumerable.md)
* Type [`no_return`](https://github.com/luncliff/coroutine/blob/master/interface/coroutine/return.h#L23)

> TBA: external references

## `suspend_always`

Awaitable type that **always** suspend.
The control flows through `ready - suspend - resume`.

### Definition Example

```c++
namespace std::experimental
{
class suspend_always {
  public:
    constexpr bool await_ready() const noexcept {
        return false;
    }
    constexpr void await_resume() const noexcept {
    }
    void await_suspend(coroutine_handle<void>) const noexcept {
        // The routine will suspend but the class ignores the given handle
    }
};
} // namespace std::experimental
```

### Known Usages

In this library,

* Type [`frame`](https://github.com/luncliff/coroutine/blob/master/interface/coroutine/return.h#L60)

> TBA: external references
