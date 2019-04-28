
Short description about the document

### See Also

* CppCon 2016 : Kenny Kerr & James McNellis "Putting Coroutines to Work with the Windows Runtime"
* [Using the thread pool functions](https://docs.microsoft.com/en-us/windows/desktop/ProcThread/using-the-thread-pool-functions)
* `PTP_WORK`

### Example

* [test/vs_channel.cpp](/luncliff/coroutine/blob/1.4.2/test/vs_channel.cpp#L229)

## Win32 Thread Pool Work

Change current coroutine's processor to background thread in thread pool.

### Example Code

```c++
using namespace concrt;

auto switch_to_background() -> no_return {

    auto from = GetCurrentThreadId();
    co_await ptp_work{}; // resume on thread pool
    
    auto to = GetCurrentThreadId();
    Assert::IsTrue(from != to);
}
```

Like the example. It is recommended to use it as a temporary object.

### Definition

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

The type doesn't require memory. And it is a regular type. 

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

