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

### No Null Checks

```razorforge
danger! {
    let ptr: cptr<s32> = cnull
    let value = reveal_as<s32>(ptr)  # No check, undefined behavior
}
```

### No Arithmetic Checks

```razorforge
danger! {
    let x: u8 = 255
    let y = x + 1     # Wraps to 0, no crash
    let z = 5 / 0     # Undefined behavior, no crash
}
```

### Raw Memory Access

```razorforge
danger! {
    # Direct memory manipulation
    let addr = 0xDEADBEEF
    write_as<s32>(addr, 999)  # Write to arbitrary address
    
    # Type punning
    let float: f32 = 3.14
    let ptr = obtain_as<u32>(float)
    let bits = reveal_as<u32>(ptr)
    
    # Manual allocation
    using get_heap!(100b) as ptr {
        # Use memory
    }
}
```

## Memory Management Operations

### Force Ownership with snatch!

```razorforge
danger! {
    # Force ownership regardless of reference counts
    let shared = node.share!()      # RC = 1
    let shared2 = shared            # RC = 2
    
    let owned = shared.snatch!()     # Forces ownership, ignores RC
    # WARNING: shared and shared2 are now dangling!
    
    # Also works with sync references
    let sync = data.sync_share!()   # Arc = 2 (across threads)
    let forced = sync.snatch!()      # Forces ownership, ignores Arc
}
```

Unlike `steal!()` which safely checks reference counts, `snatch!()` forcibly takes ownership regardless of other
references. This will leave all other references dangling and cause undefined behavior if they're accessed.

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

## Memory Operations

### Reading and Writing Memory

```razorforge
danger! {
    # Read from address
    let value = read_as<s32>(address)           # *(s32*)addr
    let vol = volatile_read<s32>(address)       # *(volatile s32*)addr
    
    # Write to address  
    write_as<s32>(address, 42)                  # *(s32*)addr = 42
    volatile_write<s32>(address, 42)            # *(volatile s32*)addr = 42
    
    # Invalidate memory
    invalidate!(addr_of(value))                        # Force invalidate, free(&value)
}
```

### Type Punning

```razorforge
danger! {
    # Get address of object as different pointer type
    let int_val: s32 = 42
    let ptr = obtain_as<u32>(int_val)           # (u32*)&int_val
    
    # Dereference pointer as different type
    let float_ptr: cptr<f32> = get_some_ptr()
    let as_int = reveal_as<s32>(float_ptr)      # *(s32*)float_ptr
}
```

### Getting Addresses

```razorforge
danger! {
    let obj = MyStruct { x: 10, y: 20 }
    let address = addr_of(obj)                  # &obj as sysuint
}
```

### Invalidate Address & Object

```razorforge
danger! {
    invalidate!(address: sysuint)               # deallocate memory in address
}
```

## Bypassing Memory Model Safety

```razorforge
danger! {
    # Mix reference groups (normally forbidden)
    let data = Node()
    let retained = data.retain!()     # Group 2: Single-threaded RC
    let shared = retained.share!()    # ERROR in safe code: mixing groups, OK in danger!

    # Create multiple RC references from owned (normally forbidden)
    let r1 = data.retain!()
    let r2 = data.retain!()           # ERROR in safe code: data already moved, OK in danger!
    
    # Access dead references
    let obj = Node()
    let stolen = obj.steal!()
    let value = obj.value             # Accessing deadref (0xDEADBEEF)
}
```

## Common danger! Patterns

### Direct Hardware Access

```razorforge
danger! {
    # Memory-mapped I/O
    const GPIO_BASE: sysuint = 0x40020000
    volatile_write<u32>(GPIO_BASE + 0x14, 0xFF)  # Set GPIO pins
    
    # DMA setup
    const DMA_SRC: sysuint = 0x20000000
    const DMA_DST: sysuint = 0x20001000
    write_as<sysuint>(DMA_CONTROL, DMA_SRC)
}
```

### Custom Memory Allocator

```razorforge
danger! {
    # Manual memory management
    let raw_mem = get_heap(1024b)
    let header = obtain_as<AllocHeader>(raw_mem)
    header.size = 1024
    header.next = cnull
    
    # Use memory...
    
    # Manual free
    invalidate(raw_mem)
}
```

### FFI Interop

```razorforge
danger! {
    # Call C function with raw pointers
    let buffer = get_heap(256b)
    let c_str = obtain_as<s8>(buffer)
    
    # Call external C function
    let result = c_function(c_str, 256)
    
    # Interpret result
    let data = reveal_as<MyStruct>(result)
}
```

## Safety Guidelines

1. **Use sparingly**—danger! blocks should be rare and well-documented
2. **Minimize scope**—Keep danger! blocks as small as possible
3. **Document assumptions**—Clearly state why safety checks can be bypassed
4. **Test thoroughly**—Undefined behavior may vary across platforms
5. **Consider alternatives**—Often there's a safe way to achieve the same goal

## Comparison with Other Languages

| Operation           | RazorForge danger!      | Rust unsafe         | C/C++        |
|---------------------|-------------------------|---------------------|--------------|
| Bounds checking     | Disabled                | Disabled            | Never had it |
| Null checks         | Disabled                | Disabled            | Manual       |
| Type punning        | `obtain_as`/`reveal_as` | Transmute           | Cast         |
| Force ownership     | `seize()`               | Not possible        | N/A          |
| Raw pointers        | `cptr<T>`               | `*const T`/`*mut T` | `T*`         |
| Arithmetic overflow | Wraps                   | Wraps               | UB           |

## Warning

Code in `danger!` blocks can:

- Cause segmentation faults
- Corrupt memory
- Lead to security vulnerabilities
- Produce non-deterministic behavior
- Break memory model guarantees
- Leave dangling references

Only use when you fully understand the consequences and have no safe alternative.
