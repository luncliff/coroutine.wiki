
Coroutine based channel. This is a simplified form of [channel in The Go Language](https://gobyexample.com/channels)

### See Also

* [Go Channel types](https://golang.org/ref/spec#Channel_types)
* [CppCon 2016: John Bandela "Channels - An alternative to callbacks and futures"](https://www.youtube.com/watch?v=N3CkQu39j5I) 

### Example

* [test/vs_channel.cpp](https://github.com/luncliff/coroutine/blob/1.4.2/test/vs_channel.cpp)

## Channel with a lockable

The type doesn't suppor copy/move. User should provide appropriate lockable type for its own context.

```c++
namespace coro 
{
// Coroutine based channel. User have to provide appropriate lockable
template <typename T, typename M = bypass_lock>
class channel; // by default, channel doesn't care about the race condition
               // allow `channel<T>` declaration
template <typename T, typename M>
class reader;
template <typename T, typename M>
class writer;
} // namespace coro
```

Channel guarantees coverage of all reader/writer coroutines in its list. When a [`writer`](/luncliff/coroutine/wiki/channel.hpp-read_write) found its [`reader`](/luncliff/coroutine/wiki/channel.hpp-read_write), or vice versa, it resumes the other's routine and then proceeds its flow. 

When `reader` can't be matched with a `writer`, it attaches itself in `channel` just before `suspend`. In the same way, `writer` attaches itself if it couldn't find `reader`. 

### Template Parameters

* `T`: an element type to deliver between reader/writer coroutines
* `M`: [a basic lockable type](https://en.cppreference.com/w/cpp/named_req/BasicLockable)

### Default Operations

The type can't be copied/moved.

```c++
template <typename T, typename M>
class channel final
{
  public:
    channel(const channel&) noexcept(false) = delete;
    channel(channel&&) noexcept(false) = delete;
    channel& operator=(const channel&) noexcept(false) = delete;
    channel& operator=(channel&&) noexcept(false) = delete;

    channel() noexcept(false);
    ~channel() noexcept(false); // !!!!
};    
```

**Notice that its destructor throws exception**. In the destructor, the channel resumes its coroutines. the destructor throws if and only if one of the resumed coroutines throw an exception.

### Member Variables

Since stackless coroutines are heap-allocated, it uses linked list to those coroutines without additional allocation.

| Member | Description    |
|:-----|:-----|
| `reader_list`   | linked list of reader coroutines.
| `writer_list`   | linked list of writer coroutines.
| `mtx`   | mutex to provide delivery without race between reader/writer coroutines.

```c++
template <typename T, typename M>
class channel final : internal::list<reader<T, M>>,
                      internal::list<writer<T, M>> {
    static_assert(is_reference<T>::value == false,
                  "reference type can't be channel's value_type.");
                  
    using mutex_type = M;
  private:
    mutex_type mtx{};

  public:
    decltype(auto) write(reference ref) noexcept(false) {
        return writer{*this, addressof(ref)};
    }
    decltype(auto) read() noexcept(false) {
        return reader{*this};
    }
};
```

### Functions

| Function | Description    |
|:-----|:-----|
| `write`    | create a writer object for the given `channel`
| `read`     | create a reader object for the given `channel`

```c++
template <typename T, typename M>
class reader;
template <typename T, typename M>
class writer;

template <typename T, typename M>
class channel final : internal::list<reader<T, M>>,
                      internal::list<writer<T, M>> {
  public:
    // `writer` type implements the awaitable concept
    decltype(auto) write(reference ref) noexcept(false) {
        return writer{*this, addressof(ref)};
    }
    // `reader` type implements the awaitable concept
    decltype(auto) read() noexcept(false) {
        return reader{*this};
    }
};
```
