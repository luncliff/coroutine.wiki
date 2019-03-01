
```c++
#include <coroutine/suspend.h>
```

Interface to suspend coroutines and fetch them manually.

### See Also

  * [`suspend_hook`](/luncliff/coroutine/wiki/Suspend-Hook.eng)
  * [`channel`](/luncliff/coroutine/wiki/Channel.eng)

### Example

  * [test/suspend/catch2_suspend_queue.cpp](https://github.com/luncliff/coroutine/blob/1.4/test/suspend/catch2_suspend_queue.cpp#L65)

## Key Interface

The type is a lock-based queue of `coroutine_handle<void>`.

```c++
using coroutine_task_t = std::experimental::coroutine_handle<void>;

class suspend_queue final
{
  public:
    void push(coroutine_task_t coro) noexcept(false);
    bool try_pop(coroutine_task_t& coro) noexcept;
    auto wait() noexcept;
};
```

The type reserves enough size to provide platform compatibility. However, current version(1.4) doesn't guarantee correct operation for multi processing program (e.g. programs that use `fork`).

### Default Operations

The type is not copyable/movable. If those operations are required, use smart pointer for the type.

```c++
class suspend_queue final
{
  public:
    suspend_queue(suspend_queue&&) noexcept = delete;
    suspend_queue& operator=(suspend_queue&&) noexcept = delete;
    suspend_queue(const suspend_queue&) noexcept = delete;
    suspend_queue& operator=(const suspend_queue&) noexcept = delete;

    suspend_queue() noexcept(false);
    ~suspend_queue() noexcept;
    // ...
};
```

### Member Variables

| Member | Description    |
|:-----|:-----|
| `storage`   | Reserve some memory to provide platform compatibility

```c++
class suspend_queue final
{
   const uint64_t storage[8]{};
};
```

### Functions

User can use `push` to enqueue a handle, and `try_pop` to peek if there is a handle.

| Function | Description    |
|:-----|:-----|
| `push`   | Enqueue a `coroutine_handle`
| `try_pop`   | Peek one `coroutine_handle`. Returns `true` if it was successful.
| `wait`   | Returns awaitable for `co_awiat` that redirects to `push`.

```c++
class suspend_queue final
{
  public:
    void push(coroutine_task_t coro) noexcept(false);
    bool try_pop(coroutine_task_t& coro) noexcept;
    auto wait() noexcept;
};
```

To prevent infinite loop in `push`, it throws `std::runtime_error` when retry counter becomes 0. Therefore user have to implement consumer of `suspend_queue` to use `try_pop` in appropriate speed.

```c++

void suspend_queue::push(coroutine_task_t coro) noexcept(false)
{
    size_t retry_count = 5000;
    message_t m{};

    m.ptr = coro.address();
    while (get_impl(this)->mq->post(m) == false)
        if (--retry_count)
            continue;
        else
            throw std::runtime_error{"can't push to suspend queue"};
}
```

As its name shows, `try_pop` never blocks.

```c++
bool suspend_queue::try_pop(coroutine_task_t& coro) noexcept
{
    message_t m{};
    if (get_impl(this)->mq->peek(m))
    {
        coro = coroutine_task_t::from_address(m.ptr);
        return true;
    }
    return false;
}
```

Simply, `wait` returns a reference to the queue so that `co_await` can enqueue the coroutine.

```c++
class suspend_queue final
{
  public:
    auto wait() noexcept
    {
        // awaitable for suspend queue
        class redirect_to final : public std::experimental::suspend_always
        {
            suspend_queue& sq;

          public:
            redirect_to(suspend_queue& q) noexcept : sq{q}
            {
            }

            void await_suspend(coroutine_task_t coro) noexcept(false)
            {
                return sq.push(coro);
            }
        };
        static_assert(sizeof(redirect_to) == sizeof(void*));
        return redirect_to{*this};
    }
};
```