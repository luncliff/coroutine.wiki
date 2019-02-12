
> Coroutine Suspend의 사용법과 구현

## Feature Note

`suspend_queue`는 사용자가 Coroutine을 중지(suspend)시키고, 원하는 시점에 획득(fetch)하여 재시작(resume)하는 일련의 과정을 연속적으로 수행할 수 있도록 지원한다. 

### Usecase

아래 코드는 `suspend_queue`를 사용해 Worker Thread를 사용하는 것을 보여준다.

```c++
TEST_METHOD(suspend_queue_one_worker_thread)
{
    suspend_queue sq{};
    
    // do work with 1 thread
    thread worker{[&sq]() {
        coroutine_task_t coro{};

        while (sq.try_pop(coro) == false)  // <---- non-blocking pop
            this_thread::sleep_for(1s);

        coro.resume(); // <--- resume *once*
    }};

    using thread_id_t = std::thread::id;

    auto routine = [&sq](thread_id_t& invoke_id,
                         thread_id_t& resume_id) -> return_ignore {
        invoke_id = this_thread::get_id();

        co_await sq.wait(); // <---- move into the queue
        resume_id = this_thread::get_id();
    };

    thread_id_t id1{}, id2{};
    routine(id1, id2);

    auto worker_id = worker.get_id();
    worker.join();
    Assert::IsTrue(id1 != id2);
    Assert::IsTrue(id1 == this_thread::get_id()); // invoke id == this thread
    Assert::IsTrue(id2 == worker_id);             // resume id == worker thread
}
```

### Type Definition

경우에 따라 사용자는 `push`를 통해 직접 Coroutine Handle을 Enqueue할 수 있으며, `wait`을 호출하면 `co_await`의 실행인자로 사용될 수 있는 awaitable을 반환한다. 

```c++
// - Note
//      Interface to suspend coroutines and fetch them *manually*.
class suspend_queue final
{
  public:
    // ...
    _INTERFACE_ void push(coroutine_task_t coro) noexcept(false);
    _INTERFACE_ bool try_pop(coroutine_task_t& coro) noexcept;
    // ..

    auto wait() noexcept
    {
        // awaitable for suspend queue
        class redirect_to final : public std::experimental::suspend_always
        {
            suspend_queue& sq;

          public:
            redirect_to(suspend_queue& q) noexcept : sq{q}
            {
            }
            // override `suspend_always::await_suspend`
            void await_suspend(coroutine_task_t coro) noexcept(false)
            {
                return sq.push(coro);
            }
        };
        static_assert(sizeof(redirect_to) == sizeof(void*));
        return redirect_to{*this};
    }
};
```

#### Lock-based Queue

현재 이 기능은 Lock을 사용하는 Queue를 사용하여 구현되었다.  
다만 Queue는 용량(capacity)의 제한이 있으며, 가능한 Coroutine Handle의 생산자와 소비자의 속도를 조율할 필요가 있다.

```c++
class lock_cond_queue_t final : public messaging_queue_t
{
    static constexpr auto capacity = 500 + 1;

  private:
    section cs{};
    condition_variable_any cv{};
    bounded_circular_queue_t<message_t> cq{};
  public:
    bool post(message_t msg) noexcept override;
    bool peek(message_t& msg) noexcept override;
    bool wait(message_t& msg, duration timeout) noexcept override;
};

// ...
struct suspend_queue_impl final
{
    // ...
    std::unique_ptr<messaging_queue_t> mq{};
};
```

`push`는 Coroutine Handle의 전달을 시도한다.
무한루프의 발생을 막기 위해, 재시도 횟수를 초과한 경우는 `std::runtime_error` 예외를 던진다.

```c++

void suspend_queue::push(coroutine_task_t coro) noexcept(false)
{
    size_t retry_count = 5000;
    message_t m{};

    m.ptr = coro.address();
    while (get_impl(this)->mq->post(m) == false)
        if (--retry_count)
            continue;
        else
            throw std::runtime_error{"can't push to suspend queue"};
}
```

비록 범용성을 위해 `messaging_queue_t`에서는 `wait`을 지원하지만, `try_pop`는 이를 사용하지 않는다.
이는 사용자가 하나의 Thread에서 다수의 `suspend_queue`를 사용하는 시나리오를 지원하기 위함이다.

```c++
bool suspend_queue::try_pop(coroutine_task_t& coro) noexcept
{
    message_t m{};
    if (get_impl(this)->mq->peek(m))
    {
        coro = coroutine_task_t::from_address(m.ptr);
        return true;
    }
    return false;
}
```
