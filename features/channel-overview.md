
# Overview: Coroutine based channel

This is a simplified form of [channel in The Go Language](https://gobyexample.com/channels). Just like this library, several C++ coroutines libraries already has their own implementation of the concept.

So it might be redundant to have another implementation in this repositoty, but this is one of the very first type I've wrote after the feature becomes available. 
Debugging its examples will help you to enhance understanding of the coroutine and which trick can be possible.

### See Also

* [Go Channel types](https://golang.org/ref/spec#Channel_types)
    * [A Tour of Go: Channels](https://tour.golang.org/concurrency/2)
* [CppCon 2016: John Bandela "Channels - An alternative to callbacks and futures"](https://www.youtube.com/watch?v=N3CkQu39j5I) 

If you're first with the concept, I strongly recommend you to see the talk above 
even though I've implemented it in a different way. 

### Example

* [test/channel_read_write_nolock.cpp](https://github.com/luncliff/coroutine/blob/1.4.3/test/channel_read_write_nolock.cpp)
* [test/channel_write_read_nolock.cpp](https://github.com/luncliff/coroutine/blob/1.4.3/test/channel_write_read_nolock.cpp)
* [test/channel_write_fail_after_close.cpp](https://github.com/luncliff/coroutine/blob/1.4.3/test/channel_write_fail_after_close.cpp)
* [test/channel_read_fail_after_close.cpp](https://github.com/luncliff/coroutine/blob/1.4.3/test/channel_read_fail_after_close.cpp)
* [test/channel_race_no_leak.cpp](https://github.com/luncliff/coroutine/blob/1.4.3/test/channel_race_no_leak.cpp)

## Channel with a [`Lockable`](https://en.cppreference.com/w/cpp/named_req/Lockable)

When `channel<T>` is used, which means that `bypass_lock` is used, channel doesn't care about the race condition (NOT MT-safe).
Therefore, user have to provide an appropriate Lockable type and instance if it must be MT-safe

As a result, **the type doesn't support copy/move** since typically those operations are unavailable for Lockable objects.

```c++
namespace coro 
{
//
// The channel is a stream of values.
// `channel<T>` isn't MT-safe (using `bypass_lock`).
// 
template <typename T, typename M = bypass_lock>
class channel;

// There are some helper types which implements the operations

template <typename T, typename M>
class reader;
template <typename T, typename M>
class writer;

} // namespace coro
```

Channel guarantees coverage of all reader/writer coroutines in its list. When a [`writer`](./channel-read_write.md) found its [`reader`](./channel-read_write.md), or vice versa, it resumes the other's routine and then proceeds its flow. 

When `reader` can't be matched with a `writer`, it attaches itself in `channel` just before `suspend`. In the same way, `writer` attaches itself if it couldn't find `reader`. 

### Template Parameters

* `T`: An element type to deliver between reader/writer coroutines
* `M`: **Must** be [a `BasicLockable` type](https://en.cppreference.com/w/cpp/named_req/BasicLockable)

### Default Operations

As mentioned above, the type can't be copied/moved.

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

**Notice that its destructor throws exception**. 
In the destructor, the channel resumes its pending coroutines. 
The destructor throws if (and only if) one of the resumed coroutines throws an exception.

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
