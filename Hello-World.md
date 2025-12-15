# Hello World Examples

Your first programs in Suflae and RazorForge! This guide shows you how to write, compile, and run simple programs in
both languages.

---

## Suflae Version

The simplest possible Suflae program:

```suflae
# hello.sf
show("Hello from Suflae! 🍰")
```

**Syntax Notes:**

- `show()` is auto-imported from the core prelude (no import needed)
- No `main()` or entry point needed - top-level code runs directly
- Automatic string type inference

### Building and Running:

**Option 1: Direct execution (REPL mode)**

```bash
suflae hello.sf
# Output: Hello from Suflae! 🍰
```

**Option 2: Compile to executable (AOT mode)**

```bash
suflae build hello.sf
./hello
# Output: Hello from Suflae! 🍰
```

## RazorForge Version

A minimal RazorForge program:

```razorforge
# hello.rf
import Console/{show}

routine start() {
    show("Hello from RazorForge! ⚔️")
}
```

**Syntax Notes:**

- `import Console/{show}` - Explicit import required (RazorForge is explicit by design)
- `routine start()` - Entry point function (must be named `start`)
- Curly braces `{}` required for function bodies
- Explicit types usually needed (here inferred from string literal)

### Building and Running:

```bash
# Compile to executable
razorforge build hello.rf

# Run the compiled binary
./hello
# Output: Hello from RazorForge! ⚔️
```

**Build options:**

```bash
# Debug build (with symbols)
razorforge build --debug hello.rf

# Release build (optimized)
razorforge build --release hello.rf

# Specify output name
razorforge build hello.rf -o my_program
```

## Interactive Versions

### Suflae—With User Input

```suflae
import Console/{show, input_line}

routine start():
    show("What's your name?")
    let name = input_line()
    
    unless name:
        show("No name provided!")
        return
    
    show(f"Hello, {name}! Welcome to Suflae!")
```

### RazorForge—With Error Handling

```razorforge
import Console/{show, input_line}

routine start() {
    show("What's your name?")

    # Unhappy path first
    when check_input_line() {
        is Error e => show(f"Error reading input: {e}"),
        name => show(f"Hello, {name}! Welcome to RazorForge!")
    }
}
```

---

## Key Differences at a Glance

| Feature         | Suflae                          | RazorForge                   |
|-----------------|---------------------------------|------------------------------|
| **Entry point** | Top-level code                  | `routine start()`            |
| **Imports**     | Auto-imported core              | Explicit `import`            |
| **Syntax**      | Indentation-based               | Curly braces `{}`            |
| **Types**       | Inferred, automatic conversions | Explicit, manual conversions |
| **Execution**   | REPL or AOT compiled            | AOT compiled only            |
| **Memory**      | Automatic (RC+GC)               | Explicit (Theatrical Model)  |

---

## Next Steps

**For Suflae:**

1. [Suflae Overview](Suflae-Overview) - Language introduction
2. [Suflae Core](Suflae-Core) - Core prelude and built-in types
3. [Console IO](Console-IO) - Input/output functions

**For RazorForge:**

1. [RazorForge Core](RazorForge-Core) - Core prelude and primitives
2. [RazorForge Data Types](RazorForge-Data-Types) - Type system overview
3. [Console IO](Console-IO) - Input/output functions

**Both:**

- [Keyword Comparison](Keyword-Comparison) - Side-by-side syntax reference
- [Pattern Matching](Pattern-Matching) - Control flow with `when`
- [Build System](Build-System) - Project structure and compilation

---

## See Also

- **[FAQ](FAQ)** - Common questions and troubleshooting
- **[Philosophy](Philosophy)** - Why we designed the languages this way
- **[Choosing Language](Choosing-Language)** - Which language is right for you?
- **[Console IO](Console-IO)** - Detailed I/O documentation
