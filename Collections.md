# Collections

RazorForge provides a comprehensive set of collection types organized by memory model and use case. This guide covers
all available collection types and their performance characteristics.

**Note**: Collections marked with `*` are RazorForge-only. Unmarked collections are available in both Suflae and
RazorForge.

## Table of Contents

- [Collection Categories](#collection-categories)
- [Value Types (Record)](#value-types-record)
- [Resident Types](#resident-types)
- [Entity Types (Heap-Allocated)](#entity-types-heap-allocated)
- [Performance Characteristics](#performance-characteristics)
- [Usage Examples](#usage-examples)

## Collection Categories

Collections are organized by memory model:

- **Record (Value)**: Small, immutable collections with value semantics
- **Resident**: Fixed-size collections optimized for cache-line awareness (RazorForge-only)
- **Entity**: Dynamic, heap-allocated collections that grow as needed

---

## Value Types (Record)

Value types use record semantics—they're copied by value and are immutable after creation.

###            * ValueList<T, N>

**RazorForge-only**. Fixed-size list with value semantics. Elements are copied when the list is copied.

```razorforge
let coords: ValueList<f64, 3> = [1.0, 2.0, 3.0]
let copy = coords  # Copies all elements
```

###            * ValueBitList<N>

**RazorForge-only**. Fixed-size bit array with value semantics.

```razorforge
let flags: ValueBitList<8> = ValueBitList()
# All bits copied when assigned
```

### ValueTuple<T...>

Heterogeneous fixed-size collection with value semantics. Automatically used when all tuple elements are records.
Available in both Suflae and RazorForge.

```razorforge
let point: ValueTuple<s32, s32, f64> = (10, 20, 5.5)
let x = point[0]  # 10
```

###            * Slice<T>

**RazorForge-only**. A view into a contiguous sequence of elements. Does not own the data.

```razorforge
let list = List<s32>()
let view: Slice<s32> = list.as_slice()
```

### ValueText<N>, * ValueText8<N>, * ValueText16<N>

Fixed-size text types with value semantics. Available encodings:

- `ValueText<N>`—32-bit per character (both Suflae and RazorForge)
- `ValueText8<N>`—8-bit per character (RazorForge-only)
- `ValueText16<N>`—16-bit per character (RazorForge-only)

```razorforge
let name: ValueText<32> = "Alice"
let ascii: ValueText8<32> = "Hello"
let utf16: ValueText16<32> = "World"
```

**See [Text](https://github.com/dj-lumiere/razorforge-lang/wiki/Text) for comprehensive text handling documentation.**

---

## Resident Types

**All resident types are RazorForge-only**. Resident types are fixed-capacity collections with reference semantics but
fixed size at compile time. They combine characteristics of both `record` (fixed size) and `entity` (reference
semantics, internal mutability).

**Key Characteristics**:

- **Fixed capacity** at compile time
- **Reference semantics**—assignment creates references, not copies
- **Internal mutability**—can modify even with `let` binding
- **Memory location**—Prefers `persistent` space for globals, `dynamic` space for locals
- **Requires persistent space** enabled in freestanding mode

###            * FixedList<T, N>

**RazorForge-only**. Fixed-capacity list that can grow up to N elements. Optimized for small sizes (typically ≤64
elements).

```razorforge
let buffer: FixedList<u8, 16> = FixedList()
buffer.push(42)  # O(1) - can grow up to 16 elements
buffer.push(13)
let first = buffer[0]
# buffer.push(...)  # Panics if capacity exceeded
```

###            * FixedBitList<N>

**RazorForge-only**. Fixed-size bit array with N bits. Optimized for small sizes (≤512 bits).

```razorforge
let flags: FixedBitList<64> = FixedBitList()
flags[0] = true
flags.set(5)      # Set bit 5 to true
flags.clear(10)   # Set bit 10 to false
if flags[0] { }   # Check bit value
```

###            * FixedDict<K, V, N>

**RazorForge-only**. Fixed-capacity hash map with maximum N entries. Uses open addressing with Robin Hood hashing.

```razorforge
let cache: FixedDict<ValueText<letter32, 32>, s32, 16> = FixedDict()
cache.insert(ValueText("key"), 42)
cache[ValueText("another")] = 13
let value = cache[ValueText("key")]  # 42
if cache.is_full() { }    # Check capacity
```

###            * FixedSet<T, N>

**RazorForge-only**. Fixed-capacity hash set with maximum N unique elements. Uses open addressing with Robin Hood
hashing.

```razorforge
let active: FixedSet<s32, 32> = FixedSet()
active.insert(5)
active.insert(5)  # No effect - already present
if active.contains(5) { }
```

###            * FixedDeque<T, N>

**RazorForge-only**. Fixed-capacity double-ended queue implemented as circular buffer. O(1) operations at both ends.

```razorforge
let queue: FixedDeque<Task, 64> = FixedDeque()
queue.push_front(task1)  # O(1)
queue.push_back(task2)   # O(1)
let front = queue.pop_front()  # O(1)
let back = queue.pop_back()    # O(1)
```

###            * FixedText<N>, * FixedText8<N>, * FixedText16<N>

**RazorForge-only**. Fixed-capacity text buffers with different character encodings. Can grow up to N characters.

- `FixedText<N>`—32-bit per character
- `FixedText8<N>`—8-bit per character
- `FixedText16<N>`—16-bit per character

```razorforge
let name: FixedText<64> = FixedText()
name.push_str("Hello")
name.push_str(", World!")
```

**See [Text](https://github.com/dj-lumiere/razorforge-lang/wiki/Text) for comprehensive text handling documentation.**

### Reference Semantics Example

All `resident` types have reference semantics, unlike `record` types:

```razorforge
let list1: FixedList<s32, 5> = FixedList()
list1.push(1)
list1.push(2)

let list2 = list1  # Both reference the same list!
list2.push(3)      # Modifies the shared list

write!(list1.len())  # Prints: 3 (not 2!)
```

*

*

See [RazorForge Resident and Fixed Collections](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Resident-and-Fixed-Collections)
** for detailed documentation on resident types, memory spaces, and the `ValueList<T, N>` type.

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

#### FixedList Operations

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
let count = list.len()      # Current length
let max = list.capacity()   # Always N

# Clearing
list.clear()  # Sets length to 0
```

#### FixedBitList Operations

```razorforge
let bits: FixedBitList<128> = FixedBitList()

# Setting bits
bits[10] = true
bits.set(30)    # Set to true
bits.clear(40)  # Set to false

# Queries
let count = bits.count_ones()    # Number of true bits
if bits.all() { }                # All bits true?
if bits.any() { }                # Any bit true?

# Bitwise operations
let and_result = bits1.and(bits2)
let or_result = bits1.or(bits2)
let xor_result = bits1.xor(bits2)
```

#### FixedDict Operations

**Implementation**: Uses open addressing with Robin Hood hashing for optimal cache performance and bounded probe
distances.

```razorforge
let dict: FixedDict<ValueText<letter32, 32>, s32, 32> = FixedDict()

# Inserting
dict.insert(ValueText("apple"), 42)
dict[ValueText("banana")] = 13

# Accessing
if dict.contains_key(ValueText("apple")) { }
let value = dict.get(ValueText("apple"))      # Returns Option<s32>
let value = dict[ValueText("apple")]          # Panics if not found

# Removing
dict.remove(ValueText("apple"))

# Queries
if dict.is_empty() { }
if dict.is_full() { }
let count = dict.len()
```

**Internal Structure** (conceptual):

```razorforge
resident FixedDict<K, V, N> {
    entries: FixedList<Entry<K, V>, ceil(N/0.85)>  # 85% load factor
    count: usize
    max_probe: u8
}

record Entry<K, V> {
    key: K?             # None = empty slot
    value: V
    probe_dist: u8      # Robin Hood hashing distance
}
```

#### FixedSet Operations

**Implementation**: Uses open addressing with Robin Hood hashing, similar to FixedDict.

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

#### FixedDeque Operations

**Implementation**: Circular buffer for O(1) operations at both ends.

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

### Use Cases for Fixed Collections

- **Embedded Systems**: No heap allocation, predictable memory usage
- **Real-Time Systems**: Bounded operation times, no dynamic allocation delays
- **Cache-Friendly Code**: Small sizes fit in L1 cache (32-64 KB)
- **Global State**: In freestanding mode with persistent memory space

---

## Entity Types (Heap-Allocated)

Entity types are dynamic, growable collections allocated on the heap. Available in both Suflae and RazorForge unless
marked otherwise.

### List<T>

Dynamic array (like std::vector or Vec). Grows by doubling capacity. O(1) amortized push/pop at end. Available in both
Suflae and RazorForge.

```razorforge
let items = List<s32>()
items.push(42)  # Amortized O(1)
items.push(13)
let first = items[0]
```

### BitList

Growable bit vector, heap-allocated. Automatically resizes as needed. Available in both Suflae and RazorForge.

```razorforge
let bits = BitList()
bits.push(true)
bits.push(false)
```

### Deque<T>

Double-ended queue. O(1) operations at both ends. Implemented as circular buffer. Available in both Suflae and
RazorForge.

```razorforge
let queue = Deque<Task>()
queue.push_front(task1)  # O(1)
queue.push_back(task2)   # O(1)
```

### Dict<K, V>

Hash map. O(1) average insert/lookup/delete. Uses separate chaining with SortedDict for collision chains. Available in
both Suflae and RazorForge.

```razorforge
let users = Dict<s32, User>()
users[123] = User("Alice")
if users.contains_key(123) {
    write!("User found")
}
```

**Implementation**: Uses separate chaining for collision resolution, where each bucket contains a `SortedDict` to handle
collisions efficiently with ordered traversal.

### Set<T>

Hash set for unique values. O(1) average insert/lookup/delete. Uses separate chaining with SortedSet for collision
chains. Available in both Suflae and RazorForge.

```razorforge
let unique = Set<Text>()
unique.insert("apple")
if unique.contains("apple") {
    write!("Apple is in the fruit basket!")
}
```

**Implementation**: Uses separate chaining for collision resolution, where each bucket contains a `SortedSet` to handle
collisions efficiently with ordered traversal.

### SortedDict<K, V>

B-tree map. Keys always sorted, O(log n) operations, efficient iteration in sorted order. Available in both Suflae and
RazorForge.

```razorforge
# Note: In RazorForge, Dict keys must be records
# For text keys, use ValueText<T, N> or a custom record type
let sorted_users = SortedDict<ValueText<letter32, 64>, User>()
sorted_users[ValueText("Alice")] = user1
for (name, user) in sorted_users.iter() {
    # Iterates alphabetically by name
}
```

### SortedSet<T>

B-tree set. Always sorted, O(log n) operations. Range queries efficient. Supports indexing. Available in both Suflae and
RazorForge.

```razorforge
let sorted = SortedSet<s32>()
sorted.insert(5)
sorted.insert(1)
sorted.insert(3)
let first = sorted[0]  # 1 (O(log n) access)
let range = sorted.range(1, 10)  # Get all values 1-10
```

### SortedList<T>

B-tree that allows duplicates. Maintains sort order, supports O(log n) indexing. Available in both Suflae and
RazorForge.

```razorforge
let grades = SortedList<f64>()
grades.insert(85.5)
grades.insert(85.5)  # Duplicates allowed
let median = grades[grades.len() / 2]  # O(log n) access
```

### PriorityQueue<TElement, TPriority>

Binary min-heap by default. O(log n) insert/extract-min. For task scheduling, pathfinding. Available in both Suflae and
RazorForge.

```razorforge
let tasks = PriorityQueue<Task, s32>()
tasks.push(high_priority_task, 1)
tasks.push(low_priority_task, 10)
let next = tasks.pop!()  # Gets highest priority (lowest number)
```

### Tuple<T...>

Heterogeneous fixed-size collection, entity under the hood. Used when tuple contains non-record types. Available in both
Suflae and RazorForge.

```razorforge
let mixed: Tuple<s32, Text, List<s32>> = (42, "hello", List())
let first = mixed[0]   # 42
let second = mixed[1]  # "hello"
```

### Text, * Text8, * Text16

Dynamic text types implemented as `List<letter>`. Heap-allocated, growable.

- `Text`—32-bit per character (both Suflae and RazorForge)
- `Text8`—8-bit per character (RazorForge-only)
- `Text16`—16-bit per character (RazorForge-only)

```razorforge
let message = Text("Hello, World!")
message.push_str(" More text")
```

**See [Text](https://github.com/dj-lumiere/razorforge-lang/wiki/Text) for comprehensive text handling documentation,
including encoding details, operations, and internationalization.**

---

## Performance Characteristics

### Hash-Based Collections (Dict, Set)

- **Insert**: O(1) average, O(n) worst case
- **Lookup**: O(1) average, O(n) worst case
- **Delete**: O(1) average, O(n) worst case
- **Iteration**: O(n)

### Sorted Collections (SortedDict, SortedSet, SortedList)

All sorted collections use B-tree structures:

- **Insert**: O(log n)
- **Delete**: O(log n)
- **Search**: O(log n)
- **Indexing**: O(log n)
- **Range queries**: O(log n + k) where k is result size
- **Iteration**: O(n) in sorted order

### Dynamic Arrays (List, Deque)

- **Push/Pop (end)**: O(1) amortized
- **Push/Pop (front, Deque only)**: O(1)
- **Index access**: O(1)
- **Insert/Delete middle**: O(n)

### Priority Queue

- **Push**: O(log n)
- **Pop (min)**: O(log n)
- **Peek**: O(1)

### Fixed-Size Collections (FixedList, FixedDict, etc.)

- Similar complexity to dynamic versions
- No reallocation overhead
- Better cache locality
- Fails when capacity exceeded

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

### Working with Text Types

```razorforge
# Dynamic text (entity)
let message = Text("Hello")
message.push_str(", World!")

# Fixed-size text (resident)
let buffer: FixedText<64> = "Temporary"

# Value text (record)
let tag: ValueText<16> = "HEADER"
```

---

## See Also

- [RazorForge Resident and Fixed Collections](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Resident-and-Fixed-Collections) -
  Detailed documentation on resident types
- [Memory Models](https://github.com/dj-lumiere/razorforge-lang/wiki/Memory-Models)—Understanding record, resident,
  and entity semantics
