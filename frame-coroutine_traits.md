
> This document is under progress...

This document explains usage of `coroutine_traits<R, P...>`.

### See Also

* [n4736](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/n4736.pdf)

### Coroutine Traits

Unlike libc++ or VC++, current version doesn't allow SFINAE.

```c++
namespace std::experimental
{
    // traits to enforce member `promise_type`
    template <typename ReturnType, typename... Args>
    struct coroutine_traits
    {
        using promise_type = typename ReturnType::promise_type;
    };
}
```
