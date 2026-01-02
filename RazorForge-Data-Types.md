# RazorForge Data Types: A Guide for Precision Programmers

The RazorForge type system is designed for **precision, control, and explicitness**. It provides a set of powerful,
specialized tools for modeling data, each with a clear purpose ("why"), a specific set of rules, and a designated home
in your program's memory.

Mastering these types is the key to writing sharp, performant, and safe system-level code.

---

## The Six Data Types of RazorForge

| Keyword        | The "Why" (Intent)     | Semantics                           | Size    | Memory Space            |
|:---------------|:-----------------------|:------------------------------------|:--------|:------------------------|
| **`record`**   | Temporary **Values**   | Value (Copy)                        | Fixed   | Mostly **`temporary`**  |
| **`resident`** | Permanent **Objects**  | Reference (Share)                   | Fixed   | Mostly **`persistent`** |
| **`entity`**   | Dynamic **Objects**    | Reference (Share)                   | Dynamic | **`dynamic`**           |
| **`choice`**   | A set of **States**    | Enumeration                         | Fixed   | Mostly **`temporary`**  |
| **`variant`**  | A set of **Forms**     | Tagged Union, Local-only random box | Fixed   | Mostly **`temporary`**  |
| **`mutant`**   | **Raw Memory** overlay | Untagged Union, danger zone only    | Fixed   | Mostly **`temporary`**  |

---

## Quick Overview

### `record`: The Brick (For Values)

**Use when:** You need simple values like coordinates, math vectors, or small data packets.

**Key behavior:** Value semantics—copied on assignment. Fixed size, mostly stack-allocated.

```razorforge
record Point { x: F32, y: F32 }

let p1 = Point(1.0, 2.0)
let p2 = p1  # p2 is a copy

# Use 'with' to create modified copies
let p3 = p2 with { x: 99.0 }  # Point(x: 99.0, y: 2.0)
show(p1.x)  # Output: 1.0 (p1 unchanged)
show(p3.x)  # Output: 99.0 (new copy with modification)

# Value equality
show(Point(1.0, 2.0) == Point(1.0, 2.0))  # Output: true
```

**[Read full documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Records)**

---

### `resident`: The Foundational Pillar (For Permanent Objects)

**Use when:** You need permanent, foundational objects with stable addresses (e.g., global logger, hardware drivers).

**Key behavior:** Reference semantics with fixed size. Can be global. Requires SBRM for safe access.

```razorforge
resident SystemLogger { ... }
global var logger = SystemLogger()

routine do_work() {
    hijacking logger as handle {
        handle.log("Event occurred")
    }
}

# Equality operators
let r1 = SomeResident()
let r2 = SomeResident()
show(r1 == r2)   # Value equality (compares content)
show(r1 === r2)  # Reference equality (checks if same instance)
```

**[Read full documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Residents)**

---

### `entity`: The Steel Beam (For Dynamic Objects)

**Use when:** You need complex objects with dynamic size and runtime-managed lifetime.

**Key behavior:** Reference semantics with dynamic size. Explicit sharing required (Theatrical Memory Model).

```razorforge
entity Document { title: Text }

let doc1 = Document(title: "My Doc")
# let doc2 = doc1  # ERROR! Must be explicit
let doc2 = doc1.share()  # OK: Explicit sharing

# Equality operators
let doc3 = Document(title: "My Doc")
show(doc1 == doc3)   # Value equality (compares content) - true
show(doc1 === doc3)  # Reference equality (checks if same instance) - false
show(doc1 === doc2)  # true (same instance)
```

**[Read full documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Entities)**

---

### `choice`: The Switch (For States)

**Use when:** A value can be one of a small, fixed set of states.

**Key behavior:** Type-safe enumeration. Perfect for pattern matching.

```razorforge
choice FileAccess {
    READ,
    WRITE,
    READ_WRITE
}

let mode = FileAccess.READ
```

**[Read full documentation →](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Choices)**

---

### `variant`: The Random Box (For Unpacking)

**Use when:** You need to get data that can be one of several forms.

**Key behavior:** Local-only random boxes. Can return from functions (producer-consumer). Can't store, pass as
parameter, copy, or reassign.

```razorforge
variant NetworkEvent {
    CONNECT
    DISCONNECT
    DATA_RECEIVED: ValueBytes<1024>
}

routine handle_network() {
    let event = get_event()  # Create locally

    # Open immediately
    when event {
        is CONNECT => show("Connected!")
        is DATA_RECEIVED p => process(p)  # Extract the data
        is DISCONNECT => show("Disconnected")
    }
    # event is gone - box dismantled
}
```

**[Read full documentation →](RazorForge-Variants.md)**

---

### `mutant`: The Danger Zone (For Raw Memory)

**Use when:** You need C-style untagged unions for FFI or performance-critical memory reinterpretation.

**Key behavior:** Untagged union—all cases share the same memory with no runtime tag. Requires `danger!` blocks.

```razorforge
mutant FloatBits {
    AS_FLOAT: F32
    AS_INT: S32
    AS_BYTES: ValueBytes<4>
}

routine inspect_float(f: F32) {
    danger! {
        var bits = FloatBits.AS_FLOAT(f)

        # Reinterpret same memory as integer
        let int_view = bits.AS_INT
        show(f"Float {f} has bit pattern: {int_view}")
    }
}
```

**Rules:**

- All cases must have a type (no empty cases)
- All types must be unique (type is the discriminator)

**[Read full documentation →](RazorForge-Mutants.md)**

---

## Type System Philosophy

RazorForge has a **strong, static type system** with the following characteristics:

- **No Top Type**: No universal root type (`Any` or `Object`)
- **No Implicit Conversions**: All conversions must be explicit
- **Precision First**: Exact control over memory and performance
- **Safety Through Explicitness**: Clear, predictable behavior

### No Top Type

RazorForge has **no universal root type**. This is intentional:

- Records (value types) and entities (reference types) are fundamentally different
- A top type would require boxing records, defeating their purpose
- Use **protocols** for polymorphism instead

```razorforge
# No "Any" type - use protocols instead
protocol Representable {
    routine Me.to_text() -> Text
}

routine display<T>(item: T)
requires T follows Representable {
    show(item.to_text())
}
```

### Bottom Type: `Blank`

`Blank` represents computations that never return:

```razorforge
routine exit(code: S32) -> Blank {
    # Never returns
    pass
}

routine infinite_loop() -> Blank {
    loop {
        pass
    }
}
```

### Type Categories

- **Numeric Types**
    - Signed fixed-size integers: `S8`, `S16`, `S32`, `S64`, `S128`
    - Unsigned fixed-size integers: `U8`, `U16`, `U32`, `U64`, `U128`
    - IEEE754 binary floating point: `F16`, `F32`, `F64`, `F128`
    - IEEE754 decimal floating point: `D32`, `D64`, `D128`
    - System-specific integers: `SAddr`, `UAddr`
- **Text Types**: `Text`
- **Memory Wrappers**: `Viewed<T>`, `Hijacked<T>`, `Shared<T>`, `Shared<T, P>`,
  `Tracked<T>`, `Tracked<T, P>`
- **Unsafe Pointer**: `Snatched<T>` (record type—raw pointer from `.snatch()`, operations require `danger!`)
- **Variants**: `Maybe<T>`, `Result<T>`
- **Collections**: `List<T>`, `Dict<K, V>`, etc.

---

## No Implicit Type Conversions

**Important**: No types are allowed to interoperate without explicit conversion.

```razorforge
let x: S32 = 42
let y: S64 = 100
# let z = x + y  # ERROR: Cannot add S32 and S64
let z = x.S64() + y  # OK: Explicit conversion
```

This ensures:

- No surprises with numeric precision
- Clear performance characteristics
- Explicit intent in code
- Prevention of accidental type mixing

---

## Nullable Types

RazorForge uses the `?` suffix for nullable types, integrated with control flow:

```razorforge
let maybe_value: S32? = try_get_value()
unless maybe_value:
    show("No value!")
    return
# maybe_value is auto-unwrapped here

# Maybe<T> also available for compatibility
let opt: Maybe<S32> = try_something()
when opt {
    is none => show("Nothing")
    else value => show(value)
}
```

---

## When to Use Which Type?

| Need                                 | Use           | Why                                       |
|--------------------------------------|---------------|-------------------------------------------|
| Small fixed-size values              | `record`      | Stack-allocated, fast, value semantics    |
| Global state with stable address     | `resident`    | Only type that can be global              |
| Dynamic collections or complex state | `entity`      | Heap-allocated, dynamic size              |
| Simple enumeration without data      | `choice`      | Type-safe states                          |
| Multiple forms with different data   | `variant`     | Random box, immediate dismantling         |
| C FFI unions / memory reinterpret    | `mutant`      | Untagged union, requires `danger!`        |
| Hardware buffers or FFI              | `resident`    | Stable address, fixed size                |
| Math operations on small data        | `record`      | Fast, predictable memory layout           |
| Raw pointers / unsafe memory access  | `Snatched<T>` | Record type, operations require `danger!` |

---

## Memory Spaces

RazorForge has three distinct memory spaces:

| Space        | Used By                                 | Lifetime           | Characteristics                    |
|--------------|-----------------------------------------|--------------------|------------------------------------|
| `temporary`  | `record`, `choice`, `variant`, `mutant` | Function scope     | Stack, fast, automatic cleanup     |
| `persistent` | Global `resident`                       | Application        | Fixed address, never moves         |
| `dynamic`    | `entity`, local types                   | Managed by runtime | Heap, flexible, explicitly managed |

---

### Extension Methods

You can add methods to any type from anywhere with typename.routinename() syntax. This allows extending types you don't
own.

```razorforge
# Extend S32 with a new method
routine S32.is_even() -> Bool {
    return me % 2 == 0
}

routine S32.squared() -> S32 {
    return me * me
}

# Use the extension methods
let x = 42
show(x.is_even())   # Output: true
show(x.squared())   # Output: 1764

# Extend an entity
routine List<T>.second!() -> T {
    if me.length() < 2 {
        return absent
    }
    return me[1]
}
```

---

## Detailed Documentation

### Core Types

- **[Records](RazorForge-Records.md)**—Value types with fixed size
- **[Residents](RazorForge-Residents.md)**—Fixed-size reference types for permanent objects
- **[Entities](RazorForge-Entities.md)**—Dynamic reference types
- **[Choices](RazorForge-Choices.md)**—Enumeration types
- **[Variants](RazorForge-Variants.md)**—Tagged unions with data
- **[Mutants](RazorForge-Mutants.md)**—Untagged unions (danger zone)

### Related Topics

- **[Entity Access Modifiers](https://github.com/dj-lumiere/razorforge-lang/wiki/Entity-Access-Modifiers)**—Access
  control for entities and residents

---

This six-part type system provides all the precision tools you need to build performant, safe systems-level code with
explicit control over memory, performance, and behavior.
