
> Usecase and pattern for the `suspend_queue` 

## Feature Note

### User Code's Pattern

```c++
class suspend_queue_test : public TestClass<suspend_queue_test>
{
    // ...

    TEST_METHOD(suspend_queue_one_worker_thread)
    {
        suspend_queue sq{};

        // do work with 1 thread
        thread worker{[&sq]() {
            coroutine_task_t coro{};

            while (sq.try_pop(coro) == false)
                this_thread::sleep_for(1s);

            coro.resume();
        }};

        using thread_id_t = std::thread::id;

        auto routine = [&sq](thread_id_t& invoke_id,
                             thread_id_t& resume_id) -> return_ignore {
            invoke_id = this_thread::get_id();
            co_await sq.wait();
            resume_id = this_thread::get_id();
        };

        thread_id_t id1{}, id2{};
        routine(id1, id2);

        auto worker_id = worker.get_id();
        worker.join();
        Assert::IsTrue(id1 != id2);
        Assert::IsTrue(id1
                       == this_thread::get_id()); // invoke id == this thread
        Assert::IsTrue(id2 == worker_id);         // resume id == worker thread
    }
    // ...
};
```

### Applying `co_await`

```c++
// - Note
//      Interface to suspend coroutines and fetch them *manually*.
class suspend_queue final
{
    // ...

    // - Note
    //      Return an awaitable that enqueue the coroutine
    //      Relay code will be generated with this header to minimize dllexport
    //      functions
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

## Lock-based Queue

> TBA
