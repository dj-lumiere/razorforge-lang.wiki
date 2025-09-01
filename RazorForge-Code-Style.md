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
let user_name = ''Alice''
let total_count = 42

func calculate_total(items: List<Item>) -> i32 {
    # Calculate sum
}
```

### Types and Structs
Use PascalCase:
```razorforge
struct UserAccount {
    user_id: i64,
    created_at: DateTime
}

class DocumentManager {
    # Class implementation
}
```

### Constants
Use SCREAMING_SNAKE_CASE:
```razorforge
const MAX_CONNECTIONS = 100
const DEFAULT_TIMEOUT = 30s  # Duration literal
```

### Function Suffixes
Use `!` for operations that can crash:
```razorforge
list.get!(index)     # Can crash if out of bounds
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
Use `__init__` for constructors:
```razorforge
class Person {
    name: Text,
    age: i32
    
    func __init__(name: Text, age: i32) {
        self.name = name
        self.age = age
    }
}

let person = Person(''Alice'', 30)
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