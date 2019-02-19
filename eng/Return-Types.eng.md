
```c++
#include <coroutine/return.h>
```

To simplify declaration/definition of coroutines, the library supports pre-defined return types.

### Example

  * [test/resumeable/catch2_return_types.cpp](/luncliff/coroutine/blob/1.4/test/resumable/catch2_returns.cpp)

## Void Return 

Since coroutine can suspend, it is not recommended that to `return` value from coroutine to its caller/resumer.
If the return can be ignored, just like `void` return, `return_ignore` can do the work.

```c++
using channel_type = channel<uint64_t, bypass_lock>;

auto write_to(channel_type& ch, uint64_t value, bool ok = false)
        -> return_ignore
{
    ok = co_await ch.write(value);
    test_require_true(ok);
}

void caller_example(channel_type& ch)
{
    write_to(ch, 0); // <-- no consideration for return
}
```

### Promise

Since `promise_type` does not final suspend, a frame of the coroutine that return `return_ignore` type will destroyed immediately.

```c++
// - Note
//      General `void` return for coroutine.
//      It doesn't provide any method to get control or value
//       from the resumable function
class return_ignore final
{
  public:
    class promise_type final
    {
      public:
        // No suspend for init/final suspension point
        auto initial_suspend() noexcept
        {
            return std::experimental::suspend_never{};
        }
        auto final_suspend() noexcept
        {
            return std::experimental::suspend_never{};
        }
    };

  public:
    return_ignore(const promise_type*) noexcept
    {
        // the type truncates all given info about its frame
    }
};
```

## Frame Return 

When user can (and have to) manage the lifecycle of coroutine frame, `return_frame` allows to acquire the frame.
It supports type casting from `return_frame` to `coroutine_handle<void>`.

```c++
// when the coroutine frame destuction need to be controlled manually,
//   `return_frame` can do the work
auto routine() -> return_frame {
    // no initial suspend
    co_await suspend_never{};
    co_return;
};

TEST_CASE("return_frame", "[return]")
{
    using namespace std::experimental;

    // invoke of coroutine will create a new frame
    auto fm = routine();

    // now the frame is 'final suspend'ed, so it can be deleted.
    auto coro = static_cast<coroutine_handle<void>>(fm);
    REQUIRE(coro == true);

    REQUIRE(coro.done());            // It must be 'final suspend'
    REQUIRE_NOTHROW(coro.destroy()); // destroy it
}
```

### Promise

The frame will remain final suspended after `co_return`.

```c++
// - Note
//      Holds the resumable function's frame
//      This type can be used when final suspend is required
class return_frame final
{
  public:
    class promise_type final
    {
      public:
        auto initial_suspend() noexcept
        {
            return std::experimental::suspend_never{};
        }
        auto final_suspend() noexcept
        {
            // !!! notice this behavior !!!
            return std::experimental::suspend_always{};
        }
        // ...
    };

  private:
    handle_type<void> frame;

  public:
    operator std::experimental::coroutine_handle<void>() const noexcept
    {
        return frame;
    }
}
```
