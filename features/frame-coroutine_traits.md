
This document covers `coroutine_traits<R, P...>`.

## Coroutine Traits (Standard)

> TBA

## Coroutine Traits (Custom)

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
