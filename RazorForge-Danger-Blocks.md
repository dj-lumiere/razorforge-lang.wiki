# RazorForge danger! Blocks

## Overview

`danger!` blocks disable all safety checks for low-level operations. Use with extreme caution.

## What's Disabled in danger!

### No Bounds Checking

```razorforge
danger! {
    let array = [1, 2, 3]
    let x = array[10]  # No crash, returns garbage
    let y = array[-5]  # No crash, returns garbage
}
```

### No Null Checks

```razorforge
danger! {
    let ptr: cptr<i32> = cnull
    let value = reveal_as<i32>(ptr)  # No check, undefined behavior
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
    write_as<i32>(addr, 999)  # Write to arbitrary address
    
    # Type punning
    let float: f32 = 3.14
    let ptr = obtain_as<u32>(float)
    let bits = reveal_as<u32>(ptr)
    
    # Manual allocation
    using get_heap(100b) as ptr {
        # Use memory
    }
}
```

## Object Hacking in danger!

```razorforge
import runtime/objecthacker

danger! {
    let obj = MyClass()
    
    # Hack private fields
    objecthacker.hack_object(obj, ''private_field'', 42)
    
    # Get/set vtable
    let vtable = objecthacker.get_vtable(obj)
    objecthacker.set_vtable(obj, custom_vtable)
    
    # Find field offset
    let offset = objecthacker.find_field_by_name(obj, ''field'')
}
```