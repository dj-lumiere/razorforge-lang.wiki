# Collections

## Complete Collection Types

### Common Collections (Both Languages)

#### Bit Collections

**`BitArray<N>`**: Fixed-size array of bits, heap-allocated. Perfect for flags, permissions, or compact boolean storage. `N` is compile-time size.
```razorforge
let flags: BitArray<32> = BitArray()
flags[0] = true  # Set first bit
flags[31] = false # Clear last bit
```

**`BitList`**: Growable bit vector, heap-allocated. Automatically resizes as needed.
```razorforge
let bits = BitList()
bits.push(true)
bits.push(false)
```

#### Contiguous Collections

**`Array<T, N>`**: Fixed-size array, heap-allocated. Size N known at compile-time. Zero-overhead indexing.
```razorforge
let matrix: Array<f64, 100> = Array()  # 100 f64s on heap
```

**`List<T>`**: Dynamic array (like std::vector or Vec). Grows by doubling capacity. O(1) push/pop at end.
```razorforge
let items = List<i32>()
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
unique.insert(''apple'')
if unique.contains(''apple'') {
    write!(''Apple is in the fruit basket!'')
}
```

**`Dict<K, V>`**: Hash map. O(1) average operations. Handles collisions with chaining or open addressing.
```razorforge
let users = Dict<i32, User>()
users[123] = User(''Alice'')
```

#### Sorted Collections (B-tree based)

**`SortedSet<T>`**: B-tree set. Always sorted, O(log n) operations. Range queries efficient.
```razorforge
let sorted = SortedSet<i32>()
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

**`LinkedList<T>`**: Doubly-linked for O(1) insertion/removal at any position with iterator. Poor cache locality.
```razorforge
let list = LinkedList<Node>()
let iter = list.find(target)
list.insert_after(iter, new_node)  # O(1)
```

**`Tuple`**: Heterogeneous fixed-size collection, struct under the hood.
```razorforge
let t: Tuple<i32, Text, f64> = (42, ''hello'', 3.14)
let first = t[0]   # 42
let second = t[1]  # ''hello''
```

### Memory-Specific Collections (RazorForge)

**`StackSlice<T, N>`**: Views into stack memory. No allocation, just pointer + length. For temporary work.
```razorforge
let buffer: StackSlice<u8, 256> = StackSlice()  # 256 bytes on stack
```

**`HeapSlice<T>`**: Views into heap memory. Owns the allocation, resizable.
```razorforge
let large = HeapSlice<f64>(10000)  # Heap allocated
```

**`TinyBitArray<N>`**: Stack-allocated bit array, optimized for small sizes (≤512 bits). Struct type with copy-on-assign semantics. Cache-line aware.
```razorforge
let flags: TinyBitArray<64> = TinyBitArray()  # 8 bytes on stack
flags[0] = true
let copy = flags  # Copies entire bit array (struct copy)
```

**`TinyArray<T, N>`**: Optimized for small sizes (≤64 elements typically). Stack allocated, cache-line aware. Struct type with copy-on-assign semantics.
```razorforge
let coords: TinyArray<f64, 3> = [1.0, 2.0, 3.0]  # Fits in cache line
let copy = coords  # Copies entire array (struct copy)
```

### Cake Specific

**`AnyList`**: Heterogeneous dynamic list using type erasure. Each element boxed with type info.
```cake
let mixed = AnyList()
mixed.push(42)
mixed.push(''hello'')
mixed.push(User(''Alice''))
```

**`AnyArray<N>`**: Fixed-size heterogeneous array. Type info stored per element.
```cake
let data: AnyArray<3> = [42, ''hello'', 3.14]
```

## Usage Examples

### Stack-Allocated Collections (RazorForge)

```razorforge
# Stack-allocated slice - no heap allocation
let stack_data = StackSlice<i32, 100>()
stack_data[0] = 42
stack_data[99] = 100

# Tiny array for small data
let tiny = TinyArray<f32>([1.0, 2.0, 3.0])
let first = tiny[0]
```

### Heap-Allocated Slice (RazorForge)

```razorforge
# Dynamic heap slice
let heap_data = HeapSlice<i32>(1000)
heap_data[0] = 42
# Automatically freed when out of scope
```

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
let numbers = List<i32>()
numbers.push(42)
numbers.push(13)

let first = numbers[0]
```

### SortedSet with Indexing

```razorforge
let sorted = SortedSet<i32>()
sorted.insert(5)
sorted.insert(1)
sorted.insert(3)

let first = sorted[0]  # 1 - O(log n) access
let second = sorted[1] # 3 - O(log n) access
```

### Tuple Indexing

```razorforge
let data = (42, ''hello'', 3.14)
let first = data[0]   # 42
let second = data[1]  # ''hello''
let third = data[2]   # 3.14
```

```cake
let data = (42, ''hello'', 3.14)
let first = data[0]   # 42
let second = data[1]  # ''hello''
let third = data[2]   # 3.14
```

### BitArray/BitList Indexing

```cake
let flags = BitArray<8>()
flags[0] = true
flags[7] = false

if flags[0]:
    write(''First flag is set'')
```

### Cake - AnyList

Can hold mixed types since everything inherits from CakeObject:
```cake
let mixed = AnyList()
mixed.push(42)
mixed.push(''Hello'')
mixed.push(Person(''Alice''))

for item in mixed:
    when item:
        is Integer i => write(''Number: {i}''),
        is Text t => write(''String: {t}''),
        is Person p => write(''Person: {p.name}''),
        else => write(''Unknown'')
```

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
let list = List<i32>()
let dict = Dict<Text, i32>()
let sorted = SortedSet<Text>()
```