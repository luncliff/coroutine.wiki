
Coroutine function returns an object for first suspend or first return.

### See Also

* [n4736](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/n4736.pdf)
  * Coroutine Promise Requirements

### Example

* [test/c2_return.cpp](/luncliff/coroutine/blob/1.4.2/test/c2_return.cpp)

## Frame Return 

When user can (and have to) manage the destruction of coroutine frame, `frame` allows to acquire the `coroutine_handle<void>`.

```c++
// when the coroutine frame destuction need to be controlled manually,
//  just return `coroutine_handle<void>`.
// `<coroutine/return.h>` supports template specialization of
// `coroutine_traits` for the case. The type implements...
//      return_void
//      initial_suspend  -> suspend_never
//      final_suspend    -> suspend_always
auto invoke_and_get_frame_after_first_suspend() -> frame {
    co_await suspend_never{};
    co_return; // only void return
};

TEST_CASE("get coroutine_handle after first suspend ", "[return]") {
    auto frame = invoke_and_get_frame_after_first_suspend();

    // allow access to `coroutine_handle<void>`
    //  after first suspend(which can be `co_return`)
    coroutine_handle<void>& coro = frame;
    REQUIRE(static_cast<bool>(coro)); // not null
    REQUIRE(coro.done());             // expect final suspended
    REQUIRE_NOTHROW(coro.destroy());  // destroy it
}
```

### Remarks

The frame will remain final suspended after `co_return`.

```c++
class frame final : public coroutine_handle<void>, public suspend_always {
  public:
    struct promise_type final {
        auto initial_suspend() noexcept {
            return suspend_never{};
        }
        auto final_suspend() noexcept {
            return suspend_always{};
        }
        void return_void() noexcept {
            // nothing to do because this is `void` return
        }
        void unhandled_exception() noexcept(false) {
            // customize this part
        }
        auto get_return_object() noexcept -> promise_type* {
            return this;
        }
        static auto get_return_object_on_allocation_failure() noexcept
            -> promise_type* {
            return nullptr;
        }
    };

  public:
    // override `suspend_always::await_suspend`
    // provide interface to receive handle after being used as an argument of
    // `co_await` by reference
    void await_suspend(coroutine_handle<void> coro) noexcept {
        coroutine_handle<void>& self = *this;
        self = coro;
    }

    frame() noexcept = default;
    frame(promise_type* p) noexcept {
        this->await_suspend(coroutine_handle<promise_type>::from_promise(*p));
    }
};
static_assert(sizeof(frame) == sizeof(coroutine_handle<void>));

} // namespace coro
```

## Frame Awaitable

The type can be also used as an awaitable to receive `coroutine_handle<void>`. You may think this support harms the Single Responsibility Principle, writing another type for this will make the code tedious.

```c++
using namespace coro;

auto save_current_handle_to_frame(frame& fh, int& status) -> no_return {
    auto defer = gsl::finally([&]() {
        status = 3; // change state on destruction phase
    });
    status = 1;

    co_await fh; // frame holder is also an awaitable.
    status = 2;

    co_await fh;
    co_return;
}

TEST_CASE("save coroutine_handle to frame object", "[return]") {
    int status = 0;
    frame coro{};

    save_current_handle_to_frame(coro, status);
    REQUIRE(status == 1);

    coro.resume(); // `frame` inherits `coroutine_handle<void>`
    REQUIRE(status == 2);

    coro.resume();        // coroutine reached end.
    REQUIRE(status == 3); // so `defer` in the routine will change status
}
```
