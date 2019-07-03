
Synchronization for fork-join scenario.  
It will be removed when it C++ Concurrency TS becomes available.

### See Also

* Go Language: [`sync.WaitGroup`](https://golang.org/pkg/sync/#WaitGroup)
* C++ Concurrency TS: [Latch](https://en.cppreference.com/w/cpp/experimental/latch)

### Example

* [test/c2_concrt.cpp](/luncliff/coroutine/blob/1.4.2/test/c2_concrt.cpp)

## Latch

Visit the [cppreference.com](https://en.cppreference.com/w/cpp/experimental/latch) for the detailed explaination. Latch in this library has slightly different interface with that of Concurrency TS

```c++
namespace concrt
{
//	A temporary implementation of `std::experimental::latch`
class latch final : no_copy_move {
    // for win32
    atomic_uint64_t ref{};
    mutable win32_event ev{};
    // for posix
    atomic_uint64_t ref{};
    pthread_cond_t cv{};
    pthread_mutex_t mtx{};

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

