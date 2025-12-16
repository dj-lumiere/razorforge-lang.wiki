# Suflae Concurrency Model

## Overview

Suflae uses the **actor model** for concurrency—a proven approach from languages like Erlang, Elixir, and Swift. Each
`shared` entity runs in its own thread, processing messages one at a time. This eliminates race conditions while keeping
the syntax simple.

## Core Principles

- **Actors, not locks**: Each `shared` entity is an independent actor
- **Message passing**: Method calls become messages sent to actors
- **Serial processing**: Each actor processes one message at a time (no races!)
- **True parallelism**: Multiple actors run in parallel
- **Simple syntax**: No explicit locking ceremony

## The Actor Model

### What is an Actor?

An **actor** is an isolated unit of computation with:

- **Private state**: No shared memory with other actors
- **Mailbox**: Receives messages from other actors
- **Serial processing**: Handles one message at a time
- **Message-based communication**: Sends messages to other actors

### Creating an Actor

Use the `.share()` method to create an actor:

```suflae
entity Counter:
    var value: s32

routine Counter.increment():
    me.value += 1

routine Counter.get() -> s32:
    return me.value

# Create an actor (spawns a thread)
let counter = Counter(value: 0).share()  # Type: Shared<Counter>
```

**What happens under the hood:**

1. A new thread is spawned for the actor
2. The `Counter` entity runs in this thread
3. A message channel is created for communication
4. Method calls become messages sent to the actor's mailbox
5. The type changes from `Counter` to `Shared<Counter>`

### Sending Messages (Method Calls)

```suflae
let counter = Counter(value: 0).share()  # Type: Shared<Counter>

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
    var value: s32

routine Counter.increment():
    me.value += 1

routine Counter.decrement():
    me.value -= 1

routine Counter.get() -> s32:
    return me.value

let counter = Counter(value: 0).share()  # Type: Shared<Counter>

# Spawn 10 tasks that all increment
for i in 0 to 10:
    spawn_task:
        for j in 0 to 100:
            counter.increment()

# Wait for all tasks to finish
# counter.get() will return 1000 (always correct, no races!)
show(counter.get())  # Output: 1000
```

**Why this works:**

- Each `increment()` is a message sent to the actor
- The actor processes messages one at a time
- No two threads access `value` simultaneously
- Result is always correct, no locks needed!

## Regular Entities vs Shared Actors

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

### Shared Actor (Multi-threaded)

```suflae
let doc = Document(title: "Report", pages: []).share()  # Type: Shared<Document>

# Method calls only (field access forbidden)
doc.set_title("Updated")  # Sends message to actor
let title = doc.get_title()  # Sends message, waits for response
```

**Characteristics:**

- ✅ Thread-safe by design
- ✅ Can be accessed from multiple tasks
- ✅ No race conditions
- ✅ Type is `Shared<T>`, not `T`
- ❌ Message passing overhead
- ❌ Cannot access fields directly (must use methods)

## Field Access Rules

**Regular entities:** Direct field access allowed

```suflae
let doc = Document(title: "Report", pages: [])
doc.title = "Updated"  # OK
let t = doc.title  # OK
```

**Shared actors:** Field access forbidden

```suflae
let doc = Document(title: "Report", pages: []).share()  # Type: Shared<Document>
# doc.title = "Updated"  # ERROR: Cannot access fields on Shared<T>
# let t = doc.title  # ERROR: Cannot access fields on Shared<T>

# Must use methods:
doc.store_title("Updated")  # OK
let t = doc.load_title()  # OK
```

**Why?** Field access would require implicit locking with race conditions between operations. Methods make the
message-passing explicit and atomic.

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
    var balance: s32

routine BankAccount.withdraw_if_available(amount: s32) -> bool:
    # This entire method runs atomically in the actor
    if me.balance >= amount:
        me.balance -= amount
        return true
    return false

let account = BankAccount(balance: 1000).share()  # Type: Shared<BankAccount>

# One message, atomic operation
if account.withdraw_if_available(100):
    show("Withdrawal successful")
```

**Design guideline:** For multi-step operations, create a method that encapsulates the entire operation.

## Spawning Tasks

Use `spawn_task` to run code concurrently:

```suflae
suspended routine worker(name: Text):
    show("Worker {name} started")
    # Do work...

# Spawn tasks
spawn_task(worker, "Alice")
spawn_task(worker, "Bob")
```

### Sharing Actors Across Tasks

Actors can be safely shared across tasks:

```suflae
let counter = Counter(value: 0).share()  # Type: Shared<Counter>

# Multiple tasks can access the same actor
for i in 0 to 10:
    let worker_id = i
    spawn_task:
        for j in 0 to 100:
            counter.increment()
        show("Worker {worker_id} done")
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
    me.messages.push(msg)

routine MessageHandler.get_all() -> List<Message>:
    return me.messages

let handler = MessageHandler(messages: []).share()  # Type: Shared<MessageHandler>
handler.handle(Message("Hello"))
```

## Performance Characteristics

| Operation            | Regular Entity | Shared Actor    |
|----------------------|----------------|-----------------|
| Method call          | Direct (fast)  | Message passing |
| Field access         | O(1)           | Not allowed     |
| Memory overhead      | RC only        | Arc + Channel   |
| Concurrency overhead | None           | Thread + Queue  |

**Rule of thumb**: Use regular entities for single-task code. Use `shared` only when you need to access data from
multiple tasks.

## Common Patterns

### Worker Pool

```suflae
record Task:
    id: s32
    data: Text

# Use an actor as the task queue
entity TaskQueue:
    var tasks: List<Task>

routine TaskQueue.push(task: Task):
    me.tasks.push(task)

routine TaskQueue.pop() -> Task?:
    if me.tasks.is_empty():
        absent
    return me.tasks.pop()

let queue = TaskQueue(tasks: []).share()  # Type: Shared<TaskQueue>

# Spawn worker pool
for i in 0 to 4:
    suspended routine worker(id: s32):
        loop:
            when queue.pop():
                is None => {}  # Queue empty, try again
                else task =>
                    show("Worker {id} processing task {task.id}")
                    process(task)

    spawn_task(worker, i)

# Send work
for task in tasks:
    queue.push(task)
```

### Shared Cache Actor

```suflae
entity Cache:
    var data: Dict<Text, Text>

routine Cache.get(key: Text) -> Text?:
    return me.data.get(key)

routine Cache.set(key: Text, value: Text):
    me.data[key] = value

let cache = Cache(data: {}).share()  # Type: Shared<Cache>

suspended routine fetch_with_cache(key: Text) -> Text:
    # Check cache
    when cache.get(key):
        is None => {}
        else value => return value

    # Fetch from network
    let data = waitfor fetch_from_network(key)
    cache.set(key, data)
    return data
```

### Counter Service

```suflae
entity Counter:
    var counts: Dict<Text, s32>

routine Counter.increment(name: Text) -> s32:
    let current = me.counts.get(name).unwrap_or(0)
    let new_value = current + 1
    me.counts[name] = new_value
    return new_value

routine Counter.get(name: Text) -> s32:
    return me.counts.get(name).unwrap_or(0)

let counter = Counter(counts: {}).share()  # Type: Shared<Counter>

# Multiple tasks can safely update different counters
for i in 0 to 100:
    spawn_task:
        counter.increment("requests")
        counter.increment("user_{i}")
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
let counter = Counter(value: 0).share(policy: Mutex)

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
let counter = Counter(value: 0).share()  # Type: Shared<Counter>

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
let counter = Counter(value: 0).share()  # Type: Shared<Counter>
counter.value = 100
```

```
Error: Cannot access field 'value' on Shared<Counter>
  --> main.sf:15:9
   |
15 |     counter.value = 100
   |     ^^^^^^^^^^^^^ Shared<T> types must use methods, not field access
   |
Help: Define a method in the Counter entity:
   routine Counter.set_value(new_value: s32):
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

**Use `.share()` to create actors when:**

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
    var state: s32

routine MyService.do_thing():
    me.state += 1

# Make it an actor
let service = MyService(state: 0).share()  # Type: Shared<MyService>

# Send messages (method calls)
service.do_thing()  # Safe, no locks needed!
```

**What you write:** Simple method calls
**What happens:** Messages sent to actor, processed serially
**What you get:** Thread-safety without thinking about it

**No channels, no locks, no atomics—just actors.**

For complex concurrency needs, use RazorForge's low-level primitives. For application development, Suflae's actors are
all
you need.
