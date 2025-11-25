# RazorForge Code Style Guide

## Comments

Use `#` for comments:

```razorforge
# This is a comment
let x = 42  # Inline comment
```

## Naming Conventions

### Variables and Functions

Use snake_case:

```razorforge
let user_name = "Alice"
let total_count = 42

recipe calculate_total(items: List<Item>) -> s32 {
    # Calculate sum
}
```

### Types and Records

Use PascalCase:

```razorforge
record UserAccount {
    user_id: s64,
    created_at: DateTime
}

entity DocumentManager {
    # Entity implementation
}
```

### Constants

Use SCREAMING_SNAKE_CASE:

```razorforge
preset MAX_CONNECTIONS = 100
preset DEFAULT_TIMEOUT = 30s  # Duration literal
```

### Function Suffixes

Use `!` for operations that can crash:

```razorforge
list.get_item!(index)     # Can crash if out of bounds
file.read!()         # Can crash on I/O error
divide!(a, b)        # Can crash on divide by zero
```

## Code Organization

### Module Structure

Use `/` for module paths and `.` for namespaces:

```razorforge
import std/collections/{List, Dict}
import net/http/{Server, Client}
import math.complex.operations
```

### Initialization

Use `__create__` for constructors:

```razorforge
entity Person {
    name: Text,
    age: s32
    
    public recipe __create__(name: Text, age: s32) {
        me.name = name
        me.age = age
    }
}

let person = Person("Alice", 30)
```

### Destruction

Use `__destroy__` for destructors:

```razorforge
entity FileHandle {
    fd: cint
    
    recipe __create__(path: Text) {
        self.fd = open(path.as_cstr())
    }
    
    private recipe __destroy__() {
        close(self.fd)
    }
}

# Usage
let file = FileHandle("data.txt")  # Calls FileHandle.__create__
# ... use file ...
# file goes out of scope → __destroy__() called
```

### No Single-Line Branches

Always use blocks for branches:

```razorforge
# Wrong
if condition { do_something() }

# Right
if condition {
    do_something()
}
```

### Method Chaining for Conversions

Single-argument methods can be chained:

```razorforge
let data = List<s32>()
let retained = data.retain!()  # Convert to Retained<List<s32>>
let text = "42"
let num = text.s32()            # Parse to s32
```

Multi-argument methods with `forward` parameter:

```razorforge
common recipe s32(forward a: Text, base: s32) -> s32 {
    # Parse with base
}
let hex = "FF".s32(base: 16)  # "FF" goes first due to 'forward'
```
