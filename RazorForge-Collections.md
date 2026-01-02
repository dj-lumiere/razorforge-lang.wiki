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
- **Mutability**: Immutable after creation (no add/remove/setitem)
- **Memory**: Stack-allocated

**Example**:

```razorforge
let coords: ValueList<F64, 3> = [1.0, 2.0, 3.0]
let copy = coords  # Full copy of all 3 elements

# Read-only access via indexing
let x = coords[0]  # 1.0 (calls __getitem__!)
let y = coords[1]  # 2.0
let z = coords[2]  # 3.0

# Safe variant for bounds checking
let maybe_x = coords.try_getitem(5)  # returns F64?

# coords[0] = 5.0  # ERROR: ValueList is immutable
# coords.add_last(4.0)  # ERROR: ValueList is immutable
```

**Methods**:

| Method               | Returns | Description                                |
|----------------------|---------|--------------------------------------------|
| `[index]`            | `T`     | Get element (crashes if out of bounds)     |
| `try_getitem(index)` | `T?`    | Safe get (returns absent if out of bounds) |
| `count()`            | `UAddr` | Number of elements                         |
| `is_empty()`         | `Bool`  | Check if empty                             |

**Use Cases**:

- Fixed-size coordinate arrays (2D/3D points)
- Small configuration arrays
- Embedded systems without heap
- Return values from functions

---

### ValueBitList<N>

Fixed-size bit array with value semantics. Efficiently stores N bits.

**Characteristics**:

- **Size**: N bits (compile-time constant)
- **Semantics**: Value (copied on assignment)
- **Mutability**: Immutable after creation (no setitem)
- **Memory**: Stack-allocated, packed efficiently

**Example**:

```razorforge
let flags: ValueBitList<8> = ValueBitList([true, false, true, false, false, false, false, false])
# All 8 bits copied when assigned

# Read-only access
let bit0 = flags[0]  # true (calls __getitem__!)
let maybe_bit = flags.try_getitem(10)  # returns Bool? (absent if out of bounds)

# flags[0] = false  # ERROR: ValueBitList is immutable
# Use FixedBitList for mutable operations
```

**Methods**:

| Method               | Returns | Description                        |
|----------------------|---------|------------------------------------|
| `[index]`            | `Bool`  | Get bit (crashes if out of bounds) |
| `try_getitem(index)` | `Bool?` | Safe get                           |
| `count()`            | `UAddr` | Number of bits (always N)          |
| `count_ones()`       | `UAddr` | Number of true bits                |
| `all()`              | `Bool`  | All bits true?                     |
| `any()`              | `Bool`  | Any bit true?                      |

**Use Cases**:

- Flag sets in embedded systems
- Small bitmasks
- State machines with fixed states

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

- Add/Remove (end): O(1)
- Index access: O(1)
- Add/Remove (middle): O(n)

**Example**:

```razorforge
let buffer: FixedList<U8, 16> = FixedList()

buffer.add_last!(42)  # O(1) - can grow up to 16 elements
buffer.add_last!(13)
buffer.add_last!(7)

let first = buffer[0]      # 42 (calls __getitem__!)
let last = buffer[^1]      # 7

# Reference semantics
let alias = buffer
alias.add_last!(99)
write!(buffer.count())  # Prints: 4 (not 3!)
```

**Methods**:

| Method             | Parameters                  | Returns | Description                                            |
|--------------------|-----------------------------|---------|--------------------------------------------------------|
| `add_last!`        | `value: T`                  | —       | Append to end (O(1), crashes if full)                  |
| `add_first!`       | `value: T`                  | —       | Prepend to start (O(n), crashes if full)               |
| `add!`             | `at: UAddr, value: T`       | —       | Insert at position (O(n), crashes if full)             |
| `add_all!`         | `items: List<T>`            | —       | Add multiple at end (crashes if full)                  |
| `add_all!`         | `at: UAddr, items: List<T>` | —       | Add multiple at position (crashes if full)             |
| `try_add_last`     | `value: T`                  | `Bool?` | Safe append                                            |
| `try_add_first`    | `value: T`                  | `Bool?` | Safe prepend                                           |
| `try_add`          | `at: UAddr, value: T`       | `Bool?` | Safe insert                                            |
| `[index]`          | `index: UAddr`              | `T`     | Get element (`__getitem__!`, crashes if out of bounds) |
| `[index] = value`  | `index: UAddr, value: T`    | —       | Set element (`__setitem__!`, crashes if out of bounds) |
| `try_getitem`      | `index: UAddr`              | `T?`    | Safe get                                               |
| `try_setitem`      | `index: UAddr, value: T`    | `Bool?` | Safe set                                               |
| `remove_last!`     | —                           | `T`     | Remove from end (O(1), crashes if empty)               |
| `remove_first!`    | —                           | `T`     | Remove from start (O(n), crashes if empty)             |
| `remove!`          | `at: UAddr`                 | `T`     | Remove at position (O(n), crashes if out of bounds)    |
| `try_remove_last`  | —                           | `T?`    | Safe remove from end                                   |
| `try_remove_first` | —                           | `T?`    | Safe remove from start                                 |
| `try_remove`       | `at: UAddr`                 | `T?`    | Safe remove at position                                |
| `count`            | —                           | `UAddr` | Current number of elements                             |
| `capacity`         | —                           | `UAddr` | Maximum capacity (always N)                            |
| `is_empty`         | —                           | `Bool`  | Check if empty                                         |
| `is_full`          | —                           | `Bool`  | Check if at capacity                                   |
| `clear`            | —                           | —       | Remove all elements                                    |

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

# Setting bits (crash if out of bounds)
flags[0] = true              # __setitem__!
flags.try_setitem(100, true) # Safe variant, returns Bool?

# Getting bits (crash if out of bounds)
if flags[0] { }              # __getitem__!
let maybe = flags.try_getitem(100)  # Safe variant, returns Bool?

# Queries
let ones = flags.count_ones()  # UAddr
let total = flags.count()      # UAddr - always N
if flags.all() { }             # All bits true?
if flags.any() { }             # Any bit true?
```

**Bitwise Operations**:

```razorforge
let bits1: FixedBitList<128> = FixedBitList()
let bits2: FixedBitList<128> = FixedBitList()

# Bitwise operations (return new FixedBitList)
let and_result = bits1.and(bits2)
let or_result = bits1.or(bits2)
let xor_result = bits1.xor(bits2)
let not_result = bits1.not()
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

- Add/Lookup/Remove: O(1) average
- Load factor: Automatically 85% (N/0.85 slots allocated)

**Implementation**: Open addressing with Robin Hood hashing for optimal cache performance and bounded probe distances.

**Example**:

```razorforge
let cache: FixedDict<ValueText<32>, S32, 16> = FixedDict()

cache.add!(ValueText("key"), 42)         # Crash if full
cache[ValueText("key")] = 100            # Update existing (crash if not found)

let value = cache[ValueText("key")]      # 100 (crash if not found)

if cache.is_full() { }  # Check capacity
```

**Methods**:

| Method          | Parameters                  | Returns | Description                                            |
|-----------------|-----------------------------|---------|--------------------------------------------------------|
| `add!`          | `key: K, value: V`          | —       | Add key-value pair (crashes if full)                   |
| `add_all!`      | `other: FixedDict<K, V, N>` | —       | Add all from another dict (crashes if full)            |
| `try_add`       | `key: K, value: V`          | `Bool?` | Safe add                                               |
| `[key]`         | `key: K`                    | `V`     | Get value (`__getitem__!`, crashes if not found)       |
| `[key] = value` | `key: K, value: V`          | —       | Update existing (`__setitem__!`, crashes if not found) |
| `try_getitem`   | `key: K`                    | `V?`    | Safe get                                               |
| `try_setitem`   | `key: K, value: V`          | `Bool?` | Safe set                                               |
| `remove!`       | `key: K`                    | `V`     | Remove entry (crashes if not found)                    |
| `try_remove`    | `key: K`                    | `V?`    | Safe remove                                            |
| `contains_key`  | `key: K`                    | `Bool`  | Check if key exists                                    |
| `count`         | —                           | `UAddr` | Number of entries                                      |
| `is_empty`      | —                           | `Bool`  | Check if empty                                         |
| `is_full`       | —                           | `Bool`  | Check if at capacity                                   |
| `clear`         | —                           | —       | Remove all entries                                     |

**Use Cases**:

- Small caches
- Symbol tables in embedded compilers
- Configuration maps

---

### FixedSet<T, N>

Fixed-capacity hash set with maximum N unique elements. Uses open addressing with Robin Hood hashing.

**Complexity**:

- Add/Contains/Remove: O(1) average

**Example**:

```razorforge
let active: FixedSet<S32, 32> = FixedSet()

active.add!(5)     # Crash if full
active.add!(5)     # No effect - already present

if active.contains(5) { }
```

**Methods**:

| Method         | Parameters              | Returns          | Description                                    |
|----------------|-------------------------|------------------|------------------------------------------------|
| `add!`         | `value: T`              | —                | Add element (crashes if full, no-op if exists) |
| `add_all!`     | `items: List<T>`        | —                | Add multiple elements (crashes if full)        |
| `try_add`      | `value: T`              | `Bool?`          | Safe add                                       |
| `remove!`      | `value: T`              | —                | Remove element (crashes if not found)          |
| `try_remove`   | `value: T`              | `Bool?`          | Safe remove                                    |
| `contains`     | `value: T`              | `Bool`           | Check membership                               |
| `union`        | `other: FixedSet<T, N>` | `FixedSet<T, N>` | Set union                                      |
| `intersection` | `other: FixedSet<T, N>` | `FixedSet<T, N>` | Set intersection                               |
| `difference`   | `other: FixedSet<T, N>` | `FixedSet<T, N>` | Set difference                                 |
| `count`        | —                       | `UAddr`          | Number of elements                             |
| `is_empty`     | —                       | `Bool`           | Check if empty                                 |
| `is_full`      | —                       | `Bool`           | Check if at capacity                           |
| `clear`        | —                       | —                | Remove all elements                            |

**Use Cases**:

- Unique identifier tracking
- Deduplication
- Membership testing with bounded size

---

### FixedDeque<T, N>

Fixed-capacity double-ended queue implemented as circular buffer. O(1) operations at both ends.

**Complexity**:

- Add/Remove (both ends): O(1)
- Random access: O(1)

**Implementation**: Circular buffer for cache-friendly O(1) operations at both ends.

**Example**:

```razorforge
let queue: FixedDeque<Task, 64> = FixedDeque()

queue.add_first!(task1)  # O(1) - crash if full
queue.add_last!(task2)   # O(1) - crash if full

let front = queue.remove_first!()  # O(1) - crash if empty
let back = queue.remove_last!()    # O(1) - crash if empty
```

**Methods**:

| Method             | Parameters               | Returns | Description                                            |
|--------------------|--------------------------|---------|--------------------------------------------------------|
| `add_last!`        | `value: T`               | —       | Add to end (O(1), crashes if full)                     |
| `add_first!`       | `value: T`               | —       | Add to front (O(1), crashes if full)                   |
| `add_all!`         | `items: List<T>`         | —       | Add multiple at end (crashes if full)                  |
| `try_add_last`     | `value: T`               | `Bool?` | Safe add to end                                        |
| `try_add_first`    | `value: T`               | `Bool?` | Safe add to front                                      |
| `remove_last!`     | —                        | `T`     | Remove from end (O(1), crashes if empty)               |
| `remove_first!`    | —                        | `T`     | Remove from front (O(1), crashes if empty)             |
| `try_remove_last`  | —                        | `T?`    | Safe remove from end                                   |
| `try_remove_first` | —                        | `T?`    | Safe remove from front                                 |
| `[index]`          | `index: UAddr`           | `T`     | Get element (`__getitem__!`, crashes if out of bounds) |
| `[index] = value`  | `index: UAddr, value: T` | —       | Set element (`__setitem__!`, crashes if out of bounds) |
| `try_getitem`      | `index: UAddr`           | `T?`    | Safe get                                               |
| `try_setitem`      | `index: UAddr, value: T` | `Bool?` | Safe set                                               |
| `count`            | —                        | `UAddr` | Number of elements                                     |
| `capacity`         | —                        | `UAddr` | Maximum capacity (always N)                            |
| `is_empty`         | —                        | `Bool`  | Check if empty                                         |
| `is_full`          | —                        | `Bool`  | Check if at capacity                                   |
| `rotate_left`      | `n: UAddr`               | —       | Rotate elements left                                   |
| `rotate_right`     | `n: UAddr`               | —       | Rotate elements right                                  |
| `clear`            | —                        | —       | Remove all elements                                    |

**Use Cases**:

- Task queues
- Sliding window algorithms
- Undo/redo buffers

---

### Reference Semantics Example

All `resident` types have reference semantics, unlike `record` types:

```razorforge
let list1: FixedList<S32, 5> = FixedList()
list1.add_last!(1)
list1.add_last!(2)

let list2 = list1  # Both reference the same list!
list2.add_last!(3) # Modifies the shared list

write!(list1.count())  # Prints: 3 (not 2!)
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

- Add/Remove (end): O(1) amortized
- Index access: O(1)
- Add/Remove (middle): O(n)

**Example**:

```razorforge
let items = List<S32>()

items.add_last(42)  # Amortized O(1)
items.add_last(13)

let first = items[0]       # __getitem__!
let last = items[^1]

# Reference semantics
let alias = items
alias.add_last(99)
write!(items.count())  # Prints: 3
```

**Methods**:

| Method             | Parameters                  | Returns | Description                                            |
|--------------------|-----------------------------|---------|--------------------------------------------------------|
| `add_last`         | `value: T`                  | —       | Append to end (O(1) amortized)                         |
| `add_first`        | `value: T`                  | —       | Prepend to start (O(n))                                |
| `add`              | `at: UAddr, value: T`       | —       | Insert at position (O(n))                              |
| `add_all`          | `items: List<T>`            | —       | Add multiple at end                                    |
| `add_all`          | `at: UAddr, items: List<T>` | —       | Add multiple at position                               |
| `[index]`          | `index: UAddr`              | `T`     | Get element (`__getitem__!`, crashes if out of bounds) |
| `[index] = value`  | `index: UAddr, value: T`    | —       | Set element (`__setitem__!`, crashes if out of bounds) |
| `try_getitem`      | `index: UAddr`              | `T?`    | Safe get                                               |
| `try_setitem`      | `index: UAddr, value: T`    | `Bool?` | Safe set                                               |
| `remove_last!`     | —                           | `T`     | Remove from end (O(1), crashes if empty)               |
| `remove_first!`    | —                           | `T`     | Remove from start (O(n), crashes if empty)             |
| `remove!`          | `at: UAddr`                 | `T`     | Remove at position (O(n), crashes if out of bounds)    |
| `try_remove_last`  | —                           | `T?`    | Safe remove from end                                   |
| `try_remove_first` | —                           | `T?`    | Safe remove from start                                 |
| `try_remove`       | `at: UAddr`                 | `T?`    | Safe remove at position                                |
| `count`            | —                           | `UAddr` | Number of elements                                     |
| `is_empty`         | —                           | `Bool`  | Check if empty                                         |
| `clear`            | —                           | —       | Remove all elements                                    |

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

bits.add_last(true)
bits.add_last(false)

# Indexing (crash if out of bounds)
bits[0] = true           # __setitem__!
let bit = bits[0]        # __getitem__!

# Safe variants
bits.try_setitem(100, true)
let maybe = bits.try_getitem(100)

# Queries
let count = bits.count()       # UAddr
let ones = bits.count_ones()   # UAddr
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

queue.add_first(task1)  # O(1)
queue.add_last(task2)   # O(1)

let front = queue.remove_first!()  # Crash if empty
let back = queue.remove_last!()    # Crash if empty

# Safe variants
let maybe = queue.try_remove_first()
let maybe = queue.try_remove_last()

# Indexing (crash if out of bounds)
let elem = queue[5]              # __getitem__!
queue[0] = new_task              # __setitem__!
```

**Use Cases**:

- Task queues
- Breadth-first search
- Sliding windows

---

### Dict<K, V>

Hash map. O(1) average add/lookup/remove. Uses separate chaining with SortedDict for collision chains.

**Important**: In RazorForge, Dict keys **must be record types** (value semantics). For text keys, use
`ValueText<T, N>`.

**Implementation**: Uses separate chaining for collision resolution, where each bucket contains a `SortedDict` to handle
collisions efficiently with ordered traversal.

**Example**:

```razorforge
# Keys must be records
let users = Dict<S32, User>()

users.add(123, User("Alice"))     # Add new key-value
users[123] = User("Bob")          # Update existing (crash if not found)

let user = users[123]             # __getitem__! (crash if not found)
let maybe = users.try_getitem(999)  # Returns User?

if users.contains_key(123) { }

# Remove (crash if not found)
users.remove!(123)
users.try_remove(999)  # Returns User?

# Queries
let count = users.count()  # UAddr
```

**Use Cases**:

- Fast lookups by ID
- Caches
- Indexing

---

### Set<T>

Hash set for unique values. O(1) average add/lookup/remove. Uses separate chaining with SortedSet for collision
chains.

**Implementation**: Uses separate chaining for collision resolution, where each bucket contains a `SortedSet` to handle
collisions efficiently with ordered traversal.

**Example**:

```razorforge
let unique = Set<S32>()

unique.add(5)
unique.add(5)  # No effect - already present
unique.add_all([1, 2, 3])

if unique.contains(5) { }

# Remove (crash if not found)
unique.remove!(5)
unique.try_remove(999)  # Returns Bool?

# Queries
let count = unique.count()  # UAddr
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
let sorted_users = SortedDict<ValueText<64>, User>()

sorted_users.add(ValueText("Alice"), user1)
sorted_users[ValueText("Alice")] = user2  # Update (crash if not found)

let user = sorted_users[ValueText("Alice")]  # __getitem__!
let maybe = sorted_users.try_getitem(ValueText("Missing"))

# Remove (crash if not found)
sorted_users.remove!(ValueText("Alice"))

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
let sorted = SortedSet<S32>()

sorted.add(5)
sorted.add(1)
sorted.add(3)

let first = sorted[0]  # 1 (O(log n) access, __getitem__!)
let range = sorted.range(1, 10)  # Get all values 1-10

# Remove (crash if not found)
sorted.remove!(5)
sorted.try_remove(999)
```

**Use Cases**:

- Sorted unique elements
- Finding k-th element
- Range queries

---

### SortedList<T>

B-tree that allows duplicates. Maintains sort order, supports O(log n) indexing. Read-only indexing (no `__setitem__!`).

**Example**:

```razorforge
let grades = SortedList<F64>()

grades.add(85.5)
grades.add(85.5)  # Duplicates allowed

let median = grades[grades.count() // 2]  # O(log n) access, __getitem__!

# Remove (crash if not found)
grades.remove!(85.5)
```

**Use Cases**:

- Sorted data with duplicates
- Percentile calculations
- Time-series data

---

### PriorityQueue<TElement, TPriority>

Binary min-heap by default. O(log n) add/remove-min. For task scheduling, pathfinding.

**Example**:

```razorforge
let tasks = PriorityQueue<Task, S32>()

tasks.add(high_priority_task, 1)
tasks.add(low_priority_task, 10)

let next = tasks.remove_first!()  # Gets highest priority (lowest number)
let maybe = tasks.try_remove_first()  # Safe variant

# Queries
let count = tasks.count()  # UAddr
if tasks.is_empty() { }
```

**Use Cases**:

- Task scheduling
- Dijkstra's algorithm
- Event simulation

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

### Dynamic Lists (List, Deque, FixedList, FixedDeque)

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

- **Value types**: `ValueList`, `ValueBitList`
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
let point: ValueList<F64, 3> = [1.0, 2.0, 3.0]

# Resident type - persistent space (global) or dynamic space (local)
let buffer: FixedList<U8, 16> = FixedList()

# Entity type - dynamic space (heap)
let items = List<S32>()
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
let sensor_data: FixedList<F32, 100> = FixedList()

# Process in real-time with bounded operations
for sample in sensor_stream {
    if not sensor_data.is_full() {
        sensor_data.add_last!(sample)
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
task_queue.add_last!(task)
let next = task_queue.remove_first!()
```

---

### Cache-Friendly Code

- **L1 cache**: FixedList<T, 64> for 64 pointers ≈ 512 bytes
- **Sequential access**: Better cache line utilization
- **Small working sets**: Keep hot data in cache

**Example**:

```razorforge
# Cache-friendly lookup table
let lookup: FixedDict<U8, Result, 64> = FixedDict()
```

---

### Global State (Freestanding Mode)

- **Persistent space**: Required for global resident types
- **No dynamic allocation**: Only value and resident types

**Example**:

```razorforge
# Global state in embedded system
let global_cache: FixedDict<U32, Data, 32> = FixedDict()
```

---

## Usage Examples

### Collection Initialization

Collections require explicit type parameters:

```razorforge
# Entity collections
let list = List<S32>()

# Note: Dict keys must be records in RazorForge
let dict = Dict<ValueText<64>, User>()
let sorted = SortedSet<F64>()

# Resident collections
let fixed: FixedList<S32, 16> = FixedList()
let cache: FixedDict<ValueText<32>, S32, 32> = FixedDict()

# Value collections
let buffer: ValueList<U8, 256> = [1, 2, 3]
```

---

### Range Queries with Sorted Collections

```razorforge
let scores = SortedSet<S32>()

scores.add(95)
scores.add(87)
scores.add(92)
scores.add(78)

# Get all scores between 80 and 95
let passing = scores.range(80, 95)
```

---

### Working with Text Types

```razorforge
# Dynamic text (entity)
let message = TextBuffer()
message.add_all("Hello")
message.add_all(", World!")

# Value text (record) - required for Dict keys
let tag: ValueText<16> = "HEADER"
```

---

### Dict with Record Keys

In RazorForge, Dict keys must be record types:

```razorforge
# Integer keys (records)
let users = Dict<S32, User>()
users.add(123, user)

# Text keys - use ValueText
let cache = Dict<ValueText<64>, Result>()
cache.add(ValueText("key"), result)

# Custom record keys
record UserId {
    id: S32
}

let lookup = Dict<UserId, User>()
lookup.add(UserId(123), user)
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
