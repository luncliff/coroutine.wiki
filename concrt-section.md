
> This document is under progress...

A basic lockable type with System API

### See Also

* https://en.cppreference.com/w/cpp/named_req/BasicLockable

## Critical Section

### Definition

With Win32 API. It uses `CRITICAL_SECTION` instead of `SRWLock`.

```c++
namespace concrt
{
//  Standard lockable with win32 criticial section
class section final : CRITICAL_SECTION, no_copy_move {
  public:
    _INTERFACE_ section() noexcept(false);
    _INTERFACE_ ~section() noexcept;

    _INTERFACE_ bool try_lock() noexcept;
    _INTERFACE_ void lock() noexcept(false);
    _INTERFACE_ void unlock() noexcept(false);
};
} // namepace concrt
```

With POSIX API, it uses `pthread_rwlock_t`.

```c++
namespace concrt
{
//  Standard lockable with pthread reader writer lock
class section final : no_copy_move {
    pthread_rwlock_t rwlock;

  public:
    _INTERFACE_ section() noexcept(false);
    _INTERFACE_ ~section() noexcept;

    _INTERFACE_ bool try_lock() noexcept;
    _INTERFACE_ void lock() noexcept(false);
    _INTERFACE_ void unlock() noexcept(false);
};
} // namepace concrt
```
