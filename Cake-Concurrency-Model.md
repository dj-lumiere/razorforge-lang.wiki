# Cake Concurrency Model

## Overview

Cake is an application language designed for developer happiness and ergonomics. Its concurrency model prioritizes
safety and clarity while handling complexity automatically.

## Core Principles

- **Message passing by default**: Communicate by sending messages, not sharing memory
- **Explicit sharing when needed**: Thread-safe sharing requires one keyword
- **Automatic lock management**: No manual mutex operations
- **Compiler guidance**: Clear errors with helpful suggestions

## Thread Safety in Cake

### Default: Not Thread-Safe

Entities in Cake are **not thread-safe by default**. They use reference counting (RC) for memory management in
single-threaded contexts.

```cake
entity Document:
    title: Text
    pages: List<Page>

let doc = Document("Report", [])
doc.title = "Updated"  # Fast: just RC, no locks
```

### Making Entities Thread-Safe

Use the `shared` keyword to make an entity thread-safe (Arc + Mutex):

```cake
# Option 1: Modifier on let
shared let doc = Document("Report", [])

# Option 2: Method call
let doc = Document("Report", []).shared()
```

Once marked as `shared`, the entity:

- Uses Arc (atomic reference counting) instead of RC
- Automatically locks/unlocks on every field access
- Can be safely sent to other tasks

```cake
shared let doc = Document("Report", [])
doc.title = "Updated"  # Acquires lock, updates, releases lock
```

## Concurrent Programming

### Spawning Tasks

Use `spawn_task` to run code concurrently:

```cake
suspended recipe worker(msg: Text):
    display("Worker: {msg}")

# Spawn a task
spawn_task(worker, "Hello")
```

### Sharing Data Across Tasks

The compiler enforces thread-safety at `spawn_task`:

```cake
let doc = Document("Report", [])
spawn_task(process, doc)
# Error: Cannot send Document to another task
# Help: Make it thread-safe with:
#   shared let doc = Document("Report", [])
```

Correct version:

```cake
shared let doc = Document("Report", [])
spawn_task(worker1, doc)  # OK
spawn_task(worker2, doc)  # OK - both can access safely
```

### Message Passing (Recommended)

For most concurrent programming, use channels instead of shared state:

```cake
# Create a channel
let (sender, receiver) = channel<Message>()

# Spawn worker that receives messages
suspended recipe worker(rx: Receiver<Message>):
    for msg in rx:
        process(msg)

spawn_task(worker, receiver)

# Send messages from main task
sender.send(Message("Hello"))
sender.send(Message("World"))
```

Message passing advantages:

- No locks needed
- Clear data flow
- Easier to reason about
- Prevents data races by design

## Async/Await

Cake uses stackless async (like Rust, JavaScript, Python):

```cake
suspended recipe fetch_user(id: Integer) -> Result<User>:
    let response = waitfor http_client.get(f"/users/{id}")
    unless response:
        return Error("Network error")
    
    return parse_user(response)
```

### Locks and Await

**Important**: Locks are automatically released at `waitfor` points to prevent deadlocks:

```cake
shared let doc = Document("Report", [])

suspended recipe update():
    doc.title = "Starting"     # Acquires + releases lock
    waitfor network_call()     # Lock MUST be released here
    doc.title = "Done"         # Acquires + releases lock again
```

You cannot hold a lock across `waitfor`. This is enforced to prevent deadlocks.

### Multi-Step Atomic Updates

If you need multiple field updates to be atomic:

```cake
suspended recipe atomic_update(doc: Document):
    # Option 1: Do all updates between await points
    doc.title = "New Title"
    doc.updated_at = DateTime.now()
    doc.version += 1
    # All three happen atomically (one lock acquisition)
    
    waitfor save_to_disk(doc)
    
    # Option 2: Use a transaction entity
    let changes = Changes(...)
    waitfor doc.apply_transaction(changes)
```

## Performance Characteristics

| Operation       | Single-threaded | Shared (thread-safe) |
|-----------------|-----------------|----------------------|
| Field read      | O(1)            | O(1) + mutex lock    |
| Field write     | O(1)            | O(1) + mutex lock    |
| Method call     | O(1)            | O(1) + mutex lock    |
| Memory overhead | RC only         | Arc + Mutex          |

**Rule of thumb**: Use `shared` only when you actually need to access data from multiple tasks. For single-task async
code, regular entities are sufficient.

## Common Patterns

### Worker Pool

```cake
record Task:
    id: Integer
    data: Text

let (tx, rx) = channel<Task>()

# Spawn worker pool
for i in 0 to 4:
    suspended recipe worker(id: Integer, receiver: Receiver<Task>):
        for task in receiver:
            display("Worker {id} processing task {task.id}")
            process(task)
    
    spawn_task(worker, i, rx)

# Send work
for task in tasks:
    tx.send(task)
```

### Shared Cache

```cake
shared let cache = Dict<Text, Data>()

suspended recipe fetch_with_cache(key: Text) -> Data:
    # Check cache
    unless cache.contains(key):
        let data = waitfor fetch_from_network(key)
        cache[key] = data
        return data
    
    return cache[key]
```

### Fan-out/Fan-in

```cake
suspended recipe parallel_process(items: List<Item>) -> List<Result>:
    let (tx, rx) = channel<Result>()
    
    # Fan-out: spawn task for each item
    for item in items:
        suspended recipe process_one(item: Item, sender: Sender<Result>):
            let result = waitfor expensive_operation(item)
            sender.send(result)
        
        spawn_task(process_one, item, tx)
    
    # Fan-in: collect results
    var results = List<Result>()
    for i in 0 to items.length:
        results.push(waitfor rx.receive())
    
    return results
```

## Comparison with RazorForge

In RazorForge, memory tokens are explicit and manual:

```razorforge
// RazorForge: Explicit everything
let doc = Document(...)
let shared = doc.share!()           // Single-threaded RC
let thread = doc.thread_share!()    // Multi-threaded Arc + Mutex

let guard = thread.lock!()          // Manual lock
guard.title = "New"
drop(guard)                         // Manual unlock
```

Cake handles this automatically:

```cake
# Cake: Automatic management
shared let doc = Document(...)
doc.title = "New"  # Locks automatically
```

## Best Practices

1. **Prefer message passing over shared state**
    - Use channels for communication
    - Share data only when necessary

2. **Mark shared entities explicitly**
    - Use `shared` keyword at creation
    - Makes thread-safety visible

3. **Keep critical sections small**
    - Minimize field accesses between `waitfor` points
    - Each `waitfor` releases all locks

4. **Use immutable data when possible**
    - Pass copies of data through channels
    - Reduces need for locking

5. **Avoid shared collections**
    - Shared Dict/List have high lock contention
    - Consider message-based alternatives

## Error Messages

The compiler provides helpful guidance:

```cake
let doc = Document(...)
spawn_task(worker, doc)
```

```
Error: Cannot send Document to another task
  --> main.cake:15:16
   |
15 |     spawn_task(worker, doc)
   |                        ^^^ Document is not thread-safe
   |
Help: Make the entity thread-safe:
   shared let doc = Document(...)
Or use:
   let doc = Document(...).shared()
```
