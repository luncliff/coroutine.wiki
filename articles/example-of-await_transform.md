# Example: `await_transform` function of the `promise_type`

Example code for `await_transform`.

The code can be compiled with MSVC (v141) and Clang (6.0 or later).  
Compile the code with the Compiler Explorer!

* Clang: https://godbolt.org/z/EnNBrL
* MSVC: https://godbolt.org/z/eCVc6I

### Example

```c++
//
//  Author  : github.com/luncliff (luncliff@gmail.com)
//
//  You can compile this code with MSVC (v19.14) and Clang (6.0 or later)
//  Be aware of the options:
//      clang: -fcoroutines-ts -stdlib=libc++ -std=c++2a
//      msvc : /await
//
#include <experimental/coroutine>

using namespace std::experimental;
#ifdef __clang__
using namespace std::experimental::coroutines_v1;

// The definition is from
//      <experimental/resumable> in VC++
class suspend_if
{
    bool cond;
  public:
    suspend_if(bool c) : cond{c}{};
    bool await_ready() const noexcept{
        return cond;
    }
    void await_suspend(coroutine_handle<void>) noexcept{}
    void await_resume() noexcept{}
};
#endif // end: clang compiler

struct return_transform
{
    struct promise_type
    {
        auto initial_suspend(){ return suspend_never{}; }
        auto final_suspend(){ return suspend_never{}; }
        auto get_return_object() -> promise_type* {
            return this;
        }
        // Since `bool` is primitive type, it can't support operations
        //  like `await_ready`, `await_suspend`, `await_resume`
        // However, we can provide `await_transform` for
        //  `co_await` operator to receive well-formed awaitable type
        auto await_transform(bool cond) noexcept
        {
            return suspend_if{cond};
        }
        // for `co_return`
        void return_void() noexcept{}
        // exception handling is important !
        void unhandled_exception(){}
    };
    return_transform(promise_type*) noexcept{}
    ~return_transform() noexcept = default;
};

auto example() -> return_transform
{
    co_await true;  // co_await p.await_transform(true);
    co_await false; // co_await p.await_transform(false);
    co_return;      // p.return_void(); 
                    // goto __final_suspend_point;
}
```
