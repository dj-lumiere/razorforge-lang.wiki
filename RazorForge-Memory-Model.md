# RazorForge Memory Model

## Core Concept
RazorForge uses explicit memory operations with past-tense wrapper types to make memory semantics clear.

## Memory Operations

### Basic Operations
```razorforge
steal!(x)     # Take ownership for return/move
hijack!(x)    # Take rewritable exclusive reference  
share!(x)     # Create shared reference (RC)
track!(x)     # Create weak reference
refer!(x)     # Create temporary read-only reference
copy!(x)      # Explicit copy
```

### Method Chaining for Conversions
Single-argument methods can be chained:
```razorforge
let data = List<i32>()
let shared = data.share!()  # Convert to Shared<List<i32>>
let text = ''42''
let num = text.i32()        # Parse to i32
```

Multi-argument methods with `forward` parameter:
```razorforge
func i32(forward a: Text, base: i32) -> i32 {
    # Parse with base
}

let hex = ''FF''.i32(16)  # ''FF'' goes first due to 'forward'
```

### Wrapper Types (Past Tense)
```razorforge
Stolen<T>     # "I have stolen this" - owned for transfer
Hijacked<T>   # "I have hijacked this" - rewritable exclusive ref
Shared<T>     # "I have shared this" - reference counted
Tracked<T>    # "I have tracked this" - weak reference
Referred<T>   # "I have referred to this" - read-only reference
```

## Memory Rules

### refer! - Read-Only Reference
```razorforge
let data = List<i32>()
data.push(1)
data.push(2)

let readonly = refer!(data)  # Can read but not modify
let first = readonly[0]      # OK: reading
# readonly.push(3)           # ERROR: cannot modify through Referred
```

### hijack! - Rewritable Exclusive Reference
```razorforge
let data = List<i32>()
let exclusive = hijack!(data)  # Rewritable exclusive reference
exclusive.push(42)             # OK: can modify
# data.push(1)                 # ERROR: data inaccessible while hijacked
```

### Automatic Memory Operations

#### Automatic Referred for Class Arguments
```razorforge
class Document {
    title: Text
}

func process(doc: Document) {  # Automatically Referred<Document>
    write(doc.title)           # Can read
    # doc.title = ''New''       # ERROR: cannot modify Referred
}

let doc = Document(''Title'')
process(doc)  # Automatic refer!
```

#### Automatic Stolen for Returns
```razorforge
func create_data() -> List<i32> {  # Automatically Stolen<List<i32>>
    let data = List<i32>()
    return data  # Automatic steal!
}

let my_data = create_data()  # Receives ownership
```

## Memory Allocation with using

### Heap Allocation
```razorforge
using get_heap(100b) as ptr {
    # Use allocated memory
    write_as<i32>(ptr, 42)
    let value = read_as<i32>(ptr)
}  # Automatically freed

# With memory size literals
using get_heap(8kib) as buffer {
    # 8 KiB allocated
}
```

### Stack Allocation
```razorforge
using get_stack(256b) as ptr {
    # Stack memory
}  # Automatically cleaned
```

### Memory Size Literals
```razorforge
let size1 = 100b    # 100 bytes
let size2 = 8kib    # 8 kibibytes
let size3 = 100mb   # 100 megabytes
let size4 = 2gib    # 2 gibibytes
```

## Memory Operation Matrix

| From ↓ To → | steal! | hijack! | share! | track! | refer! |
|-------------|--------|---------|--------|--------|--------|
| Owned | ✅ Transfer | ✅ Exclusive rewritable | ✅ Wraps in RC | ❌ Need Shared first | ✅ Read-only |
| Stolen | ❌ Already moved | ❌ | ❌ | ❌ | ❌ |
| Hijacked | ❌ | ❌ In use | ❌ | ❌ | ❌ |
| Shared | ❌ | ❌ Can't exclusive | ✅ Inc RC | ✅ Creates weak | ✅ Read-only |
| Referred | ❌ | ❌ | ❌ | ❌ | ✅ Can chain |