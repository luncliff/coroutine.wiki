
# Designing the coroutine channel

> This is a design note for the [`channel<T>`](../channel-overview.md), one of the oldest feature in this library.

For me, one of the inconvenience with the C++11 `future<T>` was that it can deliver only 1 object (of `T` type) with the `return`.

After I came back from the Go language in 2016, there were some `generator<T>` implementations, which uses `co_yield` to deliver value from activatee(generator coroutine) to activator(resumer subroutine) multiple times. 
Indeed there is a harmony between them. 

However, what if we want the activator either to be a coroutine function?
The question is, how can we deliver values from a coroutine to another coroutine?

### Summary

[John Bandela](https://github.com/jbandela) already talked about [the coroutine channel in CppCon 2016](https://www.youtube.com/watch?v=N3CkQu39j5I).
However, I designed [more limited one](../channel-overview.md) on my own.

```c++
auto producer(channel<int>& ch) -> no_return {
    for (int msg : {1, 2, 3, bye}) {
        auto ok = co_await ch.write(msg);
        // ok == true: we sent a value
        // ...
    }
}

auto consumer_owner() -> no_return {
    channel<int> ch{};
    producer(ch); // start a producer routine

    // the type doesn't support for-co_await for now
    for (auto [msg, ok] = co_await ch.read(); ok;
         tie(msg, ok) = co_await ch.read()) {
        // ok == true: we received a value
        if (msg == bye)
            break;
    }
}
```

You can visit more test codes for the type:

* [test/channel_read_write_nolock.cpp](https://github.com/luncliff/coroutine/blob/master/test/channel_read_write_nolock.cpp)
* [test/channel_write_read_nolock.cpp](https://github.com/luncliff/coroutine/blob/master/test/channel_write_read_nolock.cpp)
* [test/channel_write_fail_after_close.cpp](https://github.com/luncliff/coroutine/blob/master/test/channel_write_fail_after_close.cpp)
* [test/channel_read_fail_after_close.cpp](https://github.com/luncliff/coroutine/blob/master/test/channel_read_fail_after_close.cpp)
* [test/channel_race_no_leak.cpp](https://github.com/luncliff/coroutine/blob/master/test/channel_race_no_leak.cpp)
* [test/channel_ownership_consumer.cpp](https://github.com/luncliff/coroutine/blob/master/test/channel_ownership_consumer.cpp)
* [test/channel_ownership_producer.cpp](https://github.com/luncliff/coroutine/blob/master/test/channel_ownership_producer.cpp)

## Note

### Motivation

Notice that `generator<T>`'s `iterator` is not awaitable. We can't use `co_await` on it.
There is another type `async_generator<T>` which provides an awaitable iterator.
By using `co_await` on their iterators, activator function can be a coroutine and continues its work after the resume.

* From the adorable [cppcoro](https://github.com/lewissbaker/cppcoro/blob/master/test/async_generator_tests.cpp#L67)
* In this library, [`sequence<T>`](../yield-sequence.md)

> Please [let me know](https://github.com/luncliff/coroutine/issues) if there is another implementations so I can add them :)

When we're using multi-threaded code, the usecase becomes too complex to make sure which operation (produce or consume) comes first.
In the Go language, the channel can suspend both producer and consumer goroutines by affecting their scheduling.

I wanted to do the same work with more Go-like expression.

### Requirement

* **Coverage Leak**: The channel must guarantee that there is no coverage leak of the coroutine frame.
* **Invalidation**: The channel must notify its invalidation   
  so the coroutines can properly return or delegate its work somehow.

### Design
#### Concerns

* Unlike the Go channel, the type doesn't provide explicit `close` operation.

Explicit `close` is simple enough because we can just check the channel's state and break the loop.
But enforcing to use 'sentinel value' will lead to more careful design for the values and routines rather than the state polling code.

Suppose we have a `close` for the channel:
```c++
auto producer(channel<int>& ch) -> no_return {
    int msg{};
    // ...
    while(ch.closed() == false){
        co_await ch.write(msg);
        // ...
        if(cond)
            break;
    }
    ch.close(); // ok, no more value
    co_return;
}
auto consumer(channel<int>& ch) -> no_return {
    while(ch.closed() == false){
        int msg = co_await ch.read();
        // ...
    }
}
```

In this case, user will think about the state of the channel.  
The following questions can be managed by patternized code, but will always arise from the existance of `close`.

* Which line should the `close` placed?
* When it's already closed, what should I do for read/write?

When we don't have a `close`, users will think about another issue.

* When should I stop the read/write?

The question is about managing the loop, and probably they will use something like `EOF`(sentinel value).
In my perspective, it is more likely to have well-designed space for the `value_type` of the channel:

```c++
auto producer(channel<int>& ch) -> no_return {
    for (int msg : {1, 2, 3, bye}) {
        co_await ch.write(msg);
        // ...
    }
}

auto consumer(channel<int>& ch) -> no_return {
    int msg{};
    for(co_await ch.read(msg); msg != bye; 
        co_await ch.read(msg)){
        // ...
    }
}
```

### Implementation

Watching the CppCon 2016 will help you a lot for the following notes. :)

#### Making a linked list of the coroutine frames

Since coroutine frames are allocated separatly, we can use them like a node in the linked list.
In short, `channel<T>` is [a composition of 2 linked list](https://github.com/luncliff/coroutine/blob/master/interface/coroutine/channel.hpp#L271) and [1 mutex](https://github.com/luncliff/coroutine/blob/master/interface/coroutine/channel.hpp#L294) to operate correctly under multi-threaded code.

```c++
template <typename T, typename M = bypass_lock>
class channel; // by default, channel doesn't care about the race condition

template <typename T, typename M>
class channel final : internal::list<reader<T, M>>,
                      internal::list<writer<T, M>> {
    // ...
  private:
    mutex_type mtx;
}
```

To make a linked list of the coroutine frames, the type **places an objects in the coroutine frame** that containes `next` pointer.

```c++
// Coroutine based channel. User have to provide appropriate lockable
template <typename T, typename M>
class channel final : internal::list<reader<T, M>>,
                      internal::list<writer<T, M>> {
    // ...
  public:
    // place a writer in the coroutine's frame
    decltype(auto) write(reference ref) noexcept(false) {
        return writer{*this, addressof(ref)};
    }
    // place a reader in the coroutine's frame
    decltype(auto) read() noexcept(false) {
        return reader{*this};
    }
};
```

As mentioned, `writer` and `reader` holds pointer to next object 
and a reserved space to receive `coroutine_handle<void>` from their own `await_suspend`.

```c++
template <typename T, typename M>
class writer final {
  public:
    using value_type = T;
    using channel_type = channel<T, M>;

  private:
    mutable pointer ptr; // Address of value
    mutable void* frame;
    union {
        writer* next = nullptr; // Next writer in channel
        channel_type* chan;
    };
};

template <typename T, typename M>
class reader {
  public:
    using value_type = T;
    using channel_type = channel<T, M>;

  protected:
    mutable pointer ptr; // Address of value
    mutable void* frame;
    union {
        reader* next = nullptr; // Next reader in channel
        channel_type* chan;
    };
};
```

Notice that **we are placing some objects in the frame, and linking them using a pointer**.

Such an implementation can make the frame's size larger than expected.
But unless it's used with `for` statement, there will be at most 2 read/writes.
So it won't be that seriouse memory.

#### Preventing Coverage Leak

Now we have to consider RAII of the channel.
What is the proper behavior of the linked list on its destruction?
Like the `std::list<T>`, it must delete its existing nodes to prevent memory leak.
Unfortunately, this case is **really special** because the nodes are coroutines' frame.

That means, if we free the node, it will destroy all objects in the frame.
That's really brutal because it can break all existing expectations of the function that manages its frame manually (with customized `promise_type`).

So the best behavior is to resume those frames and let them recognize they can't access the channel anymore.
In [its destructor](https://github.com/luncliff/coroutine/blob/master/interface/coroutine/channel.hpp#L320), `channel<T, M>` resumes all awaiting coroutines in its linked lists.
Notice its destructor is specified `noexcept(false)` because those `resume` are not guaranteed `noexcept`.

```c++
template <typename T, typename M>
class channel {
    // ...
    ~channel() noexcept(false) // channel can't provide exception guarantee...
    {
        writer_list& writers = *this;
        reader_list& readers = *this;

        size_t repeat = 1;
        while (repeat--) {
            unique_lock lck{mtx};
            while (writers.is_empty() == false) {
                writer* w = writers.pop();
                auto coro = coroutine_handle<void>::from_address(w->frame);
                w->frame = internal::poison();  // <-- use a poison value

                coro.resume(); // <-- resume write operations
            }
            while (readers.is_empty() == false) {
                reader* r = readers.pop();
                auto coro = coroutine_handle<void>::from_address(r->frame);
                r->frame = internal::poison();

                coro.resume(); // <-- resume read operations
            }
        }
    }
}
```

Considering the behavior, user code must be changed like the following.
It receive not only a value from the channel but also one `bool` that notifies the channel is still accessible.

```c++
// Before
auto consumer(channel<int>& ch) -> no_return {
    int msg{};
    for(co_await ch.read(msg); msg != bye; 
        co_await ch.read(msg)){
        // ...
    }
}

// After
auto consumer(channel<int>& ch) -> no_return {
    // it's returning tuple, 
    //  declare memory objects using structured binding
    for (auto [msg, ok] = co_await ch.read(); ok;
         tie(msg, ok) = co_await ch.read()) {
        // ok == true: the channel is accessible
        // ...
    }
}
```

By doing so, if the reader/writer coroutines are written correctly, channel can guarantee there is no dangling coroutines in its linked lists, and prevent coverage leak of them.

#### Using a poison in `await_resume`

Return of the `co_await` expression is affected by `await_resume`.
To decide to return `true` or `false`, both `reader<T, M>` and `writer<T, M>` have to check if the poison is delivered.

```c++
// Awaitable for channel's read operation
template <typename T, typename M>
class reader {
    // ...
    auto await_resume() noexcept(false) -> tuple<value_type, bool> {
        auto t = make_tuple(value_type{}, false);
        // frame holds poision if the channel is going to be destroyed
        if (this->frame == internal::poison())
            return t;

        // Store first. we have to do this because the resume operation
        // can destroy the writer coroutine
        get<0>(t) = move(*ptr);
        if (auto coro = coroutine_handle<void>::from_address(frame))
            coro.resume();

        get<1>(t) = true;
        return t;
    }
};
```

Unlike reader, writer doesn't need to return a tuple.
So its return can be used in `if` or `while` conveniently.

```c++
// Awaitable for channel's write operation
template <typename T, typename M>
class writer final {
    // ...
    bool await_resume() noexcept(false) {
        // frame holds poision if the channel is going to destroy
        if (this->frame == internal::poison())
            return false;

        if (auto coro = coroutine_handle<void>::from_address(frame))
            coro.resume();

        return true;
    }
};
```

Here, the use of poison replaces explicit `close`.
And the signature of `await_resume` makes user to **places a boolean in the coroutine's frame, not in the channel**.

#### Skip: `await_ready` and `await_suspend`

This part will be skipped because they are purely about the implementation.
If you are really curious, visit [this page](../channel-read_write.md).

### Conclusion

The type doesn't weighted for the performance.
What I focused was to enforce intuitive code and to guide users' consideration to their behavior (and undelying semantics).

[You can run the example with the compiler explorer(MSVC)](https://godbolt.org/z/GXvfHK) or with [the wandbox(clang-8)](https://wandbox.org/permlink/an4JzzN5FjsecS0B)

#### Coverage Leak

For the requirement, channel becomes a linked list of each reader and writer.
Its operations place reader/writer object in the coroutine frame.

In the destructor, all objects in linked lists receive the poison value.

#### Invalidation (Close Status)

To detect invalidation of the channel, we check the poison value in the `await_resume` function.
It's signature enforces to make a memory object(`ok` in the example) to receive channel's status.

When the poison is delivered, `co_await` on the reader/writer will return `false`, so the user can break the loop.
This can be done without use of `close` operation.
