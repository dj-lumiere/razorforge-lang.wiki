# Suflae Memory Model

## Automatic Memory Management

Suflae uses automatic reference counting with incremental garbage collection for cycle detection, compiled with AOT (
Ahead-of-Time) compilation and supporting live compilation for REPL.

## Concurrency Model

See [Suflae Concurrency Model](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Concurrency-Model) for detailed
information about thread-safety and async programming.

Key points:

- Entities are single-threaded (RC) by default
- Use `.share()` method to create thread-safe actors (Arc + mailbox)
- Message passing via actor model is used for concurrency

## How It Works

### Automatic Sharing

```suflae
let list1 = List<Integer>()
let list2 = list1  # Automatically creates RC reference
list2.add_last(42)     # Both list1 and list2 see the change
```

### Value Types Copy Automatically

```suflae
record Point:
    x: Integer
    y: Integer

let p1 = Point(1, 2)
let p2 = p1  # Automatic copy - independent
p2.x = 3     # p1.x is still 1
```

### Reference Types Share Automatically

```suflae
entity Document:
    var title: Text
    
    public routine __create__(title: Text):
        me.title = title

let doc1 = Document("Title")
let doc2 = doc1  # Shared reference
doc2.title = "New"  # doc1.title is also "New"
```

## Cycle Detection

### Automatic Cycle Handling

```suflae
entity Node:
    var next: Node?
    var prev: Node?

let node1 = Node()
let node2 = Node()
node1.next = node2
node2.prev = node1  # Cycle created

# When both go out of scope, cycle is detected and collected
```

### How Cycles Are Detected

1. Reference counting tracks strong references
2. When RC drops to zero externally, incremental GC runs
3. GC works in small increments, no long pauses
4. Cycles are found and broken during these increments

## Compilation Model

### AOT Compilation

Suflae compiles to native code for production:

```bash
$ suflae compile app.sf -o app
$ ./app  # Native speed!
```

### Live Compilation (REPL)

Interactive development with JIT-like experience:

```bash
$ suflae repl
>>> let x = 42
>>> show(x * 2)
84
>>> # Instant feedback
```

## Memory Guarantees

### No Manual Management

- No `free` or `delete`
- No memory operations from RazorForge
- No memory leaks from cycles
- No use-after-free

### Performance Characteristics

- RC updates: O(1) constant time
- Incremental GC: Small time slices, no long pauses
- AOT compiled: Native performance
- Allocation: Similar to malloc
- Deallocation: When RC reaches zero or GC collects cycles
