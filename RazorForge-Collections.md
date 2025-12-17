# RazorForge Collections

RazorForge provides a comprehensive 3-tier collection system optimized for performance, predictability, and control over
memory layout. Collections are organized by memory model: Value, Resident, and Entity types.

## Table of Contents

- [Overview](#overview)
- [Collection Philosophy](#collection-philosophy)
- [Value Types (Record)](#value-types-record)
- [Resident Types](#resident-types)
- [Entity Types (Heap-Allocated)](#entity-types-heap-allocated)
- [Performance Characteristics](#performance-characteristics)
- [Memory Model Integration](#memory-model-integration)
- [Use Cases](#use-cases)
- [Usage Examples](#usage-examples)

---

## Overview

RazorForge's 3-tier collection system provides fine-grained control over memory layout and performance:

- **Value Types**: Small, immutable collections with value semantics (copied on assignment)
- **Resident Types**: Fixed-capacity collections with reference semantics, optimized for cache locality
- **Entity Types**: Dynamic, heap-allocated collections that grow as needed

This tiered approach allows developers to choose the right collection for their performance and memory requirements.

---

## Collection Philosophy

RazorForge collections are designed for:

- **Predictable Performance**: Choose between bounded (fixed-size) and dynamic collections
- **Memory Control**: Explicit control over stack vs. heap allocation
- **Cache Optimization**: Resident types are sized for L1 cache (32-64 KB)
- **Zero-Cost Abstractions**: No performance penalty for abstraction
- **Embedded-Friendly**: Support for no-heap environments with value and resident types

---

## Value Types (Record)

Value types use record semantics—they're copied by value and are immutable after creation.

### ValueList<T, N>

Fixed-size list with value semantics. All elements are copied when the list is assigned.

**Characteristics**:

- **Size**: Fixed at compile time (N elements)
- **Semantics**: Value (copied on assignment)
- **Mutability**: Immutable after creation
- **Memory**: Stack-allocated

**Example**:

```razorforge
let coords: ValueList<f64, 3> = [1.0, 2.0, 3.0]
let copy = coords  # Full copy of all 3 elements

# Accessing elements
let x = coords[0]  # 1.0
let y = coords[1]  # 2.0
let z = coords[2]  # 3.0
```

**Use Cases**:

- Fixed-size coordinate tuples (2D/3D points)
- Small configuration arrays
- Embedded systems without heap
- Return values from functions

---

### ValueBitList<N>

Fixed-size bit array with value semantics. Efficiently stores N bits.

**Characteristics**:

- **Size**: N bits (compile-time constant)
- **Semantics**: Value (copied on assignment)
- **Memory**: Stack-allocated, packed efficiently

**Example**:

```razorforge
let flags: ValueBitList<8> = ValueBitList()
# All 8 bits copied when assigned

# Note: ValueBitList is immutable
# Use FixedBitList for mutable operations
```

**Use Cases**:

- Flag sets in embedded systems
- Small bitmasks
- State machines with fixed states

---

### ValueTuple<T...>

Heterogeneous fixed-size collection with value semantics. Automatically used when all tuple elements are records.

**Example**:

```razorforge
let point: ValueTuple<s32, s32, f64> = (10, 20, 5.5)

let x = point[0]  # 10
let y = point[1]  # 20
let z = point[2]  # 5.5

# Value semantics
let copy = point  # Full copy of all elements
```

**Use Cases**:

- Return multiple values from functions
- Struct-like data with heterogeneous types
- Small data bundles

---

### Slice<T>

A view into a contiguous sequence of elements. Does not own the data.

**Characteristics**:

- **Ownership**: Non-owning view
- **Lifetime**: Must not outlive the referenced data
- **Mutability**: Can be mutable or immutable

**Example**:

```razorforge
let list = List<s32>()
list.push(1)
list.push(2)
list.push(3)

let view: Slice<s32> = list.as_slice()
let first = view[0]  # 1

# Slice from array
let arr: ValueList<s32, 5> = [1, 2, 3, 4, 5]
let sub_view: Slice<s32> = arr.slice(1, 3)  # Elements 1-3
```

**Use Cases**:

- Zero-copy views of data
- Function parameters to avoid copying
- Working with subsections of arrays

---

## Resident Types

**All resident types are RazorForge-only**. Resident types are fixed-capacity collections with reference semantics but
bounded size at compile time.

**Key Characteristics**:

- **Fixed capacity** at compile time
- **Reference semantics**—assignment creates references, not copies
- **Internal mutability**—can modify even with `let` binding
- **Memory location**—Prefers `persistent` space for globals, `dynamic` space for locals
- **Requires persistent space** enabled in freestanding mode

---

### FixedList<T, N>

Fixed-capacity list that can grow up to N elements. Optimized for small sizes (typically ≤64 elements).

**Complexity**:

- Push/Pop: O(1)
- Index access: O(1)
- Insert/Delete (middle): O(n)

**Example**:

```razorforge
let buffer: FixedList<u8, 16> = FixedList()

buffer.push(42)  # O(1) - can grow up to 16 elements
buffer.push(13)
buffer.push(7)

let first = buffer[0]      # 42
let last = buffer[^1]      # 7

# Reference semantics
let alias = buffer
alias.push(99)
write!(buffer.count)  # Prints: 4 (not 3!)
```

**Methods**:

```razorforge
let list: FixedList<s32, 10> = FixedList()

# Adding elements
list.push(42)       # O(1) - append to end
list.insert(0, 13)  # O(n) - insert at index

# Accessing elements
let first = list[0]
let last = list[list.count() - 1]

# Removing elements
let popped = list.pop()      # O(1) - remove from end
let removed = list.remove(2) # O(n) - remove at index

# Queries
if list.is_empty() { }
if list.is_full() { }
let count = list.count()    # Current length
let max = list.capacity()   # Always N

# Clearing
list.clear()  # Sets length to 0
```

**Use Cases**:

- Small buffers in embedded systems
- Fixed-size work queues
- Cache-friendly data structures

---

### FixedBitList<N>

Fixed-size bit array with N bits. Optimized for small sizes (≤512 bits).

**Complexity**:

- Set/Get bit: O(1)
- Count ones: O(N/64)

**Example**:

```razorforge
let flags: FixedBitList<64> = FixedBitList()

flags[0] = true
flags.set(5)      # Set bit 5 to true
flags.clear(10)   # Set bit 10 to false

if flags[0] { }   # Check bit value

# Queries
let ones = flags.count_ones()
if flags.all() { }  # All bits true?
if flags.any() { }  # Any bit true?
```

**Bitwise Operations**:

```razorforge
let bits1: FixedBitList<128> = FixedBitList()
let bits2: FixedBitList<128> = FixedBitList()

# Bitwise operations
let and_result = bits1.and(bits2)
let or_result = bits1.or(bits2)
let xor_result = bits1.xor(bits2)
```

**Use Cases**:

- Permission flags
- State machines
- Bloom filters
- Cache line bitmasks

---

### FixedDict<K, V, N>

Fixed-capacity hash map with maximum N entries. Uses open addressing with Robin Hood hashing.

**Complexity**:

- Insert/Lookup/Delete: O(1) average
- Load factor: Automatically 85% (N/0.85 slots allocated)

**Implementation**: Open addressing with Robin Hood hashing for optimal cache performance and bounded probe distances.

**Example**:

```razorforge
let cache: FixedDict<ValueText<letter32, 32>, s32, 16> = FixedDict()

cache.insert(ValueText("key"), 42)
cache[ValueText("another")] = 13

let value = cache[ValueText("key")]  # 42

if cache.is_full() { }  # Check capacity
```

**Methods**:

```razorforge
let dict: FixedDict<ValueText<letter32, 32>, s32, 32> = FixedDict()

# Inserting
dict.insert(ValueText("apple"), 42)
dict[ValueText("banana")] = 13

# Accessing
if dict.contains_key(ValueText("apple")) { }
let value = dict.get(ValueText("apple"))  # Returns Option<s32>
let value = dict[ValueText("apple")]      # Panics if not found

# Removing
dict.remove(ValueText("apple"))

# Queries
if dict.is_empty() { }
if dict.is_full() { }
let count = dict.count
```

**Internal Structure** (conceptual):

```razorforge
resident FixedDict<K, V, N> {
    var entries: FixedList<Entry<K, V>, ceil(N/0.85)>  # 85% load factor
    var count: usize
    var max_probe: u8
}

record Entry<K, V> {
    key: K?             # None = empty slot
    value: V
    probe_dist: u8      # Robin Hood hashing distance
}
```

**Use Cases**:

- Small caches
- Symbol tables in embedded compilers
- Configuration maps

---

### FixedSet<T, N>

Fixed-capacity hash set with maximum N unique elements. Uses open addressing with Robin Hood hashing.

**Complexity**:

- Insert/Contains/Delete: O(1) average

**Example**:

```razorforge
let active: FixedSet<s32, 32> = FixedSet()

active.insert(5)
active.insert(5)  # No effect - already present

if active.contains(5) { }
```

**Methods**:

```razorforge
let set: FixedSet<Text, 32> = FixedSet()

# Adding elements
set.insert("apple")

# Checking membership
if set.contains("apple") { }

# Set operations
let union = set1.union(set2)
let intersection = set1.intersection(set2)
let difference = set1.difference(set2)
```

**Use Cases**:

- Unique identifier tracking
- Deduplication
- Membership testing with bounded size

---

### FixedDeque<T, N>

Fixed-capacity double-ended queue implemented as circular buffer. O(1) operations at both ends.

**Complexity**:

- Push/Pop (both ends): O(1)
- Random access: O(1)

**Implementation**: Circular buffer for cache-friendly O(1) operations at both ends.

**Example**:

```razorforge
let queue: FixedDeque<Task, 64> = FixedDeque()

queue.push_front(task1)  # O(1)
queue.push_back(task2)   # O(1)

let front = queue.pop_front()  # O(1)
let back = queue.pop_back()    # O(1)
```

**Methods**:

```razorforge
let deque: FixedDeque<Task, 32> = FixedDeque()

# Adding elements
deque.push_back(task1)   # O(1)
deque.push_front(task2)  # O(1)

# Removing elements
let back = deque.pop_back()    # O(1)
let front = deque.pop_front()  # O(1)

# Accessing elements
let first = deque.front()
let last = deque.back()
let elem = deque[5]      # Random access O(1)

# Rotation
deque.rotate_left(2)
deque.rotate_right(3)
```

**Use Cases**:

- Task queues
- Sliding window algorithms
- Undo/redo buffers

---

### Reference Semantics Example

All `resident` types have reference semantics, unlike `record` types:

```razorforge
let list1: FixedList<s32, 5> = FixedList()
list1.push(1)
list1.push(2)

let list2 = list1  # Both reference the same list!
list2.push(3)      # Modifies the shared list

write!(list1.count)  # Prints: 3 (not 2!)
```

---

### Fixed Collections Overview

All fixed collections are `resident` types with bounded capacity at compile time. They are cache-optimized and designed
for predictable performance.

| Type                 | Description                       | Max Recommended Size |
|:---------------------|:----------------------------------|:---------------------|
| `FixedList<T, N>`    | Fixed-capacity list               | ≤64 elements         |
| `FixedBitList<N>`    | Fixed-size bit array              | ≤512 bits (64 bytes) |
| `FixedDict<K, V, N>` | Fixed-capacity hash map           | ≤64 entries          |
| `FixedSet<T, N>`     | Fixed-capacity hash set           | ≤64 elements         |
| `FixedDeque<T, N>`   | Fixed-capacity double-ended queue | ≤64 elements         |

---

## Entity Types (Heap-Allocated)

Entity types are dynamic, growable collections allocated on the heap. They grow automatically as needed.

### List<T>

Dynamic array (like std::vector or Vec). Grows by doubling capacity.

**Complexity**:

- Push/Pop (end): O(1) amortized
- Index access: O(1)
- Insert/Delete (middle): O(n)

**Example**:

```razorforge
let items = List<s32>()

items.push(42)  # Amortized O(1)
items.push(13)

let first = items[0]
let last = items[^1]

# Reference semantics
let alias = items
alias.push(99)
write!(items.count)  # Prints: 3
```

**Use Cases**:

- General-purpose dynamic arrays
- When size is not known at compile time
- Large collections

---

### BitList

Growable bit vector, heap-allocated. Automatically resizes as needed.

**Example**:

```razorforge
let bits = BitList()

bits.push(true)
bits.push(false)

bits[0] = true
let bit = bits[0]
```

**Use Cases**:

- Dynamic boolean flags
- Large bitmaps
- Bloom filters

---

### Deque<T>

Double-ended queue. O(1) operations at both ends. Implemented as circular buffer.

**Example**:

```razorforge
let queue = Deque<Task>()

queue.push_front(task1)  # O(1)
queue.push_back(task2)   # O(1)

let front = queue.pop_front()
let back = queue.pop_back()
```

**Use Cases**:

- Task queues
- Breadth-first search
- Sliding windows

---

### Dict<K, V>

Hash map. O(1) average insert/lookup/delete. Uses separate chaining with SortedDict for collision chains.

**Important**: In RazorForge, Dict keys **must be record types** (value semantics). For text keys, use
`ValueText<T, N>`.

**Implementation**: Uses separate chaining for collision resolution, where each bucket contains a `SortedDict` to handle
collisions efficiently with ordered traversal.

**Example**:

```razorforge
# Keys must be records
let users = Dict<s32, User>()
users[123] = User("Alice")

if users.contains_key(123) {
    write!("User found")
}

# For text keys, use ValueText
let cache = Dict<ValueText<letter32, 64>, Result>()
cache[ValueText("key")] = result
```

**Use Cases**:

- Fast lookups by ID
- Caches
- Indexing

---

### Set<T>

Hash set for unique values. O(1) average insert/lookup/delete. Uses separate chaining with SortedSet for collision
chains.

**Implementation**: Uses separate chaining for collision resolution, where each bucket contains a `SortedSet` to handle
collisions efficiently with ordered traversal.

**Example**:

```razorforge
let unique = Set<Text>()

unique.insert("apple")

if unique.contains("apple") {
    write!("Apple is in the fruit basket!")
}
```

**Use Cases**:

- Deduplication
- Membership testing
- Set operations

---

### SortedDict<K, V>

B-tree map. Keys always sorted, O(log n) operations, efficient iteration in sorted order.

**Important**: In RazorForge, keys must be record types.

**Example**:

```razorforge
# Note: In RazorForge, Dict keys must be records
# For text keys, use ValueText<T, N> or a custom record type
let sorted_users = SortedDict<ValueText<letter32, 64>, User>()

sorted_users[ValueText("Alice")] = user1

for (name, user) in sorted_users.iter() {
    # Iterates alphabetically by name
}
```

**Use Cases**:

- Sorted data
- Range queries
- Ordered iteration

---

### SortedSet<T>

B-tree set. Always sorted, O(log n) operations. Range queries efficient. Supports indexing.

**Example**:

```razorforge
let sorted = SortedSet<s32>()

sorted.insert(5)
sorted.insert(1)
sorted.insert(3)

let first = sorted[0]  # 1 (O(log n) access)
let range = sorted.range(1, 10)  # Get all values 1-10
```

**Use Cases**:

- Sorted unique elements
- Finding k-th element
- Range queries

---

### SortedList<T>

B-tree that allows duplicates. Maintains sort order, supports O(log n) indexing.

**Example**:

```razorforge
let grades = SortedList<f64>()

grades.insert(85.5)
grades.insert(85.5)  # Duplicates allowed

let median = grades[grades.count / 2]  # O(log n) access
```

**Use Cases**:

- Sorted data with duplicates
- Percentile calculations
- Time-series data

---

### PriorityQueue<TElement, TPriority>

Binary min-heap by default. O(log n) insert/extract-min. For task scheduling, pathfinding.

**Example**:

```razorforge
let tasks = PriorityQueue<Task, s32>()

tasks.push(high_priority_task, 1)
tasks.push(low_priority_task, 10)

let next = tasks.pop!()  # Gets highest priority (lowest number)
```

**Use Cases**:

- Task scheduling
- Dijkstra's algorithm
- Event simulation

---

### Tuple<T...>

Heterogeneous fixed-size collection, entity under the hood. Used when tuple contains non-record types.

**Example**:

```razorforge
let mixed: Tuple<s32, Text, List<s32>> = (42, "hello", List())

let first = mixed[0]   # 42
let second = mixed[1]  # "hello"
```

**Use Cases**:

- Heterogeneous return values
- Grouping related data

---

## Performance Characteristics

### Hash-Based Collections (Dict, Set, FixedDict, FixedSet)

- **Insert**: O(1) average, O(n) worst case
- **Lookup**: O(1) average, O(n) worst case
- **Delete**: O(1) average, O(n) worst case
- **Iteration**: O(n)

Fixed versions have bounded capacity and no reallocation overhead.

### Sorted Collections (SortedDict, SortedSet, SortedList)

All use B-tree structures:

- **Insert**: O(log n)
- **Delete**: O(log n)
- **Search**: O(log n)
- **Indexing**: O(log n)
- **Range queries**: O(log n + k) where k is result size
- **Iteration**: O(n) in sorted order

### Dynamic Arrays (List, Deque, FixedList, FixedDeque)

- **Push/Pop (end)**: O(1) amortized (O(1) guaranteed for Fixed versions)
- **Push/Pop (front, Deque only)**: O(1)
- **Index access**: O(1)
- **Insert/Delete middle**: O(n)

### Priority Queue

- **Push**: O(log n)
- **Pop (min)**: O(log n)
- **Peek**: O(1)

### Fixed-Size Collections

- Similar complexity to dynamic versions
- No reallocation overhead
- Better cache locality
- Fails when capacity exceeded
- Recommended sizes: ≤64 elements for optimal L1 cache usage

---

## Memory Model Integration

RazorForge collections integrate with three memory spaces:

### Temporary Space

- **Value types**: `ValueList`, `ValueBitList`, `ValueTuple`, `Slice`
- Short-lived, function-scoped
- Stack-allocated

### Persistent Space

- **Resident types** (global): `FixedList`, `FixedDict`, etc.
- Long-lived, program-scoped
- Required for freestanding mode

### Dynamic Space

- **Entity types**: `List`, `Dict`, `Set`, etc.
- **Resident types** (local): When used in function scope
- Heap-allocated, garbage collected

**Example**:

```razorforge
# Value type - temporary space (stack)
let point: ValueList<f64, 3> = [1.0, 2.0, 3.0]

# Resident type - persistent space (global) or dynamic space (local)
let buffer: FixedList<u8, 16> = FixedList()

# Entity type - dynamic space (heap)
let items = List<s32>()
```

---

## Use Cases

### Embedded Systems

- **No heap allocation**: Use `ValueList`, `ValueBitList`, `FixedList`, etc.
- **Predictable memory**: Fixed-capacity collections
- **Real-time**: Bounded operation times

**Example**:

```razorforge
# Embedded sensor buffer
let sensor_data: FixedList<f32, 100> = FixedList()

# Process in real-time with bounded operations
for sample in sensor_stream {
    if not sensor_data.is_full() {
        sensor_data.push(sample)
    }
}
```

---

### Real-Time Systems

- **Bounded execution time**: Fixed-capacity collections
- **No dynamic allocation**: Avoid GC pauses
- **Cache-friendly**: Small fixed collections

**Example**:

```razorforge
# Real-time task queue
let task_queue: FixedDeque<Task, 32> = FixedDeque()

# O(1) guaranteed operations
task_queue.push_back(task)
let next = task_queue.pop_front()
```

---

### Cache-Friendly Code

- **L1 cache**: FixedList<T, 64> for 64 pointers ≈ 512 bytes
- **Sequential access**: Better cache line utilization
- **Small working sets**: Keep hot data in cache

**Example**:

```razorforge
# Cache-friendly lookup table
let lookup: FixedDict<u8, Result, 64> = FixedDict()
```

---

### Global State (Freestanding Mode)

- **Persistent space**: Required for global resident types
- **No dynamic allocation**: Only value and resident types

**Example**:

```razorforge
# Global state in embedded system
let global_cache: FixedDict<u32, Data, 32> = FixedDict()
```

---

## Usage Examples

### Tuple vs ValueTuple

The compiler automatically chooses between `Tuple` (entity) and `ValueTuple` (record) based on element types:

```razorforge
# All records -> ValueTuple (value semantics)
let point: ValueTuple<s32, s32, f64> = (10, 20, 5.5)
let copy = point  # Full copy

# Contains entity -> Tuple (reference semantics)
let mixed: Tuple<s32, List<s32>> = (42, List())
let alias = mixed  # Shallow copy of reference
```

---

### Collection Initialization

Collections require explicit type parameters:

```razorforge
# Entity collections
let list = List<s32>()

# Note: Dict keys must be records in RazorForge
let dict = Dict<ValueText<letter32, 64>, User>()
let sorted = SortedSet<f64>()

# Resident collections
let fixed: FixedList<s32, 16> = FixedList()
let cache: FixedDict<ValueText<letter32, 32>, s32, 32> = FixedDict()

# Value collections
let buffer: ValueList<u8, 256> = [1, 2, 3]
```

---

### Range Queries with Sorted Collections

```razorforge
let scores = SortedSet<s32>()

scores.insert(95)
scores.insert(87)
scores.insert(92)
scores.insert(78)

# Get all scores between 80 and 95
let passing = scores.range(80, 95)
```

---

### Working with Text Types

```razorforge
# Dynamic text (entity)
let message = Text("Hello")
message.push_str(", World!")

# Fixed-size text (resident)
let buffer: FixedText<64> = "Temporary"

# Value text (record) - required for Dict keys
let tag: ValueText<letter32, 16> = "HEADER"
```

---

### Dict with Record Keys

In RazorForge, Dict keys must be record types:

```razorforge
# Integer keys (records)
let users = Dict<s32, User>()
users[123] = user

# Text keys - use ValueText
let cache = Dict<ValueText<letter32, 64>, Result>()
cache["key"] = result

# Custom record keys
record UserId {
    id: s32
}

let lookup = Dict<UserId, User>()
lookup[UserId(123)] = user
```

---

### Choosing the Right Collection

**Small, fixed-size data (≤64 elements)**:

- Use `FixedList`, `FixedDict`, etc. for reference semantics
- Use `ValueList` for value semantics

**Dynamic, growable data**:

- Use `List`, `Dict`, `Set`, etc.

**Sorted data**:

- Use `SortedDict`, `SortedSet`, `SortedList`

**Priority-based access**:

- Use `PriorityQueue`

**Embedded/Real-time**:

- Prefer value and resident types
- Avoid entity types if possible

---

## See Also

- [Suflae-Collections](Suflae-Collections.md) - Suflae's collection system
- [RazorForge-Text](RazorForge-Text.md) - String and text handling in RazorForge
- [RazorForge-Memory-Model](RazorForge-Memory-Model.md) - Understanding record, resident, and entity semantics
- [RazorForge-Containers-And-Iterators](RazorForge-Containers-And-Iterators.md) - Working with containers and iteration
