
> This document is under progress...

`<coroutine/frame.h>` containes definition of suspend helper types that can be used for `initial_suspend` and `final_suspend`.

### See Also

* [n4736](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/n4736.pdf)

### Suspend Types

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
