

### See Also

* [C++ coroutiness: Understanding the promise type](https://lewissbaker.github.io/2018/09/05/understanding-the-promise-type)
* [Exploring The C++ coroutines](https://onedrive.live.com/view.aspx?resid=94CF05740BEDC7FC!139364&ithint=file%2cpptx&authkey=!AJ3XJWccgpIPZWY)
* [Coroutine Promise Requirements (N4736)](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/n4736.pdf)

## `no_return`

This is a `void` return type for the general coroutine functions.
Since a coroutine might suspend without return, it is not recommended to rely heavily on `co_return` from its caller/resumer.
If the return can be ignored, class `no_return` can do the work.

### Remarks

Since the `promise_type` does not final suspend, a frame of the coroutine that return `no_return` type **will be destroyed immediately**.

### Example

If you doesn't care about coroutine's life cycle, use `no_return`.
At least the routine will be resumed(continued) properly, `co_return` will destroy the frame

```c++
#include <coroutine/return.h>
using namespace coro;

auto fire_and_forget() -> no_return {
    co_await suspend_never{};
    co_return;
};

auto example_caller() -> void { 
    fire_and_forget();  // spawn a new coroutine frame.
                        // the routine will be finished somehow 
                        //  and destroy the frame.

    // do some other works ...
}
```

### Definition

It's definition is in the [`<coroutine/return.h>`](https://github.com/luncliff/coroutine/blob/master/interface/coroutine/return.h#L23)

```c++
namespace coro
{
// General `void` return for the coroutine functions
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
            std::terminate();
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
    no_return(const promise_type*) noexcept {
        // the type truncates all given info about its frame
    }
};
} // namespace coro
```

Possible customization points are ...

* `unhandled_exception`:  
  [We can throw the exception again and handle it](https://www.youtube.com/watch?v=MiKxfdkMJW8), but mostly it depends on the scenario. This version assumes it's a somthing irrecoverable.
* `get_return_object_on_allocation_failure`:  
  with `operator new` and `operator delete`, you can customise memory management for the coroutine frames.
