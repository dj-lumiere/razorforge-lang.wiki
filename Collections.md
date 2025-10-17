# Collections

## Complete Collection Types

### Common Collections (Both Languages)

#### Bit Collections

**`BitList`**: Growable bit vector, heap-allocated. Automatically resizes as needed.

```razorforge
let bits = BitList()
bits.push(true)
bits.push(false)
```

#### Contiguous Collections

**`List<T>`**: Dynamic array (like std::vector or Vec). Grows by doubling capacity. O(1) push/pop at end.

```razorforge
let items = List<s32>()
items.push(42)  # Amortized O(1)
```

**`Deque<T>`**: Double-ended queue. O(1) operations at both ends. Implemented as circular buffer.

```razorforge
let queue = Deque<Task>()
queue.push_front(task1)  # O(1)
queue.push_back(task2)   # O(1)
```

#### Hash-based Collections

**`Set<T>`**: Hash set for unique values. O(1) average insert/lookup/delete.

```razorforge
let unique = Set<Text>()
unique.insert("apple")
if unique.contains("apple") {
    write!("Apple is in the fruit basket!")
}
```

**`Dict<K, V>`**: Hash map. O(1) average operations. Handles collisions with chaining or open addressing.

```razorforge
let users = Dict<s32, User>()
users[123] = User("Alice")
```

#### Sorted Collections (B-tree based)

**`SortedSet<T>`**: B-tree set. Always sorted, O(log n) operations. Range queries efficient.

```razorforge
let sorted = SortedSet<s32>()
sorted.insert(5)  # O(log n)
let range = sorted.range(1, 10)  # Get all 1-10
```

**`SortedList<T>`**: B-tree that allows duplicates. Maintains sort order, supports O(log n) indexing.

```razorforge
let grades = SortedList<f64>()
grades.insert(85.5)  # Can have multiple 85.5s
let median = grades[grades.len() / 2]  # O(log n) access
```

**`SortedDict<K, V>`**: B-tree map. Keys always sorted, O(log n) operations, efficient iteration in order.

```razorforge
let sorted_users = SortedDict<Text, User>()
for (name, user) in sorted_users.iter() {
    # Iterates alphabetically by name
}
```

#### Specialized Collections

**`PriorityQueue<T>`**: Binary min-heap by default. O(log n) insert/extract-min. For task scheduling, pathfinding.

```razorforge
let tasks = PriorityQueue<Task>()
tasks.push(high_priority_task)
let next = tasks.pop!()  # Gets highest priority
```

**`Tuple`**: Heterogeneous fixed-size collection, entity under the hood.

```razorforge
let t: Tuple<s32, Text, f64> = (42, "hello", 3.14)
let first = t[0]   # 42
let second = t[1]  # "hello"
```

### Memory-Specific Collections

**`FixedBitList<N>`**: **Razorforge Only**. Fixed size bit array, optimized for small sizes (≤512 bits). Resident type, 
cache-line 
aware.

```razorforge
let flags: FixedBitList<64> = FixedBitList()  # 8 bytes on stack
flags[0] = true
let copy = flags  # Copies entire bit array
```

**`FixedList<T, N>`**: **Razorforge Only**. Optimized for small sizes (≤64 elements typically). Resident type,
cache-line
aware.

```razorforge
let coords: FixedList<f64, 3> = [1.0, 2.0, 3.0]  # Fits in cache line
let copy = coords  # Copies entire array
```

**`ValueTuple`**: Heterogeneous fixed-size collection, record under the hood.

```razorforge
let t: ValueTuple<s32, u32, f64> = (42, 69, 3.14)
let first = t[0]   # 42
let second = t[1]  # 69
```

**`Chunk<T, N>`**: **Razorforge Only**. Homogeneous fixed-size array with **immutable elements**. Record type (value semantics). Once created, elements cannot be modified - all values must be provided at construction time. Thread-safe for sharing. Ideal for variant payloads, network packets, and mathematical vectors.

```razorforge
let buffer: Chunk<u8, 256> = Chunk()  # Zero-initialized, immutable
let vector = Chunk<f32, 3>(1.0, 2.0, 3.0)  # Immutable after creation
# buffer[0] = 42  # ERROR: Cannot mutate Chunk
```

**See Also**: [RazorForge Resident and Fixed Collections](RazorForge-Resident-and-Fixed-Collections.md#chunk-fixed-size-arrays) for complete documentation.

### List (Must specify type)

**Cake:**

```cake
let numbers = List<Integer>()
numbers.push(42)
numbers.push(13)

let first = numbers[0]
```

**RazorForge:**

```razorforge
let numbers = List<s32>()
numbers.push(42)
numbers.push(13)

let first = numbers[0]
```

### SortedSet with Indexing

```razorforge
let sorted = SortedSet<s32>()
sorted.insert(5)
sorted.insert(1)
sorted.insert(3)

let first = sorted[0]  # 1 - O(log n) access
let second = sorted[1] # 3 - O(log n) access
```

### Tuple Indexing

```razorforge
let data = (42, "hello", 3.14)
let first = data[0]   # 42
let second = data[1]  # "hello"
let third = data[2]   # 3.14
```

```cake
let data = (42, "hello", 3.14)
let first = data[0]   # 42
let second = data[1]  # "hello"
let third = data[2]   # 3.14
```

### BitArray/BitList Indexing

```cake
let flags = BitArray<8>()
flags[0] = true
flags[7] = false

if flags[0]:
    display("First flag is set")
```

### Tuple vs ValueTuple

If all the elements in the tuple is record, compiler automatically chooses ValueTuple.
Otherwise, Tuple is used.

## Performance Characteristics

### Sorted Collections

All sorted collections (SortedSet, SortedList, SortedDict) use the same B-tree structure:

- **Insert**: O(log n)
- **Delete**: O(log n)
- **Search**: O(log n)
- **Indexing**: O(log n)—can access by index efficiently

### Collection Initialization

Collections are initialized using constructors with type specification:

```razorforge
let list = List<s32>()
let dict = Dict<Text, s32>()
let sorted = SortedSet<Text>()
```
