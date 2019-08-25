# Win32 Thread Pool Work + Coroutine

### See Also

* CppCon 2016 : Kenny Kerr & James McNellis "Putting Coroutines to Work with the Windows Runtime"
* [Using the thread pool functions](https://docs.microsoft.com/en-us/windows/desktop/ProcThread/using-the-thread-pool-functions)
* [MSDN: `CreateThreadpoolWork`](https://docs.microsoft.com/en-us/windows/win32/api/threadpoolapiset/nf-threadpoolapiset-createthreadpoolwork)
* [WandBox example: A function that selects its thread](https://wandbox.org/permlink/6FGKZjuzjNYoSmI1)

## `ptp_work`

Change current coroutine's execution thread to background thread in the windows thread pool.

### Example

```c++
#include <coroutine/return.h> // for `no_return`
#include <coroutine/concrt.h>

using namespace coro; // for `no_return`
using namespace concrt;

// the example might fail because of the constant folding
auto switch_to_background() -> no_return {
    auto before = GetCurrentThreadId();
    co_await ptp_work{}; // resume on thread in the pool
    
    auto after = GetCurrentThreadId();
    Assert::IsTrue(before != after);
}
```

Like the example, 
it is recommended to use it as a temporary object.

### Definition

* [modules/windows/concrt.cpp](https://github.com/luncliff/coroutine/blob/master/modules/windows/concrt.cpp)

```c++
namespace concrt
{
//  Move into the win32 thread pool and continue the routine
class ptp_work final : public suspend_always {
    static void __stdcall resume_on_thread_pool( //
        PTP_CALLBACK_INSTANCE, PVOID, PTP_WORK);

  public:
    _INTERFACE_ auto suspend(coroutine_handle<void> coro) noexcept -> uint32_t;
};
} // namepace concrt
```

### Default Operations

The type doesn't require memory (0-byte size). And it is a regular type. 

### Functions

| Function | Description    |
|:-----|:-----|
| `suspend`   | send the given `coroutine_handle<void>` to background
| `await_suspend` | coroutine code is generated in importing code. throws error if an error is occurred.

```c++
namespace concrt
{
//  Move into the win32 thread pool and continue the routine
class ptp_work final : public suspend_always {
  public:
    _INTERFACE_ auto suspend(coroutine_handle<void> coro) noexcept -> uint32_t;
    
    // Lazy code generation in importing code by header usage.
    void await_suspend(coroutine_handle<void> coro) noexcept(false) {
        if (const auto ec = suspend(coro))
            throw system_error{static_cast<int>(ec), system_category(),
                               "CreateThreadpoolWork"};
    }
};
} // namepace concrt
```

