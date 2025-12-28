# RazorForge danger! Blocks

## Overview

`danger!` blocks disable all safety checks for low-level operations. Use with extreme caution.

## What's Disabled in danger!

### No Bounds Checking

```razorforge
danger! {
    let array = [1, 2, 3]
    let x = array[10]  # No crash, returns garbage
    let y = array[^5]  # No crash, returns garbage
}
```

### No None Checks

```razorforge
danger! {
    let ptr: cptr<s32> = cnullptr
    let value = ptr.reveal_as<s32>()  # No check, undefined behavior
}
```

### No Arithmetic Checks

```razorforge
danger! {
    let x: u8 = 255
    let y = x + 1     # Wraps to 0, no crash
    let z = 5 // 0     # Undefined behavior, no crash
}
```

### Raw Memory Access with Snatched<T>

```razorforge
danger! {
    let node = Node(value: 42)
    let ptr = node.snatch!()           # Get Snatched<Node> pointer

    # Direct address access
    let addr = ptr.address             # Direct field access

    # Type-safe operations
    let value = ptr.read()             # Read Node
    ptr.write(new_node)                # Write Node
    ptr.volatile_read()                # Volatile read
    ptr.volatile_write(new_node)       # Volatile write

    # Type punning
    let bits = ptr.reveal_as<u64>()    # Read as different type
    let int_ptr = ptr.obtain_as<u32>() # Cast pointer type

    # Memory management
    ptr.invalidate!()                  # Free memory
}
```

## Core Unsafe Type: Snatched<T>

`Snatched<T>` is the fundamental unsafe pointer type in RazorForge. It bypasses all safety guarantees.

### Snatched<T> is a Record

`Snatched<T>` is defined as a **record** (value type):

```razorforge
record Snatched<T> {
    address: uaddr
}
```

**Why a record?**

- **Fixed size**: Just wraps a single `uaddr` (one machine word)
- **Copy semantics**: Multiple pointers to the same memory is normal
- **No lifecycle**: The pointer itself doesn't own memory
- **Value type**: Pass by value, like `*T` in C/Rust

### Records Can Contain Snatched<T>

Records can have `Snatched<T>` fields. **Storing a pointer is safe—using it requires `danger!`**:

```razorforge
record DMADescriptor {
    source: Snatched<u8>
    dest: Snatched<u8>
    length: u32
}

record LinkedListNode<T> {
    data: T
    next: Snatched<LinkedListNode<T>>
}

# Creating requires danger! (because snatch! does)
danger! {
    let desc = DMADescriptor(
        source: buffer.snatch!(),
        dest: Snatched<u8>(address: 0x4000_0000_uaddr),
        length: 256
    )
}

# Storing/copying the record is safe (just copying addresses)
let desc2 = desc  # ✅ OK - copying a record with pointer fields

# Using the pointer requires danger!
danger! {
    let byte = desc.source.read()  # ✅ read() requires danger!
    desc.dest.write(byte)          # ✅ write() requires danger!
}
```

**Safety model:**

| Operation                    | Requires danger! | Reason                              |
|------------------------------|------------------|-------------------------------------|
| `snatch!()`                  | ✅ Yes            | Creates pointer, bypasses ownership |
| `Snatched<T>(address: ...)`  | ✅ Yes            | Creates pointer from raw address    |
| Storing in record field      | ❌ No             | Just storing an address (bytes)     |
| Copying record with Snatched | ❌ No             | Just copying addresses              |
| `.read()`, `.write()`        | ✅ Yes            | Dereferences pointer                |
| `.invalidate!()`             | ✅ Yes            | Frees memory                        |

This is similar to Rust where structs can contain `*const T`/`*mut T`, but dereferencing requires `unsafe`.

### Creating Snatched Pointers

```razorforge
danger! {
    let obj = Node(value: 42)
    let ptr = obj.snatch!()            # Create from any object

    # Direct address field
    let addr: uaddr = ptr.address    # Public field access

    # Create from raw address
    let raw_ptr = Snatched<Node>(address: 0xDEADBEEF_uaddr)

    # Create none pointer
    let none_ptr = snatched_none<Node>()

    # Check if none
    when ptr.is_none() {
        true => show("Pointer is none")
        false => show("Valid pointer")
    }
}
```

### Memory Operations

All memory operations are **methods on `Snatched<T>`**:

```razorforge
danger! {
    let obj = Node(value: 42)
    let ptr = obj.snatch!()

    # Type-safe read/write (uses T from Snatched<T>)
    let value: Node = ptr.read()       # *(Node*)ptr.address
    ptr.write(new_node)                # *(Node*)ptr.address = new_node

    # Volatile operations
    let vol_val = ptr.volatile_read()  # *(volatile Node*)ptr.address
    ptr.volatile_write(new_node)       # *(volatile Node*)ptr.address = new_node

    # Free memory
    ptr.invalidate!()                  # free(ptr.address)
}
```

### Type Punning

Type punning is done via **methods on any type**:

```razorforge
danger! {
    # reveal_as<U>() - Works on ANY type
    let int_val: s32 = 42
    let bits = int_val.reveal_as<u32>()         # Read int as uint bits

    let float_val: f32 = 3.14
    let float_bits = float_val.reveal_as<u32>() # IEEE-754 bits

    # On Snatched<T>:
    let ptr = node.snatch!()
    let raw_bytes = ptr.reveal_as<u64>()        # Read Node as u64

    # obtain_as<U>() - Cast Snatched pointer type
    let node_ptr = node.snatch!()               # Snatched<Node>
    let byte_ptr = node_ptr.obtain_as<u8>()     # Snatched<u8>

    # Now can read as bytes
    let first_byte = byte_ptr.read()            # Read u8
}
```

### Pointer Arithmetic

```razorforge
danger! {
    let array = [1, 2, 3, 4, 5]
    let ptr = array.snatch!()

    # Offset by bytes
    let next_ptr = ptr.offset(4_bytes)         # Move 4 bytes forward
    let val = next_ptr.read()                  # Read from offset

    # Compare pointers
    when {
        ptr == next_ptr => show("Same address")
        else => show("Different address")
    }
}
```

## Memory Management Operations

### Creating Unsafe Pointers with snatch!

`snatch!()` creates a `Snatched<T>` pointer from **any value** - entities, residents, records, primitives, or wrapper
types.

```razorforge
danger! {
    # From entities
    let node = Node(value: 42)
    let ptr = node.snatch!()       # Snatched<Node>

    # From records (value types)
    let point = Point { x: 1.0, y: 2.0 }
    let point_ptr = point.snatch!()  # Snatched<Point>

    # From primitives
    let x: s32 = 42
    let x_ptr = x.snatch!()        # Snatched<s32>

    # From wrapper types - bypasses reference counting!
    let shared = node.share()      # RC = 1
    let shared2 = shared            # RC = 2

    let wrapped_ptr = shared.snatch!()  # Snatched<Shared<Node, Mutex>>
    # WARNING: shared and shared2 are now dangling!
    # snatch!() ignores RC/Arc counts completely

    # From multi-threaded wrappers
    let sync = data.share()        # Arc = 2 (across threads)
    let forced_ptr = sync.snatch!()  # Snatched<Shared<Data, Mutex>>
    # WARNING: All Arc references now dangling!
}
```

**Important:** `snatch!()` works on ALL types and completely bypasses memory safety. It doesn't check reference counts,
doesn't respect ownership rules, and will leave other references dangling. Use with extreme caution!

## Object Hacking in danger!

```razorforge
import runtime/objecthacker

danger! {
    let obj = MyClass()

    # Hack private fields
    objecthacker.hack_object(obj, "private_field", 42)

    # Get/set vtable
    let vtable = objecthacker.get_vtable(obj)
    objecthacker.set_vtable(obj, custom_vtable)

    # Find field offset
    let offset = objecthacker.find_field_by_name(obj, "field")
}
```

## Universal Type Punning: reveal_as<U>()

`reveal_as<U>()` is available on **ALL types** in `danger!` blocks:

```razorforge
danger! {
    # On primitives
    let x: s32 = -1
    let unsigned = x.reveal_as<u32>()       # 0xFFFFFFFF

    # On structs
    let point = Point { x: 1.0, y: 2.0 }
    let bytes = point.reveal_as<FixedList<u8, 16>>() # Raw bytes

    # On entities
    let node = Node(value: 42)
    let raw = node.reveal_as<RawNode>()     # Unsafe cast

    # On wrapper types
    let shared = node.share()
    let rc_data = shared.reveal_as<RCBlock>() # View RC internals

    # On pointers
    let ptr = node.snatch!()
    let addr_bits = ptr.reveal_as<u64>()   # Pointer as integer
}
```

## Common danger! Patterns

### Direct Hardware Access

```razorforge
danger! {
    # Memory-mapped I/O
    preset GPIO_BASE: uaddr = 0x40020000_uaddr
    let gpio_ptr = Snatched<u32>(address: GPIO_BASE + 0x14_uaddr)
    gpio_ptr.volatile_write(0xFF_u32)  # Set GPIO pins

    # DMA setup
    preset DMA_CONTROL: uaddr = 0x40026000_uaddr
    preset DMA_SRC: uaddr = 0x20000000_uaddr
    let dma_ptr = Snatched<uaddr>(address: DMA_CONTROL)
    dma_ptr.write(DMA_SRC)
}
```

### Custom Memory Allocator

```razorforge
danger! {
    # Manual memory management
    let raw_mem = DynamicSlice(1024b)
    let ptr = raw_mem.snatch!()
    let header = ptr.obtain_as<AllocHeader>()

    header.write(AllocHeader(
        size: 1024,
        next: none
    ))

    # Use memory...

    # Manual free
    ptr.invalidate!()
}
```

### FFI Interop

```razorforge
danger! {
    # Call C function with raw pointers
    let buffer = DynamicSlice(256b)
    let ptr = buffer.snatch!()
    let c_str = ptr.obtain_as<s8>()

    # Call external C function
    imported("C") routine c_function(ptr: Snatched<s8>, len: s32) -> s32
    let result = c_function(c_str, 256)

    # Interpret result
    let data = result.reveal_as<MyStruct>()
}
```

## Bypassing Memory Model Safety

```razorforge
danger! {
    # Mix reference groups (normally forbidden)
    let data = Node()
    let shared = data.share()        # Group 2: Single-threaded RC
    let shared2 = shared.share<Mutex>()     # ERROR in safe code: mixing groups, OK in danger!

    # Create multiple RC references from owned (normally forbidden)
    let r1 = data.share()
    let r2 = data.share()           # ERROR in safe code: data already moved, OK in danger!

    # Access dead references
    let obj = Node()
    let value = obj.value             # Accessing deadref (0xDEADBEEF)
}
```

## Safety Guidelines

1. **Use sparingly**—danger! blocks should be rare and well-documented
2. **Minimize scope**—Keep danger! blocks as small as possible
3. **Document assumptions**—Clearly state why safety checks can be bypassed
4. **Test thoroughly**—Undefined behavior may vary across platforms
5. **Consider alternatives**—Often there's a safe way to achieve the same goal
6. **Use Snatched<T>**—Prefer typed pointers over raw `uaddr` addresses

## Comparison with Other Languages

| Operation           | RazorForge danger!          | Rust unsafe         | C/C++        |
|---------------------|-----------------------------|---------------------|--------------|
| Bounds checking     | Disabled                    | Disabled            | Never had it |
| None checks         | Disabled                    | Disabled            | Manual       |
| Type punning        | `reveal_as<U>()`            | Transmute           | Cast         |
| Raw pointers        | `Snatched<T>`               | `*const T`/`*mut T` | `T*`         |
| Pointer operations  | Methods on `Snatched<T>`    | Unsafe functions    | Operators    |
| Memory operations   | `ptr.read()`, `ptr.write()` | `ptr::read/write`   | `*ptr`       |
| Arithmetic overflow | Wraps                       | Wraps               | UB           |

## API Summary

### Universal Operations (on any type T):

```razorforge
T.snatch!() -> Snatched<T>        # Create unsafe pointer
T.reveal_as<U>() -> U             # Type-pun read (any type)
```

### Snatched<T> Properties:

```razorforge
.address: uaddr                 # Direct address access (public field)
```

### Snatched<T> Methods:

```razorforge
.read() -> T                      # Type-safe read
.write(value: T)                  # Type-safe write
.volatile_read() -> T             # Volatile read
.volatile_write(value: T)         # Volatile write
.invalidate!()                    # Free memory
.reveal_as<U>() -> U              # Type-pun read
.obtain_as<U>() -> Snatched<U>    # Cast pointer type
.offset(bytes: MemorySize) -> Snatched<T>  # Pointer arithmetic
.ptr_eq(you: Snatched<T>) -> bool        # Compare addresses
.is_none() -> bool                # Check if none
```

### Snatched<T> Constructors:

```razorforge
Snatched<T>(address: uaddr)     # Create from raw address
snatched_none<T>()                # Create none pointer
```

## Warning

Code in `danger!` blocks can:

- Cause segmentation faults
- Corrupt memory
- Lead to security vulnerabilities
- Produce non-deterministic behavior
- Break memory model guarantees
- Leave dangling references

Only use when you fully understand the consequences and have no safe alternative.
