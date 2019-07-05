
Current version uses helper types to use channel in a designed manner.

```c++
namespace coro 
{

template <typename T, typename M>
class channel; 
template <typename T, typename M>
class peeker;

} // namespace coro
```

### See Also

* [Channel Concept](./channel-overview.md)
* [Channel Read/Write](.//channel-read_write.md)

### Example

* [test/channel_select_bypass_empty.cpp](https://github.com/luncliff/coroutine/blob/1.4.3/test/channel_select_bypass_empty.cpp)
* [test/channel_select_type_match.cpp](https://github.com/luncliff/coroutine/blob/1.4.3/test/channel_select_type_match.cpp)
* [test/channel_select_peek_all_cases.cpp](https://github.com/luncliff/coroutine/blob/1.4.3/test/channel_select_peek_all_cases.cpp)

## Channel Non-blocking Select

### Short Example
```c++
using namespace coro;

using u32_chan_t = channel<uint32_t>;
using i32_chan_t = channel<int32_t>;

TEST_METHOD(channel_select_match_one)
{
    u32_chan_t ch1{};
    i32_chan_t ch2{};

    write_to(ch1, 17u);
    
    select( ch2, // empty channel. bypass
            [](auto v) {
                static_assert(is_same_v<decltype(v), int32_t>);
                Assert::Fail(L"select on empty channel must bypass");
            },

            ch1, // if the channel has a writer, peek and invoke callback
            [](auto v) -> no_return {
                static_assert(is_same_v<decltype(v), uint32_t>);
                Assert::IsTrue(v == 17u);
                co_await suspend_never{};
            });
}
```

### Selecting a pair from arguments

To support expression like above, `select` received a number of pairs of channel and functions. The functions can be a coroutine. However, their return object will be truncated.

```c++
namespace coro
{
//  Invoke `select` for each pairs (channel + function)
template <typename... Args, typename ChanType, typename FuncType>
void select(ChanType& ch, FuncType&& fn, Args&&... args) noexcept(false) {
    // evaluate
    select(ch, forward<FuncType&&>(fn));
    // try next pair
    return select(forward<Args&&>(args)...);
}
} // namespace coro
```

For each pair, `select` test the channel and consume writer coroutines.

```c++
namespace coro
{
//  If the channel is readable, acquire the value and the function.
template <typename T, typename M, typename Fn>
void select(channel<T, M>& ch, Fn&& fn) noexcept(false) {
    static_assert(sizeof(reader<T, M>) == sizeof(peeker<T, M>));
    peeker<T, M> p{ch};     // peeker will move element
    T storage{};            //    into the call stack

    p.peek();               // the channel has waiting writer?
    if (p.acquire(storage)) // acquire + resume writer
        fn(storage);        // invoke the function
}
} // namespace coro
```

### Channel Peek Operation

`peeker<T, M>` is quite simple. 

| Function | Description    |
|:-----|:-----|
| `peek`    | test the channel if there is a waiting writer coroutine. if so, fetch it.
| `acquire` | return `false` if there was no writer. Move the value from writer coroutine to local storage. writer coroutine will be resumed.

```c++
namespace coro{

// Extension of channel reader for subroutines
template <typename T, typename M>
class peeker final : protected reader<T, M> {
    using value_type = T;
    using channel_type = channel<T, M>;

  public:
    void peek() const noexcept(false) {
        // since there is no suspension, use scoped locking
        unique_lock lck{this->chan->mtx};
        if (this->chan->writer_list::is_empty() == false) {
            writer* w = this->chan->writer_list::pop();
            swap(this->ptr, w->ptr);
            swap(this->frame, w->frame);
        }
    }

    bool acquire(value_type& storage) noexcept(false) {
        // if there was a writer, take its value
        if (this->ptr == nullptr)
            return false;
            
        storage = move(*this->ptr);
        // resume writer coroutine
        if (auto coro = coroutine_handle<void>::from_address(this->frame))
            coro.resume();
        return true;
    }
};

} // namespace coro
```