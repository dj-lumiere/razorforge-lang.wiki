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
# Create a channel
let (tx, rx) = Channel<Message>()

# Spawn thread with receiver
spawn({
    loop {
        when rx.try_receive() {
            is None => break,  # Channel closed
            else msg => process(msg)
        }
    }
})

# Send messages
tx.send(Message("Hello"))
tx.send(Message("World"))
```

**Channel types:**

- `Sender<T>` - Send end (can be cloned)
- `Receiver<T>` - Receive end (unique)

**Operations:**

- `send(value)` - Send a message (blocks if channel full)
- `receive()` - Receive a message (returns `Maybe<T>`)

---

# SignalCaster - Condition Variables

This section covers `SignalCaster`, RazorForge's condition variable primitive for thread synchronization.

---

## Additional Standard Library Primitives

Beyond the core primitives, the standard library also includes:

### SignalCaster (Condition Variables)

For producer-consumer patterns with efficient waiting:

```razorforge
# Stdlib usage
import concurrency/thread_signal_caster

let caster = SignalCaster()
let queue = Queue().share()  # Default Mutex policy

# Consumer waits efficiently for signal
seizing queue as q {
    while q.is_empty() {
        caster.wait(q)  # Release lock, sleep, re-acquire when signaled
    }
    let item = q.pop()
}

# Producer casts signal to waiting threads
seizing queue as q {
    q.push(item)
    caster.notify_one()  # Wake one waiting thread
}
```

**Implementation:** CondVar (condition variable primitive)

**When to use:**

- Producer-consumer patterns with blocking
- Waiting for state changes (e.g., "wait until count >= 10")
- Event notification between threads

**Why in stdlib:** Channel solves most message-passing needs more safely. SignalCaster is for performance-critical
scenarios where you need fine-grained control over waiting and signaling.

---

## See Also

- [Overview](RazorForge-Concurrency-Overview.md) - Core principles and data race prevention
- [Shared Types & Locking](RazorForge-Concurrency-Shared.md) - `Shared<T, Policy>` locking and iteration
- [Patterns & Best Practices](RazorForge-Concurrency-Patterns.md) - Common patterns, performance, error handling
- [RazorForge Advanced Locking](RazorForge-Advanced-Locking) - Fallible lock acquisition and timeouts
- [RazorForge Memory Model](RazorForge-Memory-Model) - Single-threaded memory management
