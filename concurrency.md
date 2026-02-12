# Concurrency

Lightweight task-based concurrency with explicit data capture.

## Overview

Whist uses a **Go-style M:N scheduling** model: lightweight tasks (like goroutines) are multiplexed across a small number of OS threads. All concurrent code looks synchronous — there is no async/await, no callbacks, no function coloring.

## Design Decisions

### Why not async/await?

Async/await (as in Rust, C#, JavaScript) requires the compiler to transform async functions into state machines. Every `await` point becomes a state boundary, and variables that live across await points must be captured into generated structs. This is one of the more complex compiler passes to implement correctly, especially with loops, nested control flow, and error handling.

The Go-style model keeps the **compiler simple** — every function call is just a normal function call. The complexity lives in the **runtime scheduler** instead, which is a separate C component.

This also avoids the "function coloring" problem where async is viral — once one function is async, its callers must be async too. In Whist, all code is the same color.

### Why not OS threads directly?

OS threads have ~1-8MB stacks and expensive context switches through the kernel. Lightweight tasks have small growable stacks and context switches happen in userspace (~tens of nanoseconds vs microseconds). This means programs can spawn hundreds of thousands of concurrent tasks cheaply.

### Runtime architecture (M:N scheduling)

The runtime has three components:

- **Task (T)**: A lightweight unit of work with its own small stack (~2-8KB, grows as needed)
- **Machine (M)**: An actual OS thread
- **Processor (P)**: A scheduling context, typically one per CPU core

So 100k tasks might run on just 8 OS threads across 8 cores. When a task blocks on I/O, the scheduler parks it and runs another task on the same thread — no OS context switch.

The runtime includes a built-in network poller (epoll/kqueue/IOCP) integrated into the scheduler. Blocking I/O calls like `http_get()` internally register with the poller, park the task, and resume it when data arrives. The programmer sees synchronous code; the runtime makes it concurrent.

### Why explicit capture?

Implicit closure capture in concurrent code is a major source of bugs. Go's most common concurrency mistake is:

```go
// Go — bug: captures i by reference
for i := range items {
    go func() { process(items[i]) }()
}
```

Whist requires **explicit capture** at the spawn site. Captured values are **copied**, not shared, which eliminates data races by construction. The compiler can enforce that only copyable/sendable types cross the task boundary.

This also integrates naturally with Whist's RC system — each captured RC value gets `__rc_inc` at spawn time and is cleaned up when the task completes.

## Syntax

### Spawning a task

Use `spawn` with explicit captures and the `=>` arrow to visually indicate parallel execution:

```whist
var url = "http://example.com"
var retries = 3

spawn(url, retries) => {
    var data = http_get(url)
    process(data, retries)
}

// Execution continues here immediately — spawn runs in parallel
print("Request dispatched\n")
```

The `=>` arrow serves as a visual indicator that the block runs concurrently with the next statement. The parenthesized values `(url, retries)` are copied into the spawned task.

### Getting results back with Task\<T\>

When you need the result of a concurrent operation, `spawn` returns a `Task<T>`:

```whist
var t: Task<string> = spawn(url) => {
    var data = http_get(url)
    return data
}

// Do other work while task runs...
var other = compute_something()

// Block until task completes and get the result
var data = t.wait()
print("Got: {data}\n")
```

### Fire and forget

If you don't need the result, just spawn without capturing the task:

```whist
spawn(message) => {
    send_analytics(message)
}
```

### Multiple concurrent tasks

```whist
var t1 = spawn(url1) => { return http_get(url1) }
var t2 = spawn(url2) => { return http_get(url2) }
var t3 = spawn(url3) => { return http_get(url3) }

var r1 = t1.wait()
var r2 = t2.wait()
var r3 = t3.wait()
```

## Capture Rules

1. All values used inside a `spawn` block must be listed in the capture list
2. Captured values are **copied** — mutations inside the spawn do not affect the outer scope
3. RC types (`new` allocated) get their reference count incremented at capture time
4. The compiler rejects captures of non-copyable types (if/when move semantics are added)

```whist
var count = 0

spawn(count) => {
    count += 1  // Modifies the local copy, not the outer `count`
    print("inner: {count}\n")  // prints "inner: 1"
}

print("outer: {count}\n")  // prints "outer: 0"
```

## Task\<T\> API

```whist
struct Task<T> { ... }

impl<T> Task<T> {
    // Block until the task completes and return its result
    func (Task<T>) wait(): T;

    // Check if the task has completed without blocking
    func (Task<T>) is_done(): bool;
}
```

## Implementation Strategy

The concurrency runtime can be built incrementally:

### Phase 1: OS threads
`spawn` creates a real OS thread. Simple, correct, not optimized. This gets the language semantics working without building a scheduler.

### Phase 2: Thread pool
`spawn` submits work to a fixed-size thread pool. Reduces thread creation overhead. Tasks still use full OS thread stacks.

### Phase 3: M:N scheduler
Full lightweight task scheduler with small growable stacks, work stealing, and integrated I/O polling. This is the target architecture but doesn't need to exist on day one.

The language surface (`spawn(captures) => { ... }`) stays identical across all three phases — only the runtime changes.

## Runtime Implementation

The runtime scheduler will be implemented in C as part of `whist_runtime.c` (estimated 5-15k LOC at maturity). Key components:

| Component | Purpose | Approx LOC |
|-----------|---------|------------|
| Scheduler | Task queues, work stealing, M:N mapping | 2-5k |
| I/O poller | epoll/kqueue/IOCP integration | ~1k |
| Stack management | Growable stacks or stackless coroutines | 1-2k |
| Synchronization | Channels, mutexes, task handles | ~1k |

## Open Questions

1. **Channels?** — Should Whist also have Go-style channels for task-to-task communication, or is `Task<T>.wait()` sufficient?
2. **Structured concurrency?** — Should spawned tasks be scoped to their parent (like Swift's task groups), or free-running (like goroutines)?
3. **Cancellation** — Should `Task<T>` support cancellation? What happens to in-flight I/O?
4. **Error propagation** — What happens if a spawned task panics? Should `Task<T>.wait()` return `Result<T, Error>`?
5. **Select/multiplex** — Waiting on the first of several tasks to complete (like Go's `select`)

## Related Features

- [[Closures|closures]] — `|x| {}` syntax for closures (separate from spawn captures)
- [[Stdlib: Networking|stdlib-networking]] — Network I/O that benefits from concurrent tasks
- [[Stdlib: IO|stdlib-io]] — File I/O integration with the runtime poller
- [[Memory Management|memory-management]] — RC interaction with task capture
