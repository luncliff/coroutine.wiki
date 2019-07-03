
# Function that selects its thread using the coroutine

* [WandBox + Clang 6.0.1](https://wandbox.org/permlink/6FGKZjuzjNYoSmI1)

### Main
```c++
//
// Author: luncliff@gmail.com
//
#include "return.h"
#include "coro_queue.h"
#include <future>
#include <thread>

using namespace std::experimental;
using namespace std::experimental::coroutines_v1;
using namespace std::chrono;
using namespace std::chrono_literals;

void coro_worker(coro_queue* q);
auto program(coro_queue& fq, coro_queue& bq) -> return_ignore;
void print_thread_id(const char* label);

auto fg = make_queue(); // queue for foreground
auto bg = make_queue(); // queue for background

int main(int, char*[])
{
    // launch background worker
    auto fb = std::async(std::launch::async, // immediately
                         coro_worker, bg.get());
    {
        program(*fg, *bg);  // start the program
    }
    coro_worker(fg.get());  // run foreground worker
    fb.get();               // clean-up or join thread
}

// the program switches over threads using queue.
// see the program output !!
auto program(coro_queue& foreground, //
             coro_queue& background) -> return_ignore
{
    using namespace std;
    print_thread_id("invoke");

    auto repeat = 3;
    while (repeat--)
    {
        co_await foreground;
        print_thread_id("front");

        co_await background;
        print_thread_id("back");
    }

    print_thread_id("return");
    co_return;
}

void coro_worker(coro_queue* q)
{
    auto coro = coroutine_handle<void>{};
    
    // repeat count to prevent infinite loop
    auto repeat = 10; 
    while(repeat--) 
    // resume incoming coroutines
    if (q->try_pop(coro) == false)
        // if queue is empty, wait.
        std::this_thread::sleep_for(10ms);
    else
    {
        if (coro.done())
            coro.destroy();
        else
            coro.resume();
    }
}
```

### Coro Queue
#### Header
```c++
#ifndef EXAMPLE_CORO_QUEUE_H
#define EXAMPLE_CORO_QUEUE_H

#include <experimental/coroutine>
#include <memory>

using namespace std::experimental;
using namespace std::experimental::coroutines_v1;

struct coro_queue
{
    virtual ~coro_queue() noexcept = default;
    virtual void push(coroutine_handle<void> rh) = 0;
    virtual bool try_pop(coroutine_handle<void>& rh) = 0;
};

extern auto make_queue() -> std::unique_ptr<coro_queue>;

inline auto operator co_await(coro_queue& q) noexcept
{
    class awaiter : public suspend_always
    {
        coro_queue* queue;

      public:
        awaiter(coro_queue& ref) noexcept //
            : queue{std::addressof(ref)}
        {
        }
        ~awaiter() noexcept = default;

        void await_suspend(coroutine_handle<void> rh) noexcept(false)
        {
            queue->push(rh);
        }
    };
    return awaiter{q};
}
#endif // EXAMPLE_CORO_QUEUE_H
```
#### Implementation
```c++
#include "coro_queue.h"

#include <mutex>
#include <queue>

using namespace std;

struct queue_v2 : coro_queue
{
    using coro_task_t = coroutine_handle<void>;
    mutex mtx{};
    queue<coro_task_t> que{};

  public:
    void push(coroutine_handle<void> rh) override;
    bool try_pop(coroutine_handle<void>& rh) override;
};

void queue_v2::push(coroutine_handle<void> rh)
{
    lock_guard lck{mtx};
    que.push(rh);
}
bool queue_v2::try_pop(coroutine_handle<void>& rh)
{
    lock_guard lck{mtx};
    if (que.empty())
    {
        rh = nullptr;
        return false;
    }
    else
    {
        rh = que.front();
        que.pop();
        return true;
    }
}

auto make_queue() -> std::unique_ptr<coro_queue>
{
    return std::make_unique<queue_v2>();
}
```
### Return Type for Coroutine

```c++
//
// Author: luncliff@gmail.com
//
// The code is from the repository
//  - github.com/luncliff/coroutine
//
#ifndef COROUTINE_RETURN_TYPES_H
#define COROUTINE_RETURN_TYPES_H

#include <experimental/coroutine>

using namespace std::experimental;
using namespace std::experimental::coroutines_v1;

class return_ignore final
{
  public:
    class promise_type final
    {
      public:
        auto initial_suspend() noexcept
        {
            return suspend_never{};
        }
        auto final_suspend() noexcept
        {
            return suspend_never{};
        }
        void return_void() noexcept
        {
        }
        void unhandled_exception() noexcept(false)
        {
            std::terminate();
        }
        promise_type* get_return_object() noexcept
        {
            return this;
        }
    };

  public:
    return_ignore(const promise_type*) noexcept
    {
    }
};
#endif // COROUTINE_RETURN_TYPES_H
```
### Print Thread ID

```c++
//
// Author: luncliff@gmail.com
//
#include <thread>
#include <iostream>

void print_thread_id(const char* label)
{
    using namespace std;
    cout << label << "\t" << this_thread::get_id() << endl;
}
```