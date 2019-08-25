
```c++
#include <coroutine/concrt.h>
using namespace concrt;
```

## References

* [C++ Reference: Extensions for concurrency](https://en.cppreference.com/w/cpp/experimental/concurrency)

## Background

When I requested for the explanation about the coroutine concept, 
I mostly start with notifing that [the coroutine is **irrelevent** with the thread (see page 6)](https://onedrive.live.com/view.aspx?resid=94CF05740BEDC7FC!139364&ithint=file%2cpptx&authkey=!AJ3XJWccgpIPZWY).

What I explain is, in short:

* The coroutine is about **the routine's design**
* The thread is about **the processor abstraction**(CPU in general)

Therefore, all program with the coroutine **must** be able to run on (only) 1 thread.
Just notice that using a thread is an issue of the implementation, and using a C++ 20 coroutine is an issue of the design. 

Indeed you can use both together and they can work in harmony.
What I want you to know here is that they have a different domain.

## Contents

```c++
#include <coroutine/concrt.h>
using namespace concrt;
```

There are 2 family. For Windows and for non-Windows.

### Shared

* [`section`](./concrt-section.md)
* [`latch`](./concrt-latch.md)

### Windows

* [`ptp_work`](./concrt-ptp_work.md)
* [`ptp_event`](./concrt-ptp_event.md)

### Linux + Darwin (POSIX + System API)

* [`event` and `signaled_event_tasks`](./articles/awaitable-event.md)

> TBA: implementation note for the Darwin
