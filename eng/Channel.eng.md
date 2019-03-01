
```c++
#include <coroutine/channel.hpp>
```
Coroutine based channel. This is a simplified form of [channel in The Go Language](https://gobyexample.com/channels)

### See Also

  * [`<coroutine/frame.h>`](/luncliff/coroutine/wiki/Coroutine-Frame.eng) or `<experimental/coroutine>`
  * [Go Channel types](https://golang.org/ref/spec#Channel_types)
  * [CppCon 2016: John Bandela "Channels - An alternative to callbacks and futures"](https://www.youtube.com/watch?v=N3CkQu39j5I) 

### Example

  * [test/channel/vs_channel.cpp](https://github.com/luncliff/coroutine/blob/1.4/test/channel/vs_channel.cpp)

## Key Interface

The type doesn't suppor copy/move. **User should provide appropriate lockable type for its own context.**

```c++
template <typename T, typename Lockable>
class channel;

template <typename T, typename Lockable>
class reader; // implements awaitable interface
template <typename T, typename Lockable>
class writer; // implements awaitable interface

template <typename T, typename Lockable>
class channel final : internal::list<reader<T, Lockable>>,
                      internal::list<writer<T, Lockable>>
{
    static_assert(std::is_reference<T>::value == false,
                  "Using reference for channel is forbidden.");

    template <typename P>
    using coroutine_handle = typename std::experimental::coroutine_handle<P>;

  public:
    using value_type = T;
    using pointer = T*;
    using reference = T&;

    using mutex_t = Lockable;

  private:
    using reader = reader<value_type, mutex_t>;
    using reader_list = internal::list<reader>;

    using writer = writer<value_type, mutex_t>;
    using writer_list = internal::list<writer>;

    friend reader;
    friend writer;
};
```

Channel guarantees coverage of all reader/writer coroutines in its list. When a `writer` found its `reader`, or vice versa, it resumes the other's routine and then proceeds its flow. 

When `reader` can't be matched with a `writer`, it attaches itself in `channel` just before `suspend`. In the same way, `writer` attaches itself if it couldn't find `reader`. 

### Template Parameters

* `T`: an element type to deliver between reader/writer coroutines
* `Lockable`: [a basic lockable type](https://en.cppreference.com/w/cpp/named_req/BasicLockable)

### Default Operations

The type can't be copied/moved.

```c++
template <typename T, typename Lockable>
class channel final
{
  public:
    channel(const channel&) noexcept(false) = delete;
    channel(channel&&) noexcept(false) = delete;

    channel& operator=(const channel&) noexcept(false) = delete;
    channel& operator=(channel&&) noexcept(false) = delete;

    channel() noexcept(false);
    ~channel() noexcept(false);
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
template <typename T, typename Lockable>
class channel final : internal::list<reader<T, Lockable>>,
                      internal::list<writer<T, Lockable>>
{
  public:
    using value_type = T;
    using mutex_t = Lockable;

  private:
    using reader = reader<value_type, mutex_t>;
    using reader_list = internal::list<reader>;

    using writer = writer<value_type, mutex_t>;
    using writer_list = internal::list<writer>;

  private:
    mutex_t mtx{};
};
```

### Functions

| Function | Description    |
|:-----|:-----|
| `write`    | create an object that is linked to its creator(`channel`)
| `reader`   | create an object that is linked to its creator(`channel`)

```c++
template <typename T, typename Lockable>
class channel final : internal::list<reader<T, Lockable>>,
                      internal::list<writer<T, Lockable>>
  public:
    // `writer` type implements the awaitable concept
    decltype(auto) write(reference ref) noexcept(false)
    {
        return writer{*this, std::addressof(ref)};
    }
    // `reader` type implements the awaitable concept
    decltype(auto) read() noexcept(false)
    {
        return reader{*this};
    }
};
```

## Helpers

Current version uses helper types to use channel in a designed manner. The types implements awaitable interface that is required by `co_await` operator. [Reference the test code for their usage](https://github.com/luncliff/coroutine/blob/1.4/test/channel/vs_channel.cpp).

```c++
template <typename T, typename Lockable>
class reader;
template <typename T, typename Lockable>
class writer;
```

### Reader

The type supports move operation, but it is unecessary in general.

```c++
template <typename T, typename Lockable>
class reader final
{
  public:
    using pointer = T*;
    using channel_type = channel<T, Lockable>;

    friend channel_type;
    friend writer;
    friend reader_list;

  private:
    mutable pointer ptr; // Address of value
    mutable void* frame; // Resumeable Handle
    union {
        reader* next = nullptr; // Next reader in channel
        channel_type* chan;     // Channel to push this reader
    };

  private:
    explicit reader(channel_type& ch) noexcept(false);
    reader(const reader&) noexcept(false) = delete;
    reader& operator=(const reader&) noexcept(false) = delete;

  public:
    reader(reader&& rhs) noexcept(false);
    reader& operator=(reader&& rhs) noexcept(false);
  public:
    bool await_ready() const noexcept(false);
    void await_suspend(coroutine_handle<void> rh) noexcept(false);
    auto await_resume() noexcept(false) -> std::tuple<value_type, bool>;
};
```

| Function | Description    |
|:-----|:-----|
| `await_ready`    | Returns `true` if there is a waiting `writer` instance in the channel
| `await_suspend`   | Start waiting in the channel's reader list
| `await_resume`   | Resumes both `writer` and ifself when the read was successful. Returned tuple containes `false` if the channel is going to be destroyed(closed).

![Fig: Reader-Writer Resume](/luncliff/coroutine/wiki/images/Channel.Reader.png)  

### Writer

The type supports move operation, but it is unecessary in general.

```c++
template <typename T, typename Lockable>
class writer final
{
  public:
    using pointer = T*;
    using channel_type = channel<T, Lockable>;

    friend channel_type;
    friend reader;
    friend writer_list;

  private:
    mutable pointer ptr; // Address of value
    mutable void* frame; // Resumeable Handle
    union {
        writer* next = nullptr; // Next writer in channel
        channel_type* chan;     // Channel to push this writer
    };

  private:
    explicit writer(channel_type& ch, pointer pv) noexcept(false);
    writer(const writer&) noexcept(false) = delete;
    writer& operator=(const writer&) noexcept(false) = delete;

  public:
    writer(writer&& rhs) noexcept(false);
    writer& operator=(writer&& rhs) noexcept(false);

  public:
    bool await_ready() const noexcept(false);
    void await_suspend(coroutine_handle<void> _rh) noexcept(false);
    bool await_resume() noexcept(false);
};
```

| Function | Description    |
|:-----|:-----|
| `await_ready`    | Returns `true` if there is a waiting `reader` instance in the channel
| `await_suspend`   | Start waiting in the channel's writer list
| `await_resume`   | Resumes both `reader` and ifself the write was successful. Return `false` if the channel is going to be destroyed(closed). 


![Fig: Writer-Reader Resume](/luncliff/coroutine/wiki/images/Channel.Writer.png)  