
> 미리 정의된 반환 타입들

Coroutine 선언/정의를 간단히 할 수 있도록, 라이브러리는 반환 타입을 지원한다.

## Void Return 

Coroutine에서는 Return보다 Suspend가 더 빈번하게 사용되기 때문에, 일반적인 Subroutine과 같이 반환 값을 사용하는 방법은 권장하지 않는다.
불필요한 개체 생성과 처리를 수행하지 않는 반환 타입으로 `return_ignore`를 사용할 수 있다.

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

`promise_type` 타입은 final suspend를 수행하지 않기 때문에, `return_ignore`를 반환하는 Coroutine의 Frame은 `co_return` 직후 소멸한다.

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

사용자가 Coroutine Frame의 소멸을 관리해야 하는 경우, 이를 위한 반환 타입으로 `return_frame`을 사용할 수 있다.
이 타입은 `coroutine_handle<void>`로의 타입변환(casting)이 가능하다.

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

이 타입을 반환하는 Coroutine은 `co_return` 직후 suspended 상태로 유지된다.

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
