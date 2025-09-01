# Collections

## Complete Collection Types

### Common Collections (Both Languages)
- **`BitArray<N>`**: Fixed-size bit array (indexable with [])
- **`BitList`**: Dynamic bit list (indexable with [])
- **`Array<T, N>`**: Fixed-size array
- **`List<T>`**: Dynamic array
- **`Deque<T>`**: Double-ended queue
- **`Set<T>`**: Hash set
- **`Dict<K, V>`**: Hash map
- **`SortedSet<T>`**: B-tree set (O(log n) indexing)
- **`SortedList<T>`**: B-tree list (O(log n) access)
- **`SortedDict<K, V>`**: B-tree map (O(log n) operations)
- **`PriorityQueue<T>`**: Heap-based priority queue
- **`LinkedList<T>`**: Doubly-linked list
- **`Tuple`**: Indexable with [0], [1], [2], etc.

### Memory-Specific Collections (RazorForge)
- **`StackSlice<T, N>`**: Stack-allocated fixed-size slice
- **`HeapSlice<T>`**: Heap-allocated dynamic slice
- **`TinyArray<T>`**: Small stack-allocated array optimized for cache

### Cake Specific
- **`AnyList`**: List that can hold mixed types
- **`AnyArray<N>`**: Fixed-size array for mixed types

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
**Cake**:
```cake
let numbers = List<Integer>()
numbers.push(42)
numbers.push(13)

let first = numbers[0]
```

**RazorForge**:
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
- Insert: O(log n)
- Delete: O(log n)
- Search: O(log n)
- **Indexing**: O(log n) - can access by index efficiently

### Collection Initialization

Collections are initialized using constructors with type specification:
```razorforge
let list = List<i32>()
let dict = Dict<Text, i32>()
let sorted = SortedSet<Text>()
```