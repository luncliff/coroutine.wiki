
### See Also

* [C++ Coroutines: Understanding the promise type](https://lewissbaker.github.io/2018/09/05/understanding-the-promise-type)
* [Exploring The C++ Coroutine](https://onedrive.live.com/view.aspx?resid=94CF05740BEDC7FC!139364&ithint=file%2cpptx&authkey=!AJ3XJWccgpIPZWY)
* [Coroutine Promise Requirements (N4736)](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/n4736.pdf)

## `frame` as a `ReturnType`

When user wants to (or have to) manage the destruction of coroutine frame, `frame` opens a way to acquire the `coroutine_handle<void>`.

Basically, this type is a shallow extension of `coroutine_handle<void>`.

### Example

The type can be empty.
In the case, using `done()` member function will access to `nullptr`.

```c++
#include <coroutine/return.h>
using namespace coro;

auto coro_frame_empty_test() -> void {
    frame fh{};

    auto coro = static_cast<coroutine_handle<void>>(fh);
    REQUIRE(coro.address() == nullptr);
}
```

When the coroutine frame's destuction need to be controlled manually, just suspend(`co_await`) or return(`co_return`, the final suspend) in the function.

```c++
#include <coroutine/return.h>
using namespace coro;

auto invoke_and_suspend() -> frame {
    co_await suspend_always{};
    co_return;
};
auto coro_frame_first_suspend_test() -> void {
    auto frame = invoke_and_suspend();

    // allow access to `coroutine_handle<void>`
    //  after first suspend(which can be `co_return`)
    coroutine_handle<void>& coro = frame;
    REQUIRE(static_cast<bool>(coro)); // not null
    REQUIRE(coro.done() == false);    // it is susepended, but not return.

    frame.destroy();
}
```

### Remarks

The coroutine's frame will remain 'final suspended' after `co_return`.
See the `final_suspend` in the definiton below.

Like [`no_return`](./return-no_return.md), the type doesn't allows `co_return;`.

### Definition (Promise)

The type's size is equal to that of `coroutine_handle<void>`.

```c++
namespace coro
{
// provide interface to receive handle
class frame final : public coroutine_handle<void>, 
                    public suspend_always {
  public:
    struct promise_type final {
        auto initial_suspend() noexcept {
            return suspend_never{};
        }
        auto final_suspend() noexcept {
            return suspend_always{}; // !!!!!
        }
        void return_void() noexcept;
        void unhandled_exception() noexcept(false) {
            // customize this part
            std::terminate();
        }
        auto get_return_object() noexcept -> promise_type*;
        static auto get_return_object_on_allocation_failure() noexcept
            -> promise_type*;
    };

  public:
    void await_suspend(coroutine_handle<void> coro) noexcept;

    frame() noexcept = default;
    frame(promise_type* p) noexcept {
        this->await_suspend(coroutine_handle<promise_type>::from_promise(*p));
    }
};
static_assert(sizeof(frame) == sizeof(coroutine_handle<void>));
} // namespace coro
```


## `frame` as an `Awaitable`

The type can be also used as an awaitable to receive `coroutine_handle<void>`. 
You may think this harms the SRP(Single Responsibility Principle), 
but writing another type for the purpose will make the code tedious.

### Remark

The following example shows `frame` **doesn't guarantee** it's target(coroutine's frame) is alive.
See the following example.

In the `co_await` expression, it must be used **by reference**.

### Example

Please, be cautious.

```c++
#include <gsl/gsl>
#include <coroutine/return.h>
using namespace coro;

auto save_current_handle_to_frame(frame& fh, int& status) -> no_return {
    auto defer = gsl::finally([&]() {
        status = 3; // change state on destruction phase
    });
    status = 1;
    co_await fh; // frame type as an awaitable.
    status = 2;
    co_await fh;
    co_return;
}

auto coro_frame_awaitable_test() -> void {
    int status = 0;
    frame coro{};

    save_current_handle_to_frame(coro, status);
    REQUIRE(status == 1);

    // `frame` inherits `coroutine_handle<void>`
    coro.resume();
    REQUIRE(status == 2);

    // coroutine reached end.
    // so `defer` in the routine will change status
    coro.resume();
    REQUIRE(status == 3);

    // however, `no_return` destroyed the coroutine's frame.
    // so `destroy` through `coro` will be undefined behavior...
}
```

### Definition (Awaitable)

It inherits `await_ready` and `await_resume` from the `suspend_always` type.
However, it overrides `await_suspend` to save given handle.

```c++
namespace coro
{
// provide interface to receive handle
class frame final : public coroutine_handle<void>, 
                    public suspend_always {
  public:
    struct promise_type final;
  public:
    // override `suspend_always::await_suspend`
    // assumed to be used as an argument of `co_await` by reference
    void await_suspend(coroutine_handle<void> coro) noexcept {
        coroutine_handle<void>& self = *this;
        self = coro;
    }

    frame() noexcept = default;
    frame(promise_type* p) noexcept;
};
static_assert(sizeof(frame) == sizeof(coroutine_handle<void>));
} // namespace coro
```

