
`void` return type for the coroutine function

### See Also

* [Coroutine Promise Requirements](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/n4736.pdf)

### Example

* [test/c2_return.cpp](/luncliff/coroutine/blob/1.4.2/test/c2_return.cpp)

## No Return

Since coroutine can suspend, it is not recommended that to `return` value from coroutine to its caller/resumer.
If the return can be ignored, just like `void` return, `no_return` can do the work.

```c++
using namespace coro;
// if user doesn't care about coroutine's life cycle,
//  use `no_return`.
// at least the routine will be resumed(continued) properly,
//   `co_return` will destroy the frame
auto invoke_and_forget_frame() -> no_return {
    co_await suspend_never{};
    co_return;
};

TEST_CASE("no_return", "[return]") {
    REQUIRE_NOTHROW(invoke_and_forget_frame());
}
```

### Remarks

Since `promise_type` does not final suspend, a frame of the coroutine that return `no_return` type will destroyed immediately.

```c++
namespace coro
{
// General `void` return for coroutine.
// It doesn't provide any method to get control or value from the resumable
// function
class no_return final {
  public:
    class promise_type final {
      public:
        // No suspend for init/final suspension point
        auto initial_suspend() noexcept {
            return suspend_never{};
        }
        auto final_suspend() noexcept {
            return suspend_never{};
        }
        void return_void() noexcept {
            // nothing to do because this is `void` return
        }
        void unhandled_exception() noexcept(false) {
            // customize this part
        }
    };
};
} // namespace coro
```