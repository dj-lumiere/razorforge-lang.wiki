# RazorForge Concurrency Model - Atomic & Channels

## Navigation

- [Overview](RazorForge-Concurrency-Overview.md)
- [Shared Types & Locking](RazorForge-Concurrency-Shared.md)
- **[Atomic & Channels](RazorForge-Concurrency-Primitives.md)** (You are here)
- [Patterns & Best Practices](RazorForge-Concurrency-Patterns.md)

---

# Atomic<T> - Lock-Free Operations

This section covers `Atomic<T>`, RazorForge's lock-free atomic primitive for simple types.

---

## Atomic Operations

For simple counters and flags, use lock-free atomics:

```razorforge
entity AtomicCounter {
    var count: Atomic<S32>
}

routine AtomicCounter.increment() {
    me.count.fetch_add(1)  # Lock-free!
}
routine AtomicCounter.get() -> S32 {
    return me.count.load()
}

let counter = AtomicCounter(count: Atomic(0))

# Multiple threads can increment without locks
counter.increment()
counter.increment()
let value = counter.get()
```

**Atomic operations:**

- `load()`: Read current value
- `store(value)`: Write new value
- `fetch_add(n)`: Add and return old value
- `fetch_sub(n)`: Subtract and return old value
- `compare_exchange(expected, new)`: CAS operation

**When to use:**

- Simple counters and flags
- Lock-free algorithms
- High-contention scenarios
- Reference counting (Arc uses atomics internally)

**Performance:** ~5–10 cycles (vs ~15–30 ns for uncontended mutex)

---

# Channels - Message Passing

This section covers `Channel<T>`, RazorForge's message-passing primitive for thread communication.

---

## Channels (Message Passing)

For communication between threads, use channels:

```razorforge
# Create a channel (unbuffered by default)
let (tx, rx) = Channel<Message>()

# Create a buffered channel
let (tx, rx) = Channel<Message>(capacity: 100)

# Consumer thread
threaded routine consumer(rx: ChannelReceiver<Message>) {
    loop {
        when rx.try_receive() {
            is none => break   # Channel closed
            else msg => process(msg)
        }
    }
}

# Spawn consumer
let task = consumer(rx)

# Send messages
tx.send!(Message("Hello"))   # Blocks if full, crashes if closed
tx.send!(Message("World"))

# Close and wait
tx.close()
waitfor task
```

**Channel types:**

- `ChannelSender<T>` - Send end (can be cloned for multiple producers)
- `ChannelReceiver<T>` - Receive end (can be cloned for multiple consumers)

### Send Operations

| Method                       | Behavior                                   | Return Type     |
|------------------------------|--------------------------------------------|-----------------|
| `send!(value)`               | Blocks until sent, crashes if closed       | `Blank`         |
| `try_send(value)`            | Non-blocking, returns success/failure      | `Bool`          |
| `check_send(value)`          | Blocks until sent, returns error if closed | `Result<Blank>` |
| `check_send(value) until 5s` | With timeout                               | `Result<Blank>` |

### Receive Operations

| Method                     | Behavior                                 | Return Type |
|----------------------------|------------------------------------------|-------------|
| `receive!()`               | Blocks until received, crashes if closed | `T`         |
| `try_receive()`            | Non-blocking                             | `T?`        |
| `check_receive()`          | Blocks, returns error if closed          | `Result<T>` |
| `check_receive() until 5s` | With timeout                             | `Result<T>` |

### Channel Lifecycle

```razorforge
let (tx, rx) = Channel<S32>(capacity: 10)

# Check state
tx.is_closed() -> Bool
tx.is_full() -> Bool
rx.is_empty() -> Bool
rx.count() -> UAddr       # Items currently in buffer

# Close channel (no more sends, existing items can still be received)
tx.close()
```

### Multiple Producers / Multiple Consumers

```razorforge
let (tx, rx) = Channel<WorkItem>(capacity: 100)

# Clone for multiple producers
let tx2 = tx  # Sender can be cloned

# Clone for multiple consumers
let rx2 = rx  # Receiver can be cloned

# Spawn multiple workers
for i in 0 to 4 {
    let receiver = rx
    workers.add_last(worker_routine(receiver))
}
```

**When to use channels:**

- Thread-to-thread communication
- Work distribution (fan-out)
- Result collection (fan-in)
- Decoupling producers from consumers

---

# SignalCaster - Condition Variables

This section covers `SignalCaster`, RazorForge's condition variable primitive for thread synchronization.

---

## SignalCaster (Condition Variables)

For broadcast notification and efficient thread waiting:

```razorforge
import Concurrency/SignalCaster

let signal = SignalCaster()
let queue = Deque<WorkItem>().share<Mutex>()

# Consumer waits efficiently for signal
threaded routine consumer(signal: SignalCaster, queue: Shared<Deque<WorkItem>, Mutex>) {
    loop {
        seizing queue as q {
            while q.is_empty() {
                signal.wait(q)  # Release lock, sleep, re-acquire when signaled
            }
            let item = q.remove_first!()  # FIFO: add_last, remove_first
            process(item)
        }
    }
}

# Producer signals waiting threads
seizing queue as q {
    q.add_last(item)
}
signal.cast_one()  # Wake one waiting thread
```

### SignalCaster API

| Method                         | Behavior                                      | Return Type               |
|--------------------------------|-----------------------------------------------|---------------------------|
| `wait(guard)`                  | Release lock, sleep, re-acquire when signaled | `Blank`                   |
| `wait(guard) until 5s`         | With timeout                                  | `Bool` (true if signaled) |
| `wait_while(guard, predicate)` | Wait while predicate is true                  | `Blank`                   |
| `cast_one()`                   | Wake one waiting thread                       | `Blank`                   |
| `cast_all()`                   | Wake ALL waiting threads (broadcast)          | `Blank`                   |

### Wait with Predicate

```razorforge
seizing queue as q {
    # Wait while queue is empty (handles spurious wakeups)
    signal.wait_while(q, (queue) => queue.is_empty())

    # Now guaranteed: queue is not empty
    let item = q.remove_first!()
}
```

### Broadcast Pattern

`cast_all()` is the key differentiator from channels — it wakes ALL waiting threads:

```razorforge
let shutdown = Atomic<Bool>(false)
let signal = SignalCaster()

# Multiple worker threads
threaded routine worker(id: S32, signal: SignalCaster, shutdown: Atomic<Bool>) {
    loop {
        # Do work...

        # Check for shutdown signal
        if shutdown.load() {
            show(f"Worker {id} shutting down")
            break
        }

        # Wait for more work or shutdown
        signal.wait_while(dummy_lock, () => not shutdown.load())
    }
}

# Graceful shutdown - wake ALL workers at once
shutdown.store(true)
signal.cast_all()  # All workers wake up and see shutdown flag
```

### Producer-Consumer with Multiple Consumers

```razorforge
let signal = SignalCaster()
let queue = Deque<Task>().share()

# Multiple consumers
for i in 0 to 4 {
    let s = signal
    let q = queue
    workers.add_last(consumer(s, q))
}

# Producer adds work and signals
seizing queue as q {
    q.add_last(task)
}
signal.cast_one()  # Wake one consumer (load balancing)

# Or cast to all for priority changes
signal.cast_all()  # All consumers re-evaluate
```

**Implementation:** CondVar (condition variable primitive)

**When to use:**

- **Broadcast notification** — wake all threads at once (shutdown, config reload)
- **Producer-consumer** with blocking wait
- **State change notification** — "wait until count >= 10"
- **Fine-grained control** — when channels are too coarse

**When to use Channels instead:**

- Simple message passing
- Work distribution where order matters
- When you don't need broadcast capability

**Why SignalCaster exists:** It's the only primitive that can notify ALL waiting threads simultaneously.
Channels are point-to-point; SignalCaster is broadcast.

---

## See Also

- [Overview](RazorForge-Concurrency-Overview.md) - Core principles and data race prevention
- [Shared Types & Locking](RazorForge-Concurrency-Shared.md) - `Shared<T, Policy>` locking and iteration
- [Patterns & Best Practices](RazorForge-Concurrency-Patterns.md) - Common patterns, performance, error handling
- [RazorForge Advanced Locking](RazorForge-Advanced-Locking) - Fallible lock acquisition and timeouts
- [RazorForge Memory Model](RazorForge-Memory-Model) - Single-threaded memory management
