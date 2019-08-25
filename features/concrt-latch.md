
### See Also

* Go Language: [`sync.WaitGroup`](https://golang.org/pkg/sync/#WaitGroup)
* C++ Concurrency TS: [Latch](https://en.cppreference.com/w/cpp/experimental/latch)

## [`latch`](https://en.cppreference.com/w/cpp/experimental/latch)

The type is used for synchronization in fork-join scenario.  
It will be removed when it C++ Concurrency TS becomes available.

Visit the [cppreference.com](https://en.cppreference.com/w/cpp/experimental/latch) for the detailed explaination. Latch in this library has slightly different interface with that of the concurrency TS

```c++
namespace concrt
{
//	A temporary implementation of `std::experimental::latch`
class latch final : no_copy_move {
  public:
    _INTERFACE_ explicit latch(uint32_t count) noexcept(false);
    _INTERFACE_ ~latch() noexcept = default;

    _INTERFACE_ void count_down_and_wait() noexcept(false);
    _INTERFACE_ void count_down(uint32_t n = 1) noexcept(false);
    _INTERFACE_ bool is_ready() const noexcept;
    _INTERFACE_ void wait() noexcept(false);
};
} // namespace concrt
```

### Definition (Windows)

The implementation uses Win32 Event object and a counter using `<atomic>`.
The `win32_event` here doesn't support `co_await` expression.

```c++
namespace concrt
{
class latch {
    atomic_uint64_t ref{};
    mutable win32_event ev{};
    // ...
};
} // namespace concrt
```

### Definiton (POSIX)

The implementation uses `pthread_cond_t` and `pthread_mutex_t`.
It checks [spurious wake-up](https://github.com/luncliff/coroutine/blob/master/modules/posix/concrt.cpp#L84) so it can [wait without timeout](https://en.cppreference.com/w/cpp/experimental/latch/wait) like the concurrency TS.

```c++
namespace concrt
{
class latch {
    atomic_uint64_t ref{};
    pthread_cond_t cv{};
    pthread_mutex_t mtx{};
    // ...
};
} // namespace concrt
```

### Example

* [Wait for multiple times](https://github.com/luncliff/coroutine/blob/master/test/latch_wait_multiple_times.cpp)
* [Throws exception when counter becomes negative](https://github.com/luncliff/coroutine/blob/master/test/latch_throws_negative_from_positive.cpp)
* [test/channel_race_no_leak.cpp](https://github.com/luncliff/coroutine/blob/master/test/channel_race_no_leak.cpp#L35)
* [test/net_echo_tcp.cpp](https://github.com/luncliff/coroutine/blob/master/test/net_echo_tcp.cpp#L165)
