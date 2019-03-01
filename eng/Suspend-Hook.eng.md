
```c++
#include <coroutine/suspend.h>
```

Receive `coroutine_handle<void>` from anonymous coroutine's `co_await`.

### See Also

  * [`<coroutine/frame.h>`](/luncliff/coroutine/wiki/Coroutine-Frame.eng) or `<experimental/coroutine>`
  * `suspend_queue`

### Example

  * [test/suspend/catch2_suspend_queue.cpp](https://github.com/luncliff/coroutine/blob/1.4/test/suspend/catch2_suspend_queue.cpp#L19)

## Key Interface

`suspend_hook` is a receiver for a coroutine's handle. User can resume the handle manually.

```c++
using coroutine_task_t = std::experimental::coroutine_handle<void>;

class suspend_hook final : public std::experimental::suspend_always,
                           public coroutine_task_t
{
  public:
    void await_suspend(coroutine_task_t rh) noexcept;
};
static_assert(sizeof(suspend_hook) == sizeof(coroutine_task_t));
```

This type isn't aware of the receiving coroutine's life cycle. Also, **It's operations are not thread-safe**.

### Default Operations

The type doesn't declare any of default operations. Therefore user code should be aware of context to copy or move this type.

```c++
class suspend_hook {
  public:
    // compiler generated default operations ...
};
```

### Functions

The type is declared `final` to remain as a light-weight class. It is recommended to declare more customized type instead of inheriting `suspend_hook` and override its `await_suspend`.


| Function | Description    |
|:-----|:-----|
| `await_ready`   | inherit from `suspend_always`
| `await_resume`   | inherit from `suspend_always`
| `await_suspend`   | Receive a handle from `co_await,` and store it

```c++
using coroutine_task_t = std::experimental::coroutine_handle<void>;

class suspend_hook final : public std::experimental::suspend_always,
                           public coroutine_task_t
{
  public:
    void await_suspend(coroutine_task_t rh) noexcept
    {
        coroutine_task_t& coro = *this;
        coro = std::move(rh); // update frame
    }
};
static_assert(sizeof(suspend_hook) == sizeof(coroutine_task_t));
```