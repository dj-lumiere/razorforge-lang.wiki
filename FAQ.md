# Frequently Asked Questions (FAQ)

Common questions about RazorForge and Suflae languages.

---

## General Questions

### What are RazorForge and Suflae?

**RazorForge** is a systems programming language for precision control and performance. Think Rust-level power with
clearer syntax.

**Suflae** is an application development language for productivity and safety. Think Python-level ease with better
performance.

Both share core syntax and can interoperate, creating a "smooth gradient" from beginner-friendly to bare-metal
programming.

### Which language should I learn first?

**Start with Suflae if:**

- You're new to programming
- You want to build web apps, CLI tools, or scripts quickly
- You prefer automatic memory management
- You value productivity over absolute performance

**Start with RazorForge if:**

- You have systems programming experience
- You need maximum performance and control
- You're building game engines, embedded systems, or OS kernels
- You want to learn low-level programming

**The smooth gradient:** You can start with Suflae and gradually move to RazorForge as your needs evolve.

### Can Suflae and RazorForge code work together?

Yes! They're designed for interoperability:

- Suflae can call RazorForge libraries for performance-critical code
- RazorForge can use Suflae's automatic memory management where appropriate
- Both share the same core type system (records, entities, choices)

---

## Suflae Questions

### How does Suflae's memory management work?

Suflae uses **automatic reference counting (ARC) + garbage collection (GC)**:

- Reference counting handles most objects automatically
- Garbage collector cleans up cycles
- You never manually manage memory
- No manual `free()` or `delete`

### What's the difference between Suflae's Integer and RazorForge's S32/S64?

**Suflae:**

- `Integer` - Arbitrary precision, automatically grows as needed
- `Decimal` - Arbitrary precision decimal
- Best for: Correctness, financial calculations, when you don't know the range

**RazorForge:**

- `S32`, `S64`, etc. - Fixed-size integers
- Explicit conversions required
- Best for: Performance, when you know the exact size needed

### Is Suflae compiled or interpreted?

**Both!**

- **REPL mode** - Interactive, interpreted for rapid development
- **AOT mode** - Ahead-of-time compiled for production performance
- You choose based on your workflow

### How do I make Suflae code thread-safe?

Use the `shared` keyword:

```suflae
entity Counter:
    var value: Integer = 0

    routine increment():
        me.value += 1

# Shared entity becomes an actor - automatically thread-safe
let counter = Counter().share()

# Calls are automatically serialized
counter.increment()  # Safe from multiple threads
```

---

## RazorForge Questions

### What's the "Theatrical Memory Model"?

RazorForge uses explicit, theatrical verbs for memory operations:

- `.view()` - Read-only borrow (R permission)
- `.hijack()` - Exclusive mutable borrow (RW/RWM permission)
- `.share()` - Create a long-lived reference (single-threaded)
- `.share<Policy>()` - Multi-threaded sharing with lock policy
- `.consume()` - Transfer ownership

These make memory operations visible and easy to understand.

### What's the difference between R, RW, and RWM permissions?

**R (Read-only)** - Can only read data

- Example: `viewing list as v { show(v[0]) }`

**RW (Read-Write)** - Can read and mutate elements, buffer stays fixed

- Example: `hijacking list as h { h[0] = new_value; h.sort() }`
- During iteration, migratable ops are banned

**RWM (Read-Write-Migratable)** - Full access, can relocate buffers

- Example: `hijacking list as h { h.push(item) }` (outside iteration)
- Allows operations that might relocate the container's buffer

### What's the difference between record, resident, and entity?

**record** (Brick) - Small, fixed-size values

- Value semantics (copied on assignment)
- Stack-allocated
- Example: `Point`, `Color`, `Vec3`

**resident** (Pillar) - Fixed-size reference types

- Reference semantics, but fixed size
- Can be global variables
- Example: `SystemLogger`, `HardwareBuffer`

**entity** (Steel Beam) - Dynamic reference types

- Reference semantics, dynamic size
- Heap-allocated, explicitly shared
- Example: `List<T>`, `Document`, `User`

### Do I need to manually free memory in RazorForge?

**No!** RazorForge has automatic cleanup:

- Temporary tokens (Viewed, Hijacked) clean up automatically when scope ends
- Owned containers deallocate when they go out of scope
- Shared references use reference counting
- No manual `free()` calls needed

You control *access*, not deallocation.

### What are danger blocks?

`danger!` blocks let you write unsafe code when needed:

```razorforge
danger! {
    # Unsafe operations allowed here
    let ptr = buffer.snatch()  # Raw pointer
    # ... manipulate raw memory ...
}
```

Use sparingly, only when performance requires it.

### What's the difference between `==` and `===`?

**`==`** - Value equality (compares contents)

```razorforge
let p1 = Point(1.0, 2.0)
let p2 = Point(1.0, 2.0)
show(p1 == p2)  # true - same values
```

**`===`** - Reference equality (same instance)

```razorforge
let e1 = MyEntity()
let e2 = e1.share()
let e3 = MyEntity()
show(e1 === e2)  # true - same instance
show(e1 === e3)  # false - different instances
```

---

## Error Handling

### What are the error handling types?

**Both languages:**

- `Maybe<T>` / `T?` - Value or nothing
- `Result<T>` - Success or error
- `Lookup<T>` - Success, error, or absent

### What's the `!` suffix on functions?

Functions ending in `!` can crash:

```razorforge
routine read_file!(path: Text) -> Text {
    # Can throw exceptions or return absent
}
```

The compiler auto-generates safe variants:

- `try_read_file()` → Returns `Text?`
- `check_read_file()` → Returns `Result<Text>` (if `throw` used)
- `lookup_read_file()` → Returns `Lookup<Text>` (if both `throw` and `absent` used)

### How do I handle errors?

**Option 1: Pattern matching**

```razorforge
when try_read_file(path) {
    is None => show("File not found")
    else content => process(content)
}
```

**Option 2: Early return with `unless`**

```razorforge
let content = try_read_file(path)?  # ? propagates None
process(content)
```

**Option 3: Use crashable version**

```razorforge
routine process!() {
    let content = read_file!(path)  # OK to call ! from ! function
    process(content)
}
```

---

## Performance

### Which is faster, Suflae or RazorForge?

**RazorForge** is faster when you need maximum performance:

- Fixed-size types (no allocation overhead)
- Explicit control over memory layout
- No garbage collection pauses
- Zero-cost abstractions

**Suflae** is faster for development:

- Automatic memory management (less code to write)
- Arbitrary precision numbers (no overflow bugs)
- REPL for instant feedback

For most applications, Suflae is fast enough. Use RazorForge for the 10% that need maximum performance.

### Can I optimize Suflae code?

Yes! Use "Sport Mode":

- Import fixed-width types: `import S64, F32`
- Use `record` instead of `entity` for small data
- Avoid repeated allocations in hot loops

### Does RazorForge have a garbage collector?

No! RazorForge uses:

- Automatic scope-based cleanup
- Reference counting for `Shared<T>`
- No GC pauses
- Predictable performance

---

## Compilation & Tooling

### How do I compile my code?

**Suflae:**

```bash
# REPL mode
suflae repl

# Compile to executable
suflae build main.sf
```

**RazorForge:**

```bash
# Compile to executable
razorforge build main.rf
```

### Is there IDE support?

Yes! Language server (LSP) support for:

- VS Code
- IntelliJ/CLion
- Neovim
- Other LSP-compatible editors

Features:

- Autocomplete
- Go-to-definition
- Error checking
- Hover documentation

See [IDE Support](IDE-Support) for setup instructions.

### Can I use existing libraries?

**Yes!** Both languages support:

- C FFI (call C libraries)
- Standard library (collections, IO, etc.)
- Cross-language calls (Suflae ↔ RazorForge)

---

## Common Pitfalls

### Why can't I assign an entity directly?

```razorforge
let doc1 = Document(title: "Test")
let doc2 = doc1  # ❌ ERROR in RazorForge!
```

**RazorForge requires explicit sharing:**

```razorforge
let doc2 = doc1.share()  # ✅ Explicit
```

**Suflae allows implicit sharing:**

```suflae
let doc2 = doc1  # ✅ Automatic
```

This is intentional - RazorForge makes ownership transfer visible.

### Why can't I call `push()` during iteration?

```razorforge
hijacking list as h {
    for item in h {
        h.push(new_item)  # ❌ ERROR!
    }
}
```

**Migratable operations** (push, pop, remove) can relocate the buffer, invalidating the iterator. Use RWM permission
outside iteration:

```razorforge
hijacking list as h {
    h.push(new_item)  # ✅ OK - not iterating

    for item in h {
        item.mutate()   # ✅ OK - element mutation
    }

    h.push(another)  # ✅ OK - iteration done
}
```

### Why do I need `?` or `!` everywhere?

RazorForge and Suflae make errors **visible**:

- `!` means "this can crash"
- `?` means "propagate None/errors upward"

This prevents silent failures and makes error paths clear.

### What's the difference between `routine` and `function`?

**`routine`** - RazorForge/Suflae keyword for functions/methods

We chose `routine` to avoid confusion:

- Not "function" (mathematical term)
- Not "method" (not always on a type)
- "Routine" = general procedure that does work

Other modern choices:

- `entity` instead of "class" (more general)
- `choice` instead of "enum" (clearer intent)
- `record` instead of "struct" (universal term)

See [Keyword Comparison](Keyword-Comparison) for full mapping.

---

## Getting Help

### Where can I ask questions?

- **GitHub Issues
  **: [github.com/dj-lumiere/razorforge-lang/issues](https://github.com/dj-lumiere/razorforge-lang/issues)
- **Wiki**: Browse [all documentation](Home)
- **Examples**: See example programs in the repository

### Where should I start learning?

**Recommended path:**

1. [Philosophy](Philosophy) - Understand the design principles
2. [Hello World](Hello-World) - First program
3. [Choosing Language](Choosing-Language) - Pick Suflae or RazorForge
4. Pick your language track:
    - **Suflae**: [Overview](Suflae-Overview) → [Core](Suflae-Core) → [Data Types](Suflae-Data-Types)
    - **RazorForge
      **: [Core](RazorForge-Core) → [Data Types](RazorForge-Data-Types) → [Memory Model](RazorForge-Memory-Model)

### Is there a cheat sheet?

Yes! See [Keyword Comparison](Keyword-Comparison) for syntax quick reference.

---

## See Also

- **[Home](Home)** - Main documentation hub
- **[Philosophy](Philosophy)** - Design principles
- **[Choosing Language](Choosing-Language)** - Suflae vs RazorForge decision guide
- **[Hello World](Hello-World)** - Get started with your first program
