
```c++
#include <coroutine/sync.h>
```

Go language style fork-join helper. The header will be removed when it becomes replacable to C++ standard library.

### See Also

  * golang: [`sync.WaitGroup`](https://golang.org/pkg/sync/#WaitGroup)
  * c++ standard: [`conditional_variable`](https://en.cppreference.com/w/cpp/thread/condition_variable)
  * c++ concurrency ts: [`latch`](https://en.cppreference.com/w/cpp/experimental/latch)

### Example

  * link to test codes

## Key Interface

The type has internal counter for `done` and `wait`. It uses `milliseconds` for its timeout. 
Before its usage, user must `add` number of coroutines to `wait`

```c++
#include <chrono>

class wait_group final
{
  public:
    using duration = std::chrono::milliseconds;

    void add(uint16_t delta) noexcept;
    void done() noexcept;
    bool wait(duration d) noexcept(false);
};
```

The type is not reusable after `wait` returns `true`. Its behavior is undefined for the re-use.  
The type is **thread-safe**.

### Default Operations

The type is not copyable/movable.

```c++
class wait_group final
{
  public:
    wait_group(wait_group&) = delete;
    wait_group(wait_group&&) = delete;
    wait_group& operator=(wait_group&) = delete;
    wait_group& operator=(wait_group&&) = delete;

    wait_group() noexcept(false);
    ~wait_group() noexcept;
};
```

### Member Variables

The type uses the underlying system's event API and counter.

| Member | Description    |
|:-----|:-----|
| `storage`   | reserve enough size to provide platform compatibility

```c++
class wait_group final
{
  private:
    const uint64_t storage[16]{};
};
```

### Functions

| Function | Description    |
|:-----|:-----|
| `add`   | Increate the internal counter
| `done`   | Notify and decrease the internal counter
| `wait`   | Wait for the given timeout. Return `true` if and only if its counter becomes 0. Return `false` if timeout or some cancellation occurs to continue async I/O.

```c++
class wait_group final
{
  public:
    using duration = std::chrono::milliseconds;

    void add(uint16_t delta) noexcept;
    void done() noexcept;
    bool wait(duration d) noexcept(false);
};
```
