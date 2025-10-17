# RazorForge Resident Type and Fixed Collections

## Table of Contents

- [The Resident Type](#the-resident-type)
- [When to Use Resident](#when-to-use-resident)
- [Chunk: Fixed-Size Arrays](#chunk-fixed-size-arrays)
- [Fixed Collections Overview](#fixed-collections-overview)
- [FixedList: Fixed-Capacity Lists](#fixedlist-fixed-capacity-lists)
- [FixedBitList: Fixed-Size Bit Arrays](#fixedbitlist-fixed-size-bit-arrays)
- [FixedDict: Fixed-Capacity Hash Maps](#fixeddict-fixed-capacity-hash-maps)
- [FixedSet: Fixed-Capacity Hash Sets](#fixedset-fixed-capacity-hash-sets)
- [FixedDeque: Fixed-Capacity Double-Ended Queues](#fixeddeque-fixed-capacity-double-ended-queues)
- [Performance Characteristics](#performance-characteristics)
- [Memory Space Behavior](#memory-space-behavior)

---

## The Resident Type

**RazorForge Only** - The `resident` keyword is not available in Cake.

### What is Resident?

`resident` is a **hybrid data type** that combines characteristics of both `record` and `entity`:

| Property                | Inherited From      | Behavior                                                   |
|:------------------------|:--------------------|:-----------------------------------------------------------|
| **Fixed size**          | `record`            | Size must be known at compile time                         |
| **Reference semantics** | `entity`            | Assignment creates references, not copies                  |
| **Internal mutability** | `entity`            | Fields can be modified even with `let` binding             |
| **Memory location**     | *Context-dependent* | Prefers `persistent` space, but follows allocation context |

### The Persistent Space Requirement

The `resident` keyword is **only available when the persistent memory space is enabled** in your freestanding mode
configuration (`target/declare.toml`). If you're using OS-symbiotic mode, the persistent space is always available.

```toml
# target/declare.toml (freestanding mode)
[memory.spaces]
persistent = { region = "sram", size = "48kib", start = "0x20004000" }
```

Without a persistent space defined, attempting to use `resident` will result in a compile error.

### Resident vs Entity vs Record

```razorforge
# Record: Value semantics, fixed size
record Point { x: f32, y: f32 }
let p1 = Point(1.0, 2.0)
let p2 = p1  # Copies the entire value
p1.x = 5.0   # ERROR: p1 is immutable (let binding)

# Entity: Reference semantics, dynamic size, heap-allocated
entity Document { content: Text, tags: List<Text> }
let doc1 = Document("Hello", ["tag1"])
# let doc2 = doc1  # ERROR: Must be explicit (.share!(), .hijack!(), etc.)

# Resident: Reference semantics, fixed size, persistent space
resident SystemLogger {
    buffer: Chunk<u8, 4096>  # Fixed size buffer
    write_pos: usize
}
global var logger = SystemLogger(Chunk(), 0)
let ref1 = logger.refer!()  # Creates reference
let ref2 = ref1             # Both point to same logger
ref1.write_pos = 10         # Modifies the shared logger
```

---

## When to Use Resident

### Use Cases for Resident

1. **Global System Resources** - Hardware drivers, loggers, configuration stores
2. **Freestanding/Embedded Systems** - When you need reference types but can't use heap allocation
3. **Fixed-Size Shared State** - When multiple parts of code need to access the same fixed-size state
4. **Persistent Storage** - Data that must survive across program phases (with battery-backed RAM)

### Constraints

- Must have **fixed size** at compile time
- Can only contain `record`s, primitives, or other `resident`s (no `entity` fields)
- Requires the `persistent` memory space to be enabled
- Cannot be used in containers that expect dynamic types

### Memory Location Rules

`resident` types follow **context-dependent allocation**:

| Context                | Memory Space | Reason                                                               |
|:-----------------------|:-------------|:---------------------------------------------------------------------|
| Global `resident`      | `persistent` | Global variables always live in persistent space                     |
| Local `resident`       | `dynamic`    | Local allocations require heap (can't use stack for reference types) |
| `resident` in `entity` | `dynamic`    | Embedded in heap-allocated entity                                    |

**Note**: `record`s cannot contain `resident` fields since records have value semantics and must be copyable, while
residents have reference semantics.

```razorforge
# 1. Global resident → persistent space
global var config = SystemConfig()  # Lives in .bss or .data section

# 2. Local resident → dynamic space (requires heap)
routine create_local() {
    let local_resident = SomeResident()  # Heap allocated, cleaned up on scope exit
}

# 3. Resident in entity → dynamic space
entity Container {
    fixed_data: SomeResident  # Allocated inline with the entity
}
```

**Key Design Principle**: `resident` is designed for **global persistent state** in freestanding systems, but the type
system allows it to be embedded in other contexts where it follows the container's allocation strategy.

---

## Chunk: Fixed-Size Arrays

**RazorForge Only** - `Chunk<T, N>` is a `record` type.

### Overview

`Chunk<T, N>` is a **homogeneous, fixed-size array** optimized for stack allocation and cache efficiency. It's a
`record` type, meaning it has value semantics.

```razorforge
# Generic syntax: Chunk<ElementType, Size>
let buffer: Chunk<u8, 256> = Chunk()  # 256-byte buffer
let coords: Chunk<f64, 3> = Chunk(1.0, 2.0, 3.0)  # 3D vector
let matrix: Chunk<Chunk<f32, 4>, 4> = Chunk()  # 4x4 matrix
```

### Characteristics

| Property       | Value                                   |
|:---------------|:----------------------------------------|
| **Type**       | `record` (value semantics)              |
| **Size**       | Fixed at compile time                   |
| **Memory**     | Stack (temporary space) by default      |
| **Copying**    | Deep copy on assignment                 |
| **Capacity**   | Immutable after creation                |
| **Mutability** | Immutable - elements cannot be modified |

### Common Operations

```razorforge
# Creation
let buf: Chunk<s32, 10> = Chunk()  # Zero-initialized (all zeros)
let initialized = Chunk<s32, 3>(1, 2, 3)  # With explicit values

# Reading elements
let value = buf[0]
let last = buf[9]

# Iteration (read-only)
for elem in buf {
    write!(elem)
}

# Slicing (returns a read-only view)
let slice = buf.slice(2, 5)  # Elements at indices 2, 3, 4

# Length is always known at compile time
const len = Chunk<u8, 100>.len()  # Always 100

# Cannot modify elements after creation
# buf[0] = 42  # ERROR: Chunk is immutable
```

**Important**: `Chunk` is **immutable after creation**. All values must be provided at construction time. This ensures:

- **Thread-safe sharing**: Can be safely shared across threads without synchronization
- **Predictable behavior**: No hidden mutations
- **Optimization**: Compiler can assume values never change

### Use Cases

- **Network packets** with fixed maximum size
- **Fixed-size buffers** in embedded systems
- **SIMD operations** with known vector sizes
- **Small matrices** and mathematical vectors
- **Variant payloads** (must be fixed size)

### Example: Network Packet

```razorforge
record PacketHeader {
    version: u8
    type: u8
    length: u16
}

record NetworkPacket {
    header: PacketHeader
    payload: Chunk<u8, 1024>  # Max 1KB payload (immutable)
}

routine create_packet(data: List<u8>) -> NetworkPacket {
    # Must create Chunk with all data at construction time
    let mut chunk_data: [u8; 1024] = [0; 1024]
    # ... copy data into chunk_data array ...

    return NetworkPacket(
        PacketHeader(1, 0, data.len() as u16),
        Chunk(chunk_data)  # Immutable once created
    )
}

routine send_packet(packet: NetworkPacket) {
    # packet is copied (value semantics)
    # Fast because it's fixed size and stack-allocated
    # Safe because Chunk is immutable
}
```

---

## Fixed Collections Overview

**RazorForge Only** - All fixed collections are `resident` types (except `Chunk`, which is a `record`).

The fixed collections are cache-optimized, compile-time bounded data structures that live in the `persistent` space.
They offer the convenience of dynamic collections with the predictability of fixed allocation.

| Type                 | Base Type  | Description                       | Max Recommended Size     |
|:---------------------|:-----------|:----------------------------------|:-------------------------|
| `Chunk<T, N>`        | `record`   | Fixed-size array                  | Any (but consider cache) |
| `FixedList<T, N>`    | `resident` | Fixed-capacity list               | ≤64 elements             |
| `FixedBitList<N>`    | `resident` | Fixed-size bit array              | ≤512 bits (64 bytes)     |
| `FixedDict<K, V, N>` | `resident` | Fixed-capacity hash map           | ≤64 entries              |
| `FixedSet<T, N>`     | `resident` | Fixed-capacity hash set           | ≤64 elements             |
| `FixedDeque<T, N>`   | `resident` | Fixed-capacity double-ended queue | ≤64 elements             |

---

## FixedList: Fixed-Capacity Lists

### Overview

`FixedList<T, N>` is a **growable list with a fixed maximum capacity**. It's a `resident` type with reference semantics
but fixed size.

```razorforge
# Generic syntax: FixedList<ElementType, Capacity>
let coords: FixedList<f64, 3> = FixedList()  # Max 3 elements
coords.push(1.0)
coords.push(2.0)
coords.push(3.0)
# coords.push(4.0)  # Runtime panic: capacity exceeded!
```

### Characteristics

| Property     | Value                            |
|:-------------|:---------------------------------|
| **Type**     | `resident` (reference semantics) |
| **Capacity** | Fixed at compile time            |
| **Length**   | Dynamic (0 to N)                 |
| **Memory**   | Persistent space (for globals)   |
| **Copying**  | Reference copy on assignment     |

### Common Operations

```razorforge
let list: FixedList<s32, 10> = FixedList()

# Adding elements
list.push(42)       # O(1) - append to end
list.insert(0, 13)  # O(n) - insert at index

# Accessing elements
let first = list[0]
let last = list[list.len() - 1]

# Removing elements
let popped = list.pop()      # O(1) - remove from end
let removed = list.remove(2) # O(n) - remove at index

# Queries
if list.is_empty() { }
if list.is_full() { }
let count = list.len()      # Current length (not capacity)
let max = list.capacity()   # Always N

# Iteration
for elem in list {
    write!(elem)
}

# Clearing
list.clear()  # Sets length to 0
```

### Reference Semantics

```razorforge
let list1: FixedList<s32, 5> = FixedList()
list1.push(1)
list1.push(2)

let list2 = list1  # Both reference the same list!
list2.push(3)      # Modifies the shared list

write!(list1.len())  # Prints: 3
```

### Use Cases

- **Small bounded collections** in embedded systems
- **Cache-friendly data structures** (fits in cache lines)
- **Real-time systems** (no heap allocation, predictable performance)
- **Global state** in freestanding mode

### Example: Ring Buffer for Logging

```razorforge
resident Logger {
    messages: FixedList<Chunk<u8, 128>, 32>  # Max 32 messages
    oldest_index: usize
}

global var logger = Logger(FixedList(), 0)

routine log(message: Chunk<u8, 128>) {
    if logger.messages.is_full() {
        # Overwrite oldest message
        logger.messages[logger.oldest_index] = message
        logger.oldest_index = (logger.oldest_index + 1) % 32
    } else {
        logger.messages.push(message)
    }
}
```

---

## FixedBitList: Fixed-Size Bit Arrays

### Overview

`FixedBitList<N>` is a **fixed-size bit array** optimized for small sizes (≤512 bits). It's a `resident` type with
cache-line aware layout.

```razorforge
# Generic syntax: FixedBitList<NumBits>
let flags: FixedBitList<64> = FixedBitList()  # 64 bits (8 bytes)
flags[0] = true
flags[7] = false
```

### Characteristics

| Property            | Value                            |
|:--------------------|:---------------------------------|
| **Type**            | `resident` (reference semantics) |
| **Size**            | Fixed at compile time            |
| **Storage**         | Packed bits (N/8 bytes)          |
| **Memory**          | Persistent space                 |
| **Recommended Max** | 512 bits (64 bytes)              |

### Common Operations

```razorforge
let bits: FixedBitList<128> = FixedBitList()

# Setting bits
bits[10] = true
bits[20] = false
bits.set(30)    # Set to true
bits.clear(40)  # Set to false

# Getting bits
if bits[10] { }
let value = bits.get(20)

# Bulk operations
bits.set_all()    # Set all to true
bits.clear_all()  # Set all to false
bits.toggle(10)   # Flip bit 10

# Queries
let count = bits.count_ones()    # Number of true bits
let count = bits.count_zeros()   # Number of false bits
if bits.all() { }                # All bits true?
if bits.any() { }                # Any bit true?
if bits.none() { }               # No bits true?

# Bitwise operations
let and_result = bits1.and(bits2)
let or_result = bits1.or(bits2)
let xor_result = bits1.xor(bits2)
let not_result = bits.not()
```

### Reference Semantics

```razorforge
let bits1: FixedBitList<32> = FixedBitList()
bits1[5] = true

let bits2 = bits1  # Both reference the same bit array!
bits2[10] = true   # Modifies the shared array

write!(bits1[10])  # Prints: true
```

### Use Cases

- **Flag sets** with known maximum size
- **Bitmap indexes** for small data sets
- **Permission bits** in operating systems
- **State tracking** in embedded systems
- **Bloom filters** (small, fixed-size)

### Example: GPIO Pin Manager

```razorforge
resident GPIOManager {
    pin_states: FixedBitList<32>      # 32 GPIO pins
    pin_directions: FixedBitList<32>  # Input=0, Output=1
}

global var gpio = GPIOManager(FixedBitList(), FixedBitList())

routine set_pin_output(pin: u8) {
    danger! {
        gpio.pin_directions.set(pin as usize)
    }
}

routine write_pin(pin: u8, value: bool) {
    danger! {
        gpio.pin_states[pin as usize] = value
    }
}
```

---

## FixedDict: Fixed-Capacity Hash Maps

### Overview

`FixedDict<K, V, N>` is a **fixed-capacity hash map** with compile-time bounded memory. It's a `resident` type with
reference semantics.

```razorforge
# Generic syntax: FixedDict<KeyType, ValueType, Capacity>
let cache: FixedDict<s32, Text, 16> = FixedDict()  # Max 16 entries
cache.insert(1, "one")
cache.insert(2, "two")
```

### Characteristics

| Property               | Value                                       |
|:-----------------------|:--------------------------------------------|
| **Type**               | `resident` (reference semantics)            |
| **Capacity**           | Fixed at compile time                       |
| **Size**               | Dynamic (0 to N entries)                    |
| **Memory**             | Persistent space                            |
| **Collision Handling** | Open addressing (Robin Hood hashing)        |
| **Probing Strategy**   | Linear probing with distance-based stealing |
| **Load Factor**        | Max 85% (N/0.85 slots allocated internally) |

### Common Operations

```razorforge
let dict: FixedDict<Text, s32, 32> = FixedDict()

# Inserting
dict.insert("apple", 42)
dict["banana"] = 13  # Operator overload

# Accessing
if dict.contains_key("apple") { }
let value = dict.get("apple")      # Returns Option<s32>
let value = dict["apple"]          # Panics if not found
let value = dict.get_or("apple", 0)  # With default

# Removing
dict.remove("apple")
let removed = dict.take("apple")  # Returns Option<(Text, s32)>

# Queries
if dict.is_empty() { }
if dict.is_full() { }
let count = dict.len()
let max = dict.capacity()

# Iteration
for (key, value) in dict {
    write!("{key}: {value}")
}

# Clearing
dict.clear()
```

### Reference Semantics

```razorforge
let dict1: FixedDict<s32, Text, 8> = FixedDict()
dict1.insert(1, "one")

let dict2 = dict1  # Both reference the same dictionary!
dict2.insert(2, "two")

write!(dict1.len())  # Prints: 2
```

### Implementation Details

`FixedDict` uses **open addressing with Robin Hood hashing** for optimal performance in fixed-capacity scenarios:

**Why Open Addressing?**

- **Fixed size guarantee**: All data in one contiguous block (required for `resident` type)
- **Cache-friendly**: No pointer chasing, all slots in a single array
- **Predictable memory**: Exactly `ceil(N / 0.85)` slots allocated at compile time

**Why Robin Hood Hashing?**

- **Bounded worst-case**: Maximum probe distance typically 3-5 for 85% load
- **Fair distribution**: "Rich" entries (close to ideal slot) give way to "poor" entries (far from ideal)
- **Real-time friendly**: Predictable latency, no long probe sequences

**Internal Structure** (conceptual):

```razorforge
resident FixedDict<K, V, N> {
    entries: Chunk<Entry<K, V>, ceil(N/0.85)>  # Actual slots (more than N)
    count: usize                                # Current number of entries
    max_probe: u8                               # Longest probe distance seen
}

record Entry<K, V> {
    key: K?                # None = empty slot
    value: V               # Only valid when key is Some
    probe_dist: u8         # Distance from ideal slot (for Robin Hood)
}
```

### Use Cases

- **Configuration maps** with known max entries
- **Small caches** in embedded systems
- **Fixed-size lookup tables**
- **Real-time systems** (no dynamic allocation, bounded probe times)

### Example: Command Registry

```razorforge
record Command {
    name: Chunk<u8, 32>
    handler: fn() -> None
}

resident CommandRegistry {
    commands: FixedDict<Chunk<u8, 32>, fn() -> None, 16>
}

global var registry = CommandRegistry(FixedDict())

routine register_command(name: Chunk<u8, 32>, handler: fn() -> None) {
    if !registry.commands.is_full() {
        registry.commands.insert(name, handler)
    }
}

routine execute_command(name: Chunk<u8, 32>) {
    if registry.commands.contains_key(name) {
        let handler = registry.commands[name]
        handler()
    }
}
```

---

## FixedSet: Fixed-Capacity Hash Sets

### Overview

`FixedSet<T, N>` is a **fixed-capacity hash set** for unique values. It's a `resident` type with reference semantics.

```razorforge
# Generic syntax: FixedSet<ElementType, Capacity>
let unique: FixedSet<s32, 16> = FixedSet()  # Max 16 unique elements
unique.insert(42)
unique.insert(13)
unique.insert(42)  # No effect, already present
```

### Characteristics

| Property               | Value                                       |
|:-----------------------|:--------------------------------------------|
| **Type**               | `resident` (reference semantics)            |
| **Capacity**           | Fixed at compile time                       |
| **Size**               | Dynamic (0 to N elements)                   |
| **Memory**             | Persistent space                            |
| **Uniqueness**         | Guaranteed (uses hashing)                   |
| **Collision Handling** | Open addressing (Robin Hood hashing)        |
| **Probing Strategy**   | Linear probing with distance-based stealing |
| **Load Factor**        | Max 85% (N/0.85 slots allocated internally) |

### Common Operations

```razorforge
let set: FixedSet<Text, 32> = FixedSet()

# Adding elements
set.insert("apple")
set.insert("banana")

# Checking membership
if set.contains("apple") { }

# Removing elements
set.remove("apple")
let was_present = set.take("apple")  # Returns bool

# Queries
if set.is_empty() { }
if set.is_full() { }
let count = set.len()
let max = set.capacity()

# Set operations
let union = set1.union(set2)           # set1 ∪ set2
let intersection = set1.intersection(set2)  # set1 ∩ set2
let difference = set1.difference(set2)      # set1 - set2
let is_subset = set1.is_subset_of(set2)
let is_disjoint = set1.is_disjoint(set2)

# Iteration
for elem in set {
    write!(elem)
}

# Clearing
set.clear()
```

### Reference Semantics

```razorforge
let set1: FixedSet<s32, 8> = FixedSet()
set1.insert(1)
set1.insert(2)

let set2 = set1  # Both reference the same set!
set2.insert(3)

write!(set1.len())  # Prints: 3
```

### Implementation Details

`FixedSet` uses the same **open addressing with Robin Hood hashing** strategy as `FixedDict`, but stores only elements (
no separate values):

**Internal Structure** (conceptual):

```razorforge
resident FixedSet<T, N> {
    entries: Chunk<Entry<T>, ceil(N/0.85)>  # Actual slots (more than N)
    count: usize                            # Current number of elements
    max_probe: u8                           # Longest probe distance seen
}

record Entry<T> {
    element: T?        # None = empty slot
    probe_dist: u8     # Distance from ideal slot
}
```

**Performance Characteristics**:

- Average probe length: ~2-3 at 85% load
- Worst-case probe length: ~5-7 (bounded by Robin Hood invariant)
- Insertion/lookup/deletion: O(1) average, O(k) worst-case where k ≤ 7

### Use Cases

- **Unique identifier tracking**
- **De-duplication** in bounded contexts
- **Membership tests** with fixed domain
- **Event filtering** (track seen events)
- **Real-time systems** (bounded operation times)

### Example: Unique Event Tracker

```razorforge
choice EventType {
    BUTTON_PRESS,
    SENSOR_TRIGGER,
    TIMER_EXPIRE,
    NETWORK_EVENT
}

resident EventTracker {
    seen_events: FixedSet<EventType, 16>
}

global var tracker = EventTracker(FixedSet())

routine handle_event(event: EventType) {
    if !tracker.seen_events.contains(event) {
        tracker.seen_events.insert(event)
        write!("First occurrence of {event}")
    }
}
```

---

## FixedDeque: Fixed-Capacity Double-Ended Queues

### Overview

`FixedDeque<T, N>` is a **fixed-capacity double-ended queue** (deque). It's a `resident` type with reference semantics,
implemented as a circular buffer.

```razorforge
# Generic syntax: FixedDeque<ElementType, Capacity>
let queue: FixedDeque<s32, 16> = FixedDeque()  # Max 16 elements
queue.push_back(1)   # Add to back
queue.push_front(2)  # Add to front
```

### Characteristics

| Property           | Value                            |
|:-------------------|:---------------------------------|
| **Type**           | `resident` (reference semantics) |
| **Capacity**       | Fixed at compile time            |
| **Size**           | Dynamic (0 to N elements)        |
| **Memory**         | Persistent space                 |
| **Implementation** | Circular buffer                  |
| **Front/Back Ops** | O(1)                             |

### Common Operations

```razorforge
let deque: FixedDeque<Task, 32> = FixedDeque()

# Adding elements
deque.push_back(task1)   # Add to back - O(1)
deque.push_front(task2)  # Add to front - O(1)

# Removing elements
let back = deque.pop_back()   # Remove from back - O(1)
let front = deque.pop_front() # Remove from front - O(1)

# Accessing elements
let first = deque.front()  # Peek at front
let last = deque.back()    # Peek at back
let elem = deque[5]        # Random access - O(1)

# Queries
if deque.is_empty() { }
if deque.is_full() { }
let count = deque.len()
let max = deque.capacity()

# Rotation (circular buffer operations)
deque.rotate_left(2)   # Rotate elements left
deque.rotate_right(3)  # Rotate elements right

# Iteration
for elem in deque {
    write!(elem)
}

# Clearing
deque.clear()
```

### Reference Semantics

```razorforge
let deque1: FixedDeque<s32, 8> = FixedDeque()
deque1.push_back(1)
deque1.push_back(2)

let deque2 = deque1  # Both reference the same deque!
deque2.push_front(0)

write!(deque1.len())  # Prints: 3
```

### Use Cases

- **Task queues** with priority insertion
- **Sliding window buffers**
- **Undo/redo stacks** (double-ended)
- **Real-time event queues**
- **Work-stealing schedulers**

### Example: Task Scheduler

```razorforge
choice Priority {
    LOW,
    NORMAL,
    HIGH
}

record Task {
    id: u32
    priority: Priority
    handler: fn() -> None
}

resident TaskScheduler {
    tasks: FixedDeque<Task, 64>
}

global var scheduler = TaskScheduler(FixedDeque())

routine schedule_task(task: Task) {
    when task.priority {
        is Priority.HIGH => scheduler.tasks.push_front(task),  # High priority at front
        is Priority.NORMAL => scheduler.tasks.push_back(task), # Normal at back
        is Priority.LOW => {
            # Only add if there's space
            if !scheduler.tasks.is_full() {
                scheduler.tasks.push_back(task)
            }
        }
    }
}

routine run_next_task() {
    if !scheduler.tasks.is_empty() {
        let task = scheduler.tasks.pop_front()
        task.handler()
    }
}
```

---

## Performance Characteristics

### Time Complexity

| Operation           | FixedList | FixedBitList | FixedDict | FixedSet | FixedDeque |
|:--------------------|:----------|:-------------|:----------|:---------|:-----------|
| **Insert at end**   | O(1)      | O(1)         | O(1) avg  | O(1) avg | O(1)       |
| **Insert at front** | O(n)      | O(1)         | N/A       | N/A      | O(1)       |
| **Insert at index** | O(n)      | O(1)         | O(1) avg  | O(1) avg | O(n)       |
| **Remove at end**   | O(1)      | O(1)         | O(1) avg  | O(1) avg | O(1)       |
| **Remove at front** | O(n)      | O(1)         | N/A       | N/A      | O(1)       |
| **Remove at index** | O(n)      | O(1)         | O(1) avg  | O(1) avg | O(n)       |
| **Access by index** | O(1)      | O(1)         | N/A       | N/A      | O(1)       |
| **Search**          | O(n)      | O(n)         | O(1) avg  | O(1) avg | O(n)       |
| **Iteration**       | O(n)      | O(n)         | O(n)      | O(n)     | O(n)       |

### Space Complexity

All fixed collections have **O(N)** space complexity where N is the compile-time capacity, NOT the current size.

```razorforge
# All of these allocate their full capacity upfront:
let list: FixedList<s32, 100> = FixedList()      # 400+ bytes (100 * 4)
let bits: FixedBitList<512> = FixedBitList()     # 64 bytes (512 / 8)
let dict: FixedDict<s32, s32, 50> = FixedDict()  # 400+ bytes + overhead
let set: FixedSet<s32, 50> = FixedSet()          # 200+ bytes + overhead
let deque: FixedDeque<s32, 100> = FixedDeque()   # 400+ bytes + overhead
```

### Cache Performance

All fixed collections are designed to be **cache-friendly**:

- **Small sizes fit in L1 cache** (32-64 KB typically)
- **Contiguous memory layout** for better spatial locality
- **No pointer chasing** (unlike linked structures)
- **Recommended max ≤64 elements** for most types (stays in cache)

---

## Memory Space Behavior

### Global Residents (Persistent Space)

```razorforge
# These live in the persistent space
global var logger: SystemLogger = SystemLogger()
global var gpio: GPIOManager = GPIOManager(FixedBitList(), FixedBitList())

# Survives across routine calls, no heap allocation needed
```

### Local Residents (Dynamic Space)

```razorforge
routine create_local_resident() {
    # This resident is allocated in the dynamic space (heap)!
    let local = SomeResident()

    # It will be deallocated when it goes out of scope
}
```

### Residents in Entities (Dynamic Space)

```razorforge
entity Container {
    # This resident is allocated as part of the entity in dynamic space
    fixed_cache: FixedDict<s32, Text, 16>
}

let container = Container(FixedDict())  # All in dynamic space
```

### Summary Table

| Context            | Memory Space      | Allocation Time       | Lifetime          |
|:-------------------|:------------------|:----------------------|:------------------|
| Global resident    | Persistent        | Compile-time          | Program lifetime  |
| Local resident     | Dynamic           | Runtime               | Scope lifetime    |
| Resident in entity | Dynamic           | Runtime (with entity) | Entity lifetime   |
| Record with Chunk  | Temporary (stack) | Stack frame           | Function lifetime |

---

## Best Practices

### When to Use Each Type

1. **Use `Chunk<T, N>`** for:
    - Fixed-size arrays in `variant` payloads
    - Mathematical vectors (2D, 3D, 4D)
    - Small matrices
    - Network packet buffers

2. **Use `FixedList<T, N>`** for:
    - Small growable collections (≤64 elements)
    - Real-time systems (predictable allocation)
    - Embedded systems (no heap)

3. **Use `FixedBitList<N>`** for:
    - Flag sets (≤512 flags)
    - Bitmap indexes
    - Permission bits
    - GPIO pin states

4. **Use `FixedDict<K, V, N>`** for:
    - Small lookup tables (≤64 entries)
    - Configuration maps
    - Command registries
    - Fixed-size caches

5. **Use `FixedSet<T, N>`** for:
    - Unique identifier tracking (≤64 IDs)
    - De-duplication in bounded contexts
    - Event filtering

6. **Use `FixedDeque<T, N>`** for:
    - Task queues (≤64 tasks)
    - Sliding window buffers
    - Undo/redo stacks
    - Work-stealing schedulers

### Performance Tips

1. **Keep capacities small** (≤64 elements for cache-friendliness)
2. **Use `Chunk` for truly fixed data** (no growth needed)
3. **Pre-size to actual needs** (don't use capacity=1000 if you need 10)
4. **Prefer `FixedBitList` over `FixedList<bool>`** (8x memory savings)
5. **Check `is_full()` before insertion** (avoid panics)

### Freestanding Mode Recommendations

When building freestanding/embedded systems:

1. **Global residents for shared state** (no heap needed)
2. **Chunk for all fixed buffers** (stack-allocated)
3. **FixedList for bounded collections** (predictable memory)
4. **Disable dynamic space** if possible (persistent + temporary only)

```razorforge
# Typical embedded pattern
resident HardwareDriver {
    rx_buffer: FixedDeque<u8, 256>
    tx_buffer: FixedDeque<u8, 256>
    status_flags: FixedBitList<32>
    error_log: FixedList<Chunk<u8, 128>, 16>
}

global var uart_driver = HardwareDriver(
    FixedDeque(), FixedDeque(),
    FixedBitList(), FixedList()
)
```

---

## Comparison with Dynamic Collections

| Feature         | Fixed Collections                 | Dynamic Collections          |
|:----------------|:----------------------------------|:-----------------------------|
| **Capacity**    | Fixed at compile time             | Grows dynamically            |
| **Memory**      | Persistent or dynamic             | Dynamic (heap)               |
| **Allocation**  | Upfront (full capacity)           | On-demand (as needed)        |
| **Performance** | Predictable, cache-friendly       | Unpredictable (allocations)  |
| **Use Case**    | Embedded, real-time, freestanding | General-purpose applications |
| **Overhead**    | Wastes space if under-utilized    | Wastes time on growth        |
| **Safety**      | Panics on overflow                | Allocates more memory        |

**General Rule**: Use fixed collections when you know the maximum size and need predictable performance. Use dynamic
collections when size is unknown or varies widely.

---

## Conclusion

RazorForge's `resident` type and fixed collections provide a powerful middle ground between stack-allocated `record`s
and heap-allocated `entity`s. They are essential tools for:

- **Freestanding/embedded programming** (no heap required)
- **Real-time systems** (predictable performance)
- **High-performance code** (cache-friendly)
- **Global shared state** (persistent memory space)

By understanding the tradeoffs and appropriate use cases, you can write efficient, safe, and predictable systems-level
code with RazorForge.
