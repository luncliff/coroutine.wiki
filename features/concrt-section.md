
### See Also

* [Concept: `BasicLockable`](https://en.cppreference.com/w/cpp/named_req/BasicLockable)

## `section`: Critical Section

A basic lockable type with System API. The type is not copyable and movable.  
The purpose of this type is to provide a thin wrapper **to use a lockable type in this library's test codes**.

```c++
namespace concrt
{
class section final : no_copy_move {
    // ...
  public:
    _INTERFACE_ section() noexcept(false);
    _INTERFACE_ ~section() noexcept;

    _INTERFACE_ bool try_lock() noexcept;
    _INTERFACE_ void lock() noexcept(false);
    _INTERFACE_ void unlock() noexcept(false);
};
} // namepace concrt
```

### Definition (Windows)

With Win32 API, It uses `CRITICAL_SECTION` instead of `SRWLock`.
Even though `SRWLock` doesn't require deallocation and possibly good for performance reason, 
`CRITICAL_SECTION` is used since the type is for test code.

```c++
namespace concrt
{
//  Standard lockable with win32 criticial section
class section final : CRITICAL_SECTION, no_copy_move {
    // ...
};
} // namepace concrt
```

### Definition (POSIX)

With POSIX API, it uses `pthread_rwlock_t`. The type's existance is only for platform compatibility of test codes.

The type was written with `pthread_mutex_t` to replace `std::mutex` in test code.
The reason was that some test codes required different setting like `PTHREAD_PRIO_NONE`.


```c++
namespace concrt
{
//  Standard lockable with pthread reader writer lock
class section final : no_copy_move {
    pthread_rwlock_t rwlock;
    // ...
};
} // namepace concrt
```

### Example

```c++
#include <coroutine/concrt.h>
using namespace concrt;

void perform_with_lock(section& m){
    std::lock_guard lck{m};
    // do some work...
}
```

In this library:

* [test/channel_race_no_leak.cpp](https://github.com/luncliff/coroutine/blob/master/test/channel_race_no_leak.cpp#L10)
