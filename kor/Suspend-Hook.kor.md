
> Coroutine Suspend의 사용법과 구현

## Feature Note

`suspend_hook`은 임의의 Coroutine에서 Coroutine Handle을 획득할 수 있도록 지원한다.

### Usecase

```c++
TEST_CASE("suspend_hook", "[return]")
{
    using namespace std::experimental;

    suspend_hook hk{};

    SECTION("empty")
    {
        auto coro = static_cast<coroutine_handle<void>>(hk);
        REQUIRE(coro.address() == nullptr);
    }
    // ...
}
```

예시에서 확인할 수 있는 것처럼, `suspend_hook` 개체는 `coroutine_handle<void>`로의 타입변환(casting)을 지원한다.
Coroutine이 저장되지 않은 경우, 기본 생성된 개체와 동일하다.

```c++
TEST_CASE("suspend_hook", "[return]")
{
    using namespace std::experimental;
    suspend_hook hk{};

    SECTION("resume via coroutine handle")
    {
        gsl::index status = 0;

        auto routine = [=](suspend_hook& hook, auto& status) -> return_ignore {
            status = 1;
            co_await suspend_never{};
            co_await hook;
            status = 2;
        };

        REQUIRE_NOTHROW(routine(hk, status));
        REQUIRE(status == 1);
 
        // casting and resume
        auto coro = static_cast<coroutine_handle<void>>(hk);
        coro.resume();

        REQUIRE(status == 2);
    }
}
```

### Type Definition

`co_await`의 인자로 사용된 직후 사용자의 Control Flow는 Coroutine에서 벗어나며, `suspend_hook`은 해당 Coroutine Handle을 저장한다.
**이 과정은 Thread Safe하지 않다**.

```c++
using coroutine_task_t = std::experimental::coroutine_handle<void>;

// - Note
//      Provide interface for manual resume operation after
//      being used as an argument of `co_await` *by reference*
class suspend_hook final : public std::experimental::suspend_always,
                           public coroutine_task_t
{
  public:
    // - Note
    //    Override `suspend_always::await_suspend`
    void await_suspend(coroutine_task_t rh) noexcept
    {
        coroutine_task_t& coro = *this;
        coro = std::move(rh); // update frame value. *not thread-safe*
    }
};
static_assert(sizeof(suspend_hook) == sizeof(coroutine_task_t));
```
