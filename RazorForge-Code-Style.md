# RazorForge Code Style Guide

## Comments

Use `#` for comments:

```razorforge
# This is a comment
let x = 42  # Inline comment
```

## Naming Conventions

### Variables and Routines

Use snake_case:

```razorforge
let user_name = "Alice"
let total_count = 42

routine calculate_total(items: List<Item>) -> s32 {
    # Calculate sum
}
```

#### Routine name rules
1. **NEVER USE "`try_`", "`check_`", "`find_`" prefix for your routine name, as they will be used for error handling 
   functions.**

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

Use SCREAMING_SNAKE_CASE for `preset` (compile-time constants):

```razorforge
preset MAX_CONNECTIONS = 100
preset DEFAULT_TIMEOUT = 30s  # Duration literal
preset PI = 3.14159265359     # May be precalculated at compile time
```

**`preset` vs `let`:**

- `preset` - Compile-time constant (may be precalculated), immutable
- `let` - Runtime/compile-time binding, prevents rebinding

### Global Variables

Use SCREAMING_SNAKE_CASE for globals:

```razorforge
global var SYSTEM_LOGGER = SystemLogger(log_count: 0)
global var HARDWARE_CONFIG = HardwareConfig()
```

### Function Suffixes

Use `!` for operations that can crash:

```razorforge
list.get_item!(index)     # Can crash if out of bounds
file.read!()         # Can crash on I/O error
divide!(a, b)        # Can crash on divide by zero
```

## Code Organization

### Entry Point

The `main` routine returns `Blank` (nothing) - no return type or return statement needed:

```razorforge
routine main() {
    Console.show_line("Hello, RazorForge!")
}
```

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
    
    public routine __create__(name: Text, age: s32) {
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
    
    routine __create__(path: Text) {
        self.fd = open(path.as_cstr())
    }
    
    private routine __destroy__() {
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
let retained = data.retain()  # Convert to Retained<List<s32>>
let text = "42"
let num = text.s32()            # Parse to s32
```

Multi-argument methods with `forward` parameter:

```razorforge
common routine s32(forward a: Text, base: s32) -> s32 {
    # Parse with base
}
let hex = "FF".s32(base: 16)  # "FF" goes first due to 'forward'
```

## routine Documentation

Use `###` for documentation:

```razorforge
### Calculate the factorial of a number
###
### Args:
###   n: The number to calculate factorial for
###
### Returns:
###   The factorial of n
###
### Example:
###   factorial(5)  # Returns 120
routine factorial(n: s32) -> s32 {
    when n <= 0 {
        is true => return 1
    }
    return n * factorial(n - 1)
}
```

## Indentation

### Standard: 4 Spaces

```razorforge
routine process() {
    for item in items {        # 4 spaces
        if item.valid {        # 8 spaces
            process(item)      # 12 spaces
        }
    }
}
```

### Why 4 Spaces?

- **Readability**: Clear visual hierarchy
- **IDE support**: Well-supported by all editors
- **Balance**: Not too shallow (2), not too deep (8)
- **Consistency with Suflae**: Same indentation rules

### Consistency Rules

```razorforge
# If first indented line uses spaces, entire file must use spaces
# If first indented line uses tabs, entire file must use tabs

# Mixing is an ERROR
routine bad_example() {
    line_one()     # 4 spaces
	line_two()     # Tab - ERROR!
}
```

## Pattern Matching

Pattern matching is the ONLY place where single-line syntax is allowed, using `=>`:

### Single-Line Pattern Matching with `=>`

```razorforge
# Allowed for pattern matching ONLY
when value {
    is None => show("Nothing"),
    is s32 i => show("Number: {i}"),
    is Text t => show("Text: {t}"),
    else => show("Unknown")
}

# Or with result handling
when result {
    is Error e => handle_error(e),
    else s => process(s)
}
```

### Multi-Line Pattern Matching

```razorforge
# Use normal block syntax for complex patterns
when data {
    is ComplexType(a, b, c) => {
        let processed = transform(a, b)
        let combined = merge(processed, c)
        return combined
    },
    is SimpleType s => return s * 2  # Can mix styles
}
```

## Scoped Access Patterns

### Variable Naming

Use **short, clear names** for scoped variables:

```razorforge
# Good - short and clear
viewing node as n {
    show(n.value)
}

hijacking buffer as buf {
    buf.write(data)
}

seizing shared as s {
    s.value = 100
}

observing shared as o {
    show(o.value)
}

# Avoid - too verbose
viewing node as viewed_node {
    show(viewed_node.value)
}
```

### Syntactic Sugar for Multiple Scopes

You can combine multiple scoped access patterns on one line:

```razorforge
# Syntactic sugar - all on one line
viewing a as av, hijacking b as bh, viewing c as cv {
    # do something!
}

# Equivalent to nested scopes
viewing a as av {
    hijacking b as bh {
        viewing c as cv {
            # do something!
        }
    }
}

# Note: Use this sparingly - usually better to nest for clarity
```

### When to Use Each Pattern

- **`viewing`** - Read-only access, token can be copied/aliased
- **`hijacking`** - Exclusive write access, unique token (cannot be copied)
- **`observing`** - Multi-threaded read-only (requires `Shared<T, MultiReadLock>`)
- **`seizing`** - Multi-threaded exclusive write (requires `Shared<T, Policy>`)

### Nesting Scopes

Limit nesting depth for readability:

```razorforge
# Avoid deep nesting
viewing a as av {
    hijacking b as bh {
        viewing c as cv {  # Getting too deep
            seizing d as ds {  # Too deep!
                # ...
            }
        }
    }
}

# Prefer extracting to helper routines
routine process_inner(c: Viewed<C>, d: Shared<D, Mutex>) {
    viewing c as cv {
        seizing d as ds {
            # Logic here
        }
    }
}

viewing a as av {
    hijacking b as bh {
        process_inner(c, d)  # Better
    }
}
```

## Danger Zone

For unsafe operations, always document WHY the code is safe.

See [RazorForge Danger Blocks](RazorForge-Danger-Block.md) for full documentation.

### Always Comment Safety Invariants

```razorforge
# Good - explains safety
danger! {
    # SAFETY: Pointer is guaranteed valid by hardware memory map
    let ptr = buffer.snatch()
    write_to_hardware(ptr.reveal_as<u8>())
}

# Bad - no explanation
danger! {
    let ptr = buffer.snatch()
    write_to_hardware(ptr.reveal_as<u8>())
}
```

## Design Rationale

### Why Explicit Memory Management?

RazorForge targets **high-performance applications** and **hardware-constrained environments** where:

- Every allocation matters
- GC pauses are unacceptable
- Memory layout must be explicit
- Developers need full control

### Why Scoped Access Patterns?

Scoped access (`viewing`/`hijacking`/`observing`/`seizing`) exists to:

- **Remove lifetime annotations** – No need for Rust-style `'a` lifetimes
- **Prevent token leaks** – Tokens are scope-bound and cannot escape
- **Make access explicit** – Clear where data is being accessed
- **Automatic cleanup** – Locks released, access ends at scope exit

### Why Three Memory Spaces?

The three memory spaces (`temporary`, `persistent`, `dynamic`) reflect **hardware reality**:

- **Temporary (Stack)**: Fast, automatic, for local variables
- **Persistent (Global)**: Fixed location, for global state, battery-backed RAM
- **Dynamic (Heap)**: Flexible allocation, for runtime-sized data

This matches actual hardware memory mapping and allows:

- Bare-metal programming (KB of RAM)
- OS-symbiotic mode (GB of RAM)
- Everything in between

### Why Tokens Invalidate Sources?

When creating tokens (`.retain()`, `.share()`), the source is invalidated to:

- **Prevent aliasing bugs** – Can't accidentally use both source and token
- **Clear ownership** – Explicit transfer of responsibility
- **Compile-time safety** – Compiler enforces single owner

Exception: Scoped access doesn't invalidate because tokens are temporary and can't escape.
