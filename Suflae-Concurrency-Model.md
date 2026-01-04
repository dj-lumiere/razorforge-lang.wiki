# Suflae Concurrency Model

## Overview

Suflae uses the **actor model** for concurrency—a proven approach from languages like Erlang, Elixir, and Swift. Each
actor runs in its own green thread, processing messages one at a time. This eliminates race conditions while keeping
the syntax simple.

**The actor model applies only to entities.** Records, variants, and choices are value types—they're copied when passed
between tasks and don't need synchronization.

## Core Principles

- **Actors, not locks**: Each actor is an independent unit of computation
- **Message passing**: Method calls become messages sent to actors
- **Serial processing**: Each actor processes one message at a time (no races!)
- **True parallelism**: Multiple actors run in parallel
- **Simple syntax**: No explicit locking ceremony
- **Lightweight**: Green threads, not OS threads (thousands of actors = fine)

## The Actor Model

### What is an Actor?

An **actor** is an isolated unit of computation with:

- **Private state**: No shared memory with other actors
- **Mailbox**: Receives messages from other actors
- **Serial processing**: Handles one message at a time
- **Message-based communication**: Sends messages to other actors

### Creating an Actor

Use the `.act()` method to create an actor:

```suflae
entity Counter:
    public var value: S32

routine Counter.increment():
    me.value += 1

routine Counter.get() -> S32:
    return me.value

# Create an actor (spawns a thread)
let counter = Counter(value: 0).act()  # Type: Actor<Counter>
```

**What happens under the hood:**

1. A lightweight **green thread** is spawned for the actor (not an OS thread)
2. The `Counter` entity runs in this green thread
3. A bounded message channel is created for communication
4. Method calls become messages sent to the actor's mailbox
5. The type changes from `Counter` to `Actor<Counter>`

### Green Threads vs OS Threads

Suflae uses **green threads** (also called fibers or coroutines) managed by the runtime, not operating system threads:

| Aspect          | OS Thread           | Green Thread    |
|-----------------|---------------------|-----------------|
| Memory overhead | ~1MB stack          | ~2-4KB          |
| Creation cost   | Expensive (syscall) | Cheap (runtime) |
| Context switch  | Kernel-managed      | User-space      |
| Practical limit | Hundreds            | Millions        |

This means you can create thousands of actors without worry:

```suflae
# This is fine - green threads are cheap
for i in 0 to 10000:
    let worker = Worker(id: i).act()  # 10,000 actors (0 to 9999, excluding 10000), no problem
```

The Suflae runtime includes a **work-stealing scheduler** that multiplexes green threads across available CPU cores.

### Bounded Mailboxes

Each actor has a **bounded mailbox** with backpressure:

```suflae
# If mailbox is full, sender blocks until space available
for i in 0 to 1_000_000:
    slow_actor.process(data[i])  # Automatically throttled (0..999,999)
```

This prevents unbounded memory growth when producers are faster than consumers.

### Sending Messages (Method Calls)

```suflae
let counter = Counter(value: 0).act()  # Type: Actor<Counter>

# These method calls become messages
counter.increment()  # Sends "increment" message
counter.increment()  # Sends another message
let value = counter.get()  # Sends "get" message, waits for response
```

**Message processing:**

- Each message is processed serially (one at a time)
- No race conditions—the actor's state is never accessed concurrently
- Void methods return immediately (fire-and-forget)
- Methods with return values block until the actor responds

### Example: Safe Counter

```suflae
entity Counter:
    var value: S32

routine Counter.increment():
    me.value += 1

routine Counter.decrement():
    me.value -= 1

routine Counter.get() -> S32:
    return me.value

let counter = Counter(value: 0).act()  # Type: Actor<Counter>

suspended routine increment_worker():
    for j in 0 to 100:
        counter.increment()

suspended routine start():
    # Start 10 workers (fire-and-forget)
    for i in 0 to 10:
        increment_worker()  # Returns Blank, auto fire-and-forget

    # Wait a bit, then check result
    # counter.get() will return 1000 (always correct, no races!)
    show(counter.get())  # Output: 1000
```

**Why this works:**

- Each `increment()` is a message sent to the actor
- The actor processes messages one at a time
- No two threads access `value` simultaneously
- Result is always correct, no locks needed!

## Regular Entities vs Actors

### Regular Entity (Single-threaded)

```suflae
entity Document:
    var title: Text
    var pages: List<Page>

let doc = Document(title: "Report", pages: [])
doc.title = "Updated"  # Direct field access, fast
```

**Characteristics:**

- ✅ Fast (no message passing overhead)
- ✅ Direct access to fields and methods
- ❌ Cannot be sent to other tasks
- ❌ Single-threaded only

### Actor (Multi-threaded)

```suflae
let doc = Document(title: "Report", pages: []).act()  # Type: Actor<Document>

# Method calls only (field access forbidden)
doc.set_title("Updated")  # Sends message to actor
let title = doc.get_title()  # Sends message, waits for response
```

**Characteristics:**

- ✅ Thread-safe by design
- ✅ Can be accessed from multiple tasks
- ✅ No race conditions
- ✅ Type is `Actor<T>`, not `T`
- ❌ Message passing overhead
- ❌ Cannot access fields directly (must use methods)

## Field Access Rules

**Regular entities:** Direct field access allowed

```suflae
let doc = Document(title: "Report", pages: [])
doc.title = "Updated"  # OK
let t = doc.title  # OK
```

**Actors:** No field access — use methods only

```suflae
let doc = Document(title: "Report", pages: []).act()  # Type: Actor<Document>

# All field access forbidden on Actor<T>
# doc.title            # CE: Cannot access fields on Actor<T>
# doc.title = "New"    # CE: Cannot access fields on Actor<T>

# Must use methods:
doc.set_title("Updated")  # OK - sends message
let t = doc.get_title()   # OK - sends message, waits for response
```

**Why no field access?**

- Actor model = message passing. Field access violates this abstraction.
- Simpler rule: "Actors use methods, not fields"
- No confusion about copying semantics
- Forces good API design with explicit operations

## Atomic Operations

**The problem with field access:**

```suflae
# This would be broken with field access:
if shared_account.balance >= 100:  # Read message 1
    shared_account.balance -= 100  # Write message 2
    # Another task could have modified balance between messages!
```

**The solution: Atomic methods**

```suflae
entity BankAccount:
    var balance: S32

routine BankAccount.withdraw_if_available(amount: S32) -> Bool:
    # This entire method runs atomically in the actor
    if me.balance >= amount:
        me.balance -= amount
        return true
    return false

let account = BankAccount(balance: 1000).act()  # Type: Actor<BankAccount>

# One message, atomic operation
if account.withdraw_if_available(100):
    show("Withdrawal successful")
```

**Design guideline:** For multi-step operations, create a method that encapsulates the entire operation.

## Async Routines

Suflae uses `suspended` and `waitfor` for async operations outside the actor model.

### The `suspended` Keyword

Marks a routine that can suspend (pause and resume):

```suflae
suspended routine fetch(url: Text) -> Text:
    return waitfor http.get(url)  # Suspends until response arrives

suspended routine send_email(to: Text):  # Returns Blank
    waitfor smtp.send(to, body)
```

### The `waitfor` Keyword

Waits for an async operation to complete:

```suflae
suspended routine start():
    let data = waitfor fetch("https://api.example.com")
    show(data)
```

### Calling Suspended Routines

| Call Pattern             | Returns                 | Thread | Behavior          |
|--------------------------|-------------------------|--------|-------------------|
| `waitfor fetch(url)`     | `Text`                  | Same   | Blocks until done |
| `fetch(url)`             | `Task<Text>`            | New    | Runs in parallel  |
| `send_email(to)` (Blank) | `Task<Blank>` discarded | New    | Fire-and-forget   |

**Sequential execution:**

```suflae
suspended routine start():
    let a = waitfor fetch("url1")  # Wait for first
    let b = waitfor fetch("url2")  # Then wait for second
```

**Parallel execution:**

```suflae
suspended routine start():
    let t1 = fetch("url1")  # Start first (returns Task<Text>)
    let t2 = fetch("url2")  # Start second (returns Task<Text>)
    let (a, b) = waitfor (t1, t2)  # Wait for both
```

**Fire-and-forget:**

```suflae
suspended routine start():
    send_email("user@example.com")  # Blank return - auto fire-and-forget
    # Continues immediately, email sends in background
```

### Task<T> Type

When calling a suspended routine without `waitfor`, you get a `Task<T>` handle:

```suflae
record Task<T>:
    routine is_done() -> Bool
    routine is_cancelled() -> Bool
    routine is_running() -> Bool
    routine cancel()
    routine try_progress() -> F64?  # 0.0 to 1.0, none if not reported
```

**Cancellation:**

```suflae
let task = long_fetch(url)
task.cancel()  # Request cooperative cancellation

let result = waitfor try_long_fetch(url)  # Returns Text? - none if cancelled
```

**Timeout with `until`:**

```suflae
let result = waitfor fetch(url) until 5s  # Crashes if timeout
let result = waitfor try_fetch(url) until 5s  # Returns Text? - none if timeout
```

Timeout automatically calls `task.cancel()` when time expires.

**Progress tracking:**

```suflae
suspended routine download!(url: Text) -> Bytes:
    # Inside routine - report progress
    for chunk in stream:
        if is_cancelled():
            absent
        report_progress(F64(downloaded) / F64(total))
        buffer.append(chunk)
    return buffer

# Outside - check progress
let task = download(url)
while task.is_running():
    let p = task.try_progress() ?? 0.0
    update_progress_bar(p)
    sleep(100ms)
let data = waitfor task
```

**Error handling:**

Error handling is chosen at spawn time using `try_`/`check_`/`lookup_` variants:

```suflae
let t1 = fetch!(url)        # Task<Text> - crashes on error
let t2 = try_fetch(url)     # Task<Text?> - none on error/cancel
let t3 = check_fetch(url)   # Task<Result<Text>> - error info preserved
```

**Default behavior:**

- Unhandled task errors are automatically logged
- Errors don't crash the program (isolated)
- Use `waitfor` to propagate errors to caller

### Function Coloring

The `suspended` keyword creates an async/sync divide:

```suflae
routine sync_routine():
    # waitfor fetch(url)  # CE: Can't use waitfor in non-suspended routine

suspended routine async_routine():
    let data = waitfor fetch(url)  # OK
```

This is a tradeoff for explicitness — you always know which routines can suspend.

### Sharing Actors Across Tasks

Actors can be safely shared across tasks:

```suflae
let counter = Counter(value: 0).act()  # Type: Actor<Counter>

suspended routine worker(id: S32):
    for j in 0 to 100:
        counter.increment()
    show("Worker {id} done")

suspended routine start():
    # Start 10 workers in parallel
    for i in 0 to 10:
        worker(i)  # Fire-and-forget (returns Blank)

    # All workers send messages to the same actor
```

All tasks send messages to the same actor, which processes them serially.

## No Exposed Channels

**Channels are NOT exposed in Suflae.** They're used internally to implement the actor model, but you don't use them
directly.

**Why:**

- Actors cover all use cases for application development
- Simpler mental model (everything is an actor)
- No choice paralysis (one way to do concurrency)

**If you need channels, use RazorForge:**

```razorforge
# RazorForge has channels
let (tx, rx) = Channel<Message>()
tx.send(msg)
rx.receive()
```

**In Suflae, just use actors:**

```suflae
# Want to send messages? Use an actor
entity MessageHandler:
    var messages: List<Message>

routine MessageHandler.handle(msg: Message):
    me.messages.add_last(msg)

routine MessageHandler.get_all() -> List<Message>:
    return me.messages

let handler = MessageHandler(messages: []).act()  # Type: Actor<MessageHandler>
handler.handle(Message("Hello"))
```

## Performance Characteristics

| Operation            | Regular Entity | Actor                   |
|----------------------|----------------|-------------------------|
| Method call          | Direct (fast)  | Message passing         |
| Field access         | O(1)           | Forbidden (use methods) |
| Memory overhead      | RC only        | Green thread + Channel  |
| Concurrency overhead | None           | Lightweight (~2-4KB)    |
| Creation cost        | Allocation     | Cheap (green thread)    |
| Scalability          | Single-task    | Thousands of actors     |

**Rule of thumb**: Use regular entities for single-task code. Use `.act()` only when you need to access data from
multiple tasks.

## Common Patterns

### Worker Pool

```suflae
entity Job:
    id: S32
    data: Text

# Use an actor as the job queue
entity JobQueue:
    var jobs: List<Job>

routine JobQueue.add_last(job: Job):
    me.jobs.add_last(job)

routine JobQueue.remove_last!() -> Job?:
    if me.jobs.is_empty():
        absent
    return me.jobs.remove_last!()

let queue = JobQueue(jobs: []).act()  # Type: Actor<JobQueue>

suspended routine worker(id: S32):
    loop:
        when queue.remove_last!():
            is none => {}  # Queue empty, try again
            else job =>
                show("Worker {id} processing job {job.id}")
                process(job)

suspended routine start():
    # Spawn worker pool (fire-and-forget)
    for i in 0 to 4:
        worker(i)  # Returns Blank, auto fire-and-forget

    # Send work
    for job in jobs:
        queue.add_last(job)
```

### Cache Actor

```suflae
entity Cache:
    var data: Dict<Text, Text>

routine Cache.get(key: Text) -> Text?:
    return me.data.get(key)

routine Cache.set(key: Text, value: Text):
    me.data[key] = value

let cache = Cache(data: {}).act()  # Type: Actor<Cache>

suspended routine fetch_with_cache(key: Text) -> Text:
    # Check cache
    when cache.get(key):
        is none => {}
        else value => return value

    # Fetch from network
    let data = waitfor fetch_from_network(key)
    cache.set(key, data)
    return data
```

### Counter Service

```suflae
entity Counter:
    var counts: Dict<Text, S32>

routine Counter.increment(name: Text) -> S32:
    let current = me.counts.get(name).unwrap_or(0)
    let new_value = current + 1
    me.counts[name] = new_value
    return new_value

routine Counter.get(name: Text) -> S32:
    return me.counts.get(name).unwrap_or(0)

let counter = Counter(counts: {}).act()  # Type: Actor<Counter>

suspended routine update_counters(user_id: S32):
    counter.increment("requests")
    counter.increment(f"user_{user_id}")

suspended routine start():
    # Multiple tasks can safely update different counters
    for i in 0 to 100:
        update_counters(i)  # Fire-and-forget
```

## Comparison with RazorForge

| Aspect           | Suflae (Actor Model)   | RazorForge (Primitives)                  |
|------------------|------------------------|------------------------------------------|
| **Philosophy**   | "Just use actors"      | "Choose your primitive"                  |
| **Primitives**   | Actors only            | Atomics, Mutex, Channels, Weak refs      |
| **Syntax**       | `counter.increment()`  | `locking counter as c { c.increment() }` |
| **Field Access** | Forbidden on actors    | Allowed in lock scope                    |
| **Channels**     | Not exposed (internal) | Exposed for direct use                   |
| **Atomics**      | Not exposed            | Exposed for lock-free ops                |
| **Control**      | Automatic/implicit     | Explicit/manual                          |
| **Overhead**     | Message passing always | Only when you choose mutex               |
| **Use Case**     | Applications, scripts  | Systems programming                      |

### RazorForge: Explicit Primitives

```razorforge
let counter = Counter(value: 0).share<Mutex>()

# Explicit locking required
seizing counter as c {
    c.value += 1
}

# Or use atomics
let atomic_counter = atomic(0)
atomic_counter.fetch_add(1)

# Or use channels
let (tx, rx) = channel<Message>()
tx.send(msg)
```

**Characteristics:**

- 4 primitives to choose from
- Explicit control over lock scope
- Can batch operations, use atomics, or message pass
- More verbose but more control
- For systems programming

### Suflae: Actor Model Only

```suflae
let counter = Counter(value: 0).act()  # Type: Actor<Counter>

# Method calls are messages (no explicit locking)
counter.increment()
counter.increment()
```

**Characteristics:**

- One way to do concurrency (actors)
- Simple, no locking ceremony
- Safe by default
- Message passing overhead
- For application development

## Best Practices

1. **Design actor interfaces carefully**
    - Create methods for atomic operations
    - Avoid exposing internal state
    - Think in terms of messages/requests

2. **Keep actors focused**
    - One responsibility per actor
    - Avoid "god objects"
    - Easy to reason about message flow

3. **Minimize message passing**
    - Batch operations when possible
    - Don't create actors for simple data
    - Regular entities are faster for single-task code

4. **Prefer immutable messages**
    - Pass records (value types) in messages
    - Reduces coupling between actors
    - Easier to reason about

5. **Avoid blocking operations in actors**
    - Don't call `waitfor` inside entity methods
    - Actors should process messages quickly
    - Use separate actors for I/O

## Error Messages

The compiler enforces actor rules:

```suflae
let counter = Counter(value: 0).act()  # Type: Actor<Counter>
counter.value = 100
```

```
Error: Cannot access field 'value' on Actor<Counter>
  --> main.sf:15:9
   |
15 |     counter.value = 100
   |     ^^^^^^^^^^^^^ Actor<T> types must use methods, not field access
   |
Help: Define a method in the Counter entity:
   routine Counter.set_value(new_value: S32):
       me.value = new_value
Then call:
   counter.set_value(100)
```

## Actor Model Benefits

✅ **No race conditions** - Serial message processing guarantees safety
✅ **Simple syntax** - No explicit locking ceremony
✅ **True parallelism** - Multiple actors run simultaneously
✅ **Fault isolation** - Actors are independent (future: supervision trees)
✅ **Scales well** - Proven model (Erlang systems run millions of actors)

## When to Use Actors

**Use `.act()` to create actors when:**

- Multiple tasks need access to the same stateful resource
- You need thread-safe counters, caches, or registries
- You want simple concurrency without locks

**Use regular entities when:**

- Single-task code (even with `waitfor`)
- Performance-critical paths
- Simple data structures passed between tasks

**Need channels?**

- Channels are not exposed in Suflae
- Use RazorForge if you need low-level channel primitives

## Summary

Suflae provides **one concurrency model: actors.**

```suflae
# Define an entity
entity MyService:
    var state: S32

routine MyService.do_thing():
    me.state += 1

# Make it an actor
let service = MyService(state: 0).act()  # Type: Actor<MyService>

# Send messages (method calls)
service.do_thing()  # Safe, no locks needed!
```

**What you write:** Simple method calls
**What happens:** Messages sent to actor, processed serially
**What you get:** Thread-safety without thinking about it

**No channels, no locks, no atomics—just actors.**

For complex concurrency needs, use RazorForge's low-level primitives. For application development, Suflae's actors are
all you need.

## Runtime Requirements

The actor model requires runtime support from the standard library:

### stdlib/Runtime/GreenThread

| Component      | Description                                |
|----------------|--------------------------------------------|
| `GreenThread`  | Lightweight coroutine/fiber implementation |
| `Scheduler`    | Work-stealing scheduler across CPU cores   |
| `Channel<T>`   | Bounded MPSC channel for actor mailboxes   |
| `ActorRuntime` | Actor lifecycle management                 |

### Implementation Notes

```
.act() compiles to:
1. Allocate bounded Channel<Message>
2. Spawn GreenThread running actor loop
3. Return Actor<T> handle with channel reference

Method call compiles to:
1. Serialize arguments into Message
2. Send to actor's channel (blocks if full - backpressure)
3. For void methods: return immediately (fire-and-forget)
4. For returning methods: wait on reply channel

Actor loop (runs in green thread):
loop:
    let msg = channel.receive()  # Blocks until message
    let result = dispatch(msg)   # Call actual method
    if msg.has_reply_channel:
        msg.reply_channel.send(result)
```

### Future: Supervision Trees

Planned feature for fault tolerance (like Erlang/Elixir):

```suflae
# Future syntax (not yet implemented)
let supervisor = Supervisor(
    strategy: ONE_FOR_ONE,  # Restart only crashed actor
    children: [
        worker1.act(),
        worker2.act()
    ]
)
```

When an actor crashes, the supervisor automatically restarts it.
