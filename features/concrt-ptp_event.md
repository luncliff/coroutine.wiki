
# Win32 Event Object + Coroutine

### See Also

* [MSDN: Using Event Objects](https://docs.microsoft.com/en-us/windows/win32/sync/using-event-objects)

## `ptp_event`

Awaitable event with the Windows Thread Pool API.
Allows mutliple usage with 1 instance. But only 1 `co_await` is possible each time.

### Example

* [Wait until signal](https://github.com/luncliff/coroutine/blob/master/test/event_win_signal.cpp)
* [Cancel](https://github.com/luncliff/coroutine/blob/master/test/event_win_cancel.cpp)

```c++
#include <coroutine/concrt.h>
#include <coroutine/return.h>

using namespace concrt;
using namespace coro;

auto wait_an_event(ptp_event& wo, atomic_flag& flag) -> no_return {
    // wait for set or cancel
    // `co_await` will forward `GetLastError` if canceled.
    if (DWORD ec = co_await wo) {
        FAIL_WITH_MESSAGE(system_category().message(ec));
        co_return;
    }
    flag.test_and_set();
}

auto ptp_event_set_test() {
    // Notice that the Event Object is managed separately.
    HANDLE ev = CreateEventEx(nullptr, nullptr, //
                              CREATE_EVENT_MANUAL_RESET, //
                              EVENT_ALL_ACCESS);
    auto on_return = gsl::finally([ev]() {
        CloseHandle(ev);
    });

    ptp_event waitable{ev};
    atomic_flag flag = ATOMIC_FLAG_INIT;

    wait_an_event(waitable, flag);
    SetEvent(ev);

    SleepEx(3, true); // give time to the waiting threas set the `flag`
    REQUIRE(flag.test_and_set());
}
```

### Definition

* [modules/windows/concrt.cpp](https://github.com/luncliff/coroutine/blob/master/modules/windows/concrt.cpp)

```c++
class ptp_event final : no_copy_move {
    HANDLE wo{};

  private:
    // WAITORTIMERCALLBACK
    static void __stdcall wait_on_thread_pool(PVOID, BOOLEAN);

  public:
    explicit ptp_event(HANDLE target) noexcept(false);
    ~ptp_event() noexcept;

    void cancel() noexcept;

    bool await_ready() noexcept;
    void await_suspend(coroutine_handle<void> coro) noexcept(false);
    uint32_t await_resume() noexcept;
};
```

Since it uses `INFINITE` wait, user must make sure one of `SetEvent` or `cancel` will happen on the object.

### Default Operations

The type is not copyable and movable.

### Functions

| Function | Description    |
|:-----|:-----|
| `cancel`   | Cancel the waiting `ptp_event`. The waiting coroutine will be resumed automatically by the Win32 thread.
| `await_ready`| Always returns `false` (`suspend_always`)
| `await_suspend` | Attach a background thread work to wait the `SetEvent`
| `await_resume` | Unregister the wait operation so it can be used again.

