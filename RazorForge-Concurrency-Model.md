# RazorForge Concurrency Model - Index

> **Note:** This document has been split into multiple files for better organization and navigation.

---

## Quick Navigation

This concurrency documentation is organized into four main sections:

### 1. [Overview & Core Principles](RazorForge-Concurrency-Overview.md)

**Topics covered:**

- Core concurrency principles
- Data race prevention strategies (4 complementary approaches)
- Quick reference guide
- Choosing the right primitive
- Understanding `Seized` vs `Inspected`

**Start here if you're new to RazorForge concurrency.**

---

### 2. [Shared Types & Locking](RazorForge-Concurrency-Shared.md)

**Topics covered:**

- `Shared<T, Policy>` - Thread-safe reference counting
- Lock syntax: `seizing`, `inspecting`, `viewing`
- Locking policies: `Mutex`, `MultiReadLock`, `RejectEdit`
- Advanced lock acquisition (timeouts, fallible locks)
- Weak references with `Tracked<T>`
- Downgrading `Seized` to `Inspected`
- Multi-threaded iteration and permissions

**Read this for deep understanding of `Shared<T, Policy>` and locking.**

---

### 3. [Atomic & Channels](RazorForge-Concurrency-Primitives.md)

**Topics covered:**

- `Atomic<T>` - Lock-free atomic operations
- `Channel<T>` - Message passing between threads
- `SignalCaster` - Condition variables for thread synchronization

**Read this for lock-free operations and message passing patterns.**

---

### 4. [Patterns & Best Practices](RazorForge-Concurrency-Patterns.md)

**Topics covered:**

- Spawning threads
- Common patterns (worker pools, caches, services)
- Best practices for concurrent programming
- Performance considerations and optimization tips
- Error handling (poison recovery)
- Comparison with Suflae's actor model
- Complete summary

**Read this for practical patterns and best practices.**

---

## Quick Reference

```razorforge
# Multi-threaded with Mutex (default)
let ts = data.share()                  # Shared<T, Mutex>
seizing ts as s { s.value = 100 }       # Seized<T> - exclusive

# Multi-threaded with MultiReadLock (RwLock)
let tsr = data.share(policy: MultiReadLock)
seizing tsr as s { s.value = 100 }      # Seized<T> - exclusive write
inspecting tsr as w { show(w.value) }   # Inspected<T> - shared read

# Multi-threaded immutable (RejectEdit)
let immut = config.share(policy: RejectEdit)
show(immut.value)                       # Direct access, no locks!

# Weak references
let tw = ts.track()                     # Tracked<Shared<T, Mutex>>

# Lock-free
let counter = Atomic(0)                 # Atomic<T>
counter.fetch_add(1)

# Message passing
let (tx, rx) = Channel<Message>()
tx.send(msg)
rx.receive()
```

---

## Related Documentation

- [RazorForge Advanced Locking](RazorForge-Advanced-Locking) - Fallible lock acquisition, timeouts, poison recovery
- [RazorForge Design Philosophy](RazorForge-Design-Philosophy#concurrency-razorforge-vs-suflae) - RazorForge vs Suflae
  concurrency
- [RazorForge Memory Model](RazorForge-Memory-Model) - Single-threaded memory management
- [RazorForge Compiler Analysis](RazorForge-Compiler-Analysis) - Migratable modification inference

---

## Document Organization

The original large concurrency document has been reorganized as follows:

| File                                                                         | Lines (approx) | Content                                                |
|------------------------------------------------------------------------------|----------------|--------------------------------------------------------|
| [RazorForge-Concurrency-Overview.md](RazorForge-Concurrency-Overview.md)     | 1-456          | Core principles, data race prevention, quick reference |
| [RazorForge-Concurrency-Shared.md](RazorForge-Concurrency-Shared.md)         | 457-959        | `Shared<T, Policy>`, locking, iteration                |
| [RazorForge-Concurrency-Primitives.md](RazorForge-Concurrency-Primitives.md) | 960-1187       | `Atomic<T>`, `Channel<T>`, `SignalCaster`              |
| [RazorForge-Concurrency-Patterns.md](RazorForge-Concurrency-Patterns.md)     | 1045-1417      | Patterns, best practices, performance                  |

Each document includes:

- Navigation header with links to all 4 sections
- Complete code examples
- Cross-references to related sections
- "See Also" section at the end

---

**For single-threaded programming**, see [RazorForge Memory Model](RazorForge-Memory-Model).
