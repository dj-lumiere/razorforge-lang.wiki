# RazorForge and Suflae Programming Languages

Welcome to the official wiki for the Suflae and RazorForge ecosystem—a new generation of programming languages designed
to bridge the world of high-productivity applications and high-performance systems.

## The Vision: A Smooth Gradient

The world of programming is divided by a giant wall. On one side are the high-productivity application languages, where
development is fast and fun, but you are forever shielded from the true power of the machine. On the other side are the
high-performance systems languages, where you have absolute control, but you must first conquer a near-vertical learning
curve of complexity and danger.

Our mission is to demolish that wall and replace it with a **smooth gradient**: a single, continuous path that can take
any developer from their first "Hello World" to writing their own operating system kernel, all within one cohesive,
enjoyable ecosystem.

We believe that learning to manipulate memory ownership should be a "teachable moment," not a trial by fire. We believe
that writing sharp, performant programs should feel empowering, not punishing.

This is the promise of Suflae and RazorForge.

### The Journey: A Step-by-Step Path to Mastery

Our ecosystem is designed as a learning journey. Each step builds naturally on the last, introducing new concepts only
when you are ready for them.

**Step 1: The Sweet Start** — Just Build Things (Suflae)

- Start with simple numbers and calculations
- Create your first objects using `entity` with automatic memory management
- Build real applications from day one

**Step 2: The "Sport Mode"** — First Taste of Performance (Still in Suflae)

- Import fixed-width types like `S64` for tight loops
- Convert `entity` to `record` to avoid allocation overhead
- Learn trade-offs between safety and performance

**Step 3: Crossing the Bridge** — The Story of Memory (RazorForge)

- Learn theatrical verbs of ownership: `hijacking`, `share`, `consume!`
- Develop intuitive understanding of how memory works
- The compiler becomes your tutor

**Step 4: Full Control** — The Precision Programmer (Mastering RazorForge)

- Build high-performance engines, trading systems, simulations
- Interface with C libraries using safe FFI
- Control exact memory layout for cache efficiency

**Step 5: The Summit** — Absolute Power (The Reality Bender)

- Enter `danger!` blocks for maximum performance
- Use the Reality Bender to interact directly with hardware
- Build from bare metal: firmware, kernels, operating systems

**Read more**: [Philosophy](Philosophy)

---

## Getting Started

New to our languages? Start here:

- **[Philosophy](Philosophy)**—Our design principles and values
- **[RazorForge Design Philosophy](RazorForge-Design-Philosophy)**—Why RazorForge works the way it does
- **[Suflae Design Philosophy](Suflae-Design-Philosophy)**—Why Suflae works the way it does
- **[Choosing Between Languages](Choosing-Language)**—Suflae vs RazorForge: Which is right for you?
- **[Hello World](Hello-World)**—Your first program in both languages
- **[Keyword Comparison](Keyword-Comparison)**—Quick syntax reference
- **[IDE Support](IDE-Support)**—Editor and tooling setup
- **[FAQ](FAQ)**—Frequently asked questions

---

## RazorForge: Systems Programming Language

**"Make Programming Sharp Again"**—A precision systems language for absolute control and deterministic performance.

### Core Concepts

- **[Data Types](RazorForge-Data-Types)**—record, resident, entity, choice, variant, mutant
- **[Numeric Types](RazorForge-Numeric-Types)**—Integer and floating-point types
- **[Records](RazorForge-Records)**—Value types with copy semantics
- **[Entities](RazorForge-Entities)**—Reference types with heap allocation
- **[Residents](RazorForge-Residents)**—Fixed-size reference types for embedded systems
- **[Choices](RazorForge-Choices)**—Enumerations with associated values
- **[Variants](RazorForge-Variants)**—Tagged unions (discriminated unions)
- **[Mutants](RazorForge-Mutants)**—Untagged unions for low-level memory

### Type System

- **[Generics](RazorForge-Generics)**—Generic programming and type parameters
- **[Protocols](RazorForge-Protocols)**—Interface definitions and conformance
- **[Operators](RazorForge-Operators)**—Arithmetic, comparison, bitwise operators
- **[Comparison Operators](RazorForge-Comparison-Operators)**—Equality and ordering

### Control Flow & Routines

- **[Routines](RazorForge-Routines)**—Functions and methods
- **[Control Flow](RazorForge-Control-Flow)**—if, for, while, loop
- **[Pattern Matching](RazorForge-Pattern-Matching)**—Powerful pattern matching with `when`
- **[Error Handling](RazorForge-Error-Handling)**—Maybe, Result, Lookup types
- **[Seqtools](RazorForge-Seqtools)**—Functional sequence utilities

### Data Structures

- **[Collections](RazorForge-Collections)**—Lists, Sets, Dicts, and Fixed Collections
- **[Text](RazorForge-Text)**—Unicode text handling (Letter, Text, TextBuffer)
- **[Bytes](RazorForge-Bytes)**—Raw binary data (Byte, Bytes, BytesBuffer)
- **[Range Records](RazorForge-Range-Records)**—Range types and operations
- **[DateTime & Duration](RazorForge-DateTime-Duration)**—Date and time types
- **[Memory Size Literals](RazorForge-Memory-Size-Literals)**—Size units (KiB, MiB, etc.)

### Memory & Concurrency

- **[Memory Model](RazorForge-Memory-Model)**—The theatrical memory system (share, track, consume!)
- **[Memory Access Rules](RazorForge-Memory-Access-Rules)**—Borrowing and ownership
- **[Concurrency Model](RazorForge-Concurrency-Model)**—Shared primitives
- **[Concurrency Primitives](RazorForge-Concurrency-Primitives)**—Atomics, Mutex, Channels
- **[Concurrency Patterns](RazorForge-Concurrency-Patterns)**—Common concurrency patterns
- **[Lock Policies](RazorForge-Lock-Policies)**—Shared<T, Policy> policies
- **[Advanced Locking](RazorForge-Advanced-Locking)**—Advanced synchronization

### Advanced Systems Features

- **[Danger Blocks](RazorForge-Danger-Blocks)**—Unsafe operations and raw memory access
- **[Freestanding Mode](RazorForge-Freestanding-Mode)**—Bare metal and embedded programming
- **[C Subsystem](RazorForge-C-Subsystem)**—C FFI and interoperability
- **[Reality Bender](RazorForge-Reality-Bender)**—Low-level memory manipulation

### Organization

- **[Modules and Imports](RazorForge-Modules-and-Imports)**—Module system and namespaces
- **[Access Modifiers](RazorForge-Access-Modifiers)**—Visibility control
- **[Attributes](RazorForge-Attributes)**—Metadata annotations
- **[Code Style](RazorForge-Code-Style)**—RazorForge coding conventions
- **[Core Prelude](RazorForge-Core)**—Always-loaded types and primitives

### I/O

- **[Console I/O](RazorForge-Console-IO)**—Reading from and writing to the console
- **[File I/O](RazorForge-File-IO)**—File system operations

---

## Suflae: Application Development Language

**"Make Programming Sweet Again"**—A productivity-first language for building modern applications quickly and safely.

### Core Concepts

- **[Data Types](Suflae-Data-Types)**—Suflae's simplified type system
- **[Numeric Types](Suflae-Numeric-Types)**—Arbitrary precision by default
- **[Records](Suflae-Records)**—Value types
- **[Entities](Suflae-Entities)**—Reference types with automatic memory
- **[Choices](Suflae-Choices)**—Enumerations
- **[Variants](Suflae-Variants)**—Tagged unions

### Type System

- **[Generics](Suflae-Generics)**—Generic programming
- **[Protocols](Suflae-Protocols)**—Interfaces
- **[Operators](Suflae-Operators)**—All operators reference
- **[Comparison Operators](Suflae-Comparison-Operators)**—Equality and ordering

### Control Flow & Routines

- **[Routines](Suflae-Routines)**—Functions and methods
- **[Control Flow](Suflae-Control-Flow)**—if, for, while, loop
- **[Pattern Matching](Suflae-Pattern-Matching)**—Pattern matching with `when`
- **[Error Handling](Suflae-Error-Handling)**—Maybe, Result, Lookup types
- **[Seqtools](Suflae-Seqtools)**—Functional sequences

### Data Structures

- **[Collections](Suflae-Collections)**—Lists, Sets, Dicts
- **[Text](Suflae-Text)**—Unicode text handling
- **[Bytes](Suflae-Bytes)**—Raw binary data
- **[Range Records](Suflae-Range-Records)**—Range types
- **[DateTime & Duration](Suflae-DateTime-Duration)**—Date and time types
- **[Memory Size Literals](Suflae-Memory-Size-Literals)**—Size units

### Concurrency

- **[Concurrency Model](Suflae-Concurrency-Model)**—Actor model with green threads

### Organization

- **[Modules and Imports](Suflae-Modules-and-Imports)**—Module system
- **[Access Modifiers](Suflae-Access-Modifiers)**—Visibility control
- **[Attributes](Suflae-Attributes)**—Metadata
- **[Code Style](Suflae-Code-Style)**—Suflae coding conventions
- **[Core Prelude](Suflae-Core)**—Always-loaded types

### I/O

- **[Console I/O](Suflae-Console-IO)**—Console operations
- **[File I/O](Suflae-File-IO)**—File system operations

### Runtime

- **[Runtime System](Suflae-Runtime)**—Runtime information
- **[Memory Model](Suflae-Memory-Model)**—Automatic memory management

---

## Development Tools & System

### Build & Runtime

- **[Build System](Build-System)**—Project structure and compilation
- **[RazorForge Runtime](RazorForge-Runtime)**—RazorForge runtime
- **[Suflae Runtime](Suflae-Runtime)**—Suflae runtime
- **[Standard Libraries](Standard-Libraries)**—Built-in library overview

### Development Environment

- **[IDE Support](IDE-Support)**—Editor plugins and language servers

### Compiler Internals

- **[Compiler Analysis](RazorForge-Compiler-Analysis)**—Semantic analysis details
- **[Containers and Iterators](RazorForge-Containers-And-Iterators)**—Container internals
- **[Handles vs Tokens](RazorForge-Handles-vs-Tokens)**—Resource management patterns

---

## Quick Reference

- **[Keyword Comparison](Keyword-Comparison)**—Side-by-side syntax comparison
- **[RazorForge Operators](RazorForge-Operators)**—RazorForge operators reference
- **[Suflae Operators](Suflae-Operators)**—Suflae operators reference
- **[Memory Size Literals](RazorForge-Memory-Size-Literals)**—Size unit reference

---

## By Use Case

### I'm Building...

**Web Applications / Services** → Start with **[Suflae](Suflae-Data-Types)**

- High productivity, automatic memory management
- Easy concurrency with actor model

**Game Engines / Systems Software** → Start with **[RazorForge](RazorForge-Data-Types)**

- Precise memory control with theatrical memory model
- Zero-cost abstractions

**Embedded Systems / Firmware** → Use **[RazorForge Freestanding Mode](RazorForge-Freestanding-Mode)**

- Bare metal programming
- Custom runtime and memory layout

**Command-Line Tools** → Either language works!

- **Suflae** for quick development
- **RazorForge** for maximum performance

---

## Learning Paths

### Path 1: Application Developer (Suflae)

1. [Hello World](Hello-World)—First program
2. [Suflae Data Types](Suflae-Data-Types)—Understanding types
3. [Suflae Pattern Matching](Suflae-Pattern-Matching)—Control flow
4. [Suflae Collections](Suflae-Collections)—Data structures
5. [Suflae Concurrency](Suflae-Concurrency-Model)—Parallel programming

### Path 2: Systems Programmer (RazorForge)

1. [Hello World](Hello-World)—First program
2. [RazorForge Data Types](RazorForge-Data-Types)—Type system
3. [RazorForge Memory Model](RazorForge-Memory-Model)—Memory management
4. [RazorForge Collections](RazorForge-Collections)—Including fixed collections
5. [RazorForge Residents](RazorForge-Residents)—Embedded programming
6. [RazorForge Freestanding Mode](RazorForge-Freestanding-Mode)—Bare metal

### Path 3: From Suflae to RazorForge (The Smooth Gradient)

1. Master Suflae basics
2. Read [Choosing Between Languages](Choosing-Language)
3. Learn [RazorForge Memory Model](RazorForge-Memory-Model)
4. Understand [RazorForge Residents](RazorForge-Residents)
5. Explore [RazorForge Danger Blocks](RazorForge-Danger-Blocks)
6. Deep dive into [RazorForge Freestanding Mode](RazorForge-Freestanding-Mode)

---

## Need Help?

- **Language Design Questions**: See [Philosophy](Philosophy) and [The Vision](#the-vision-a-smooth-gradient)
- **Syntax Questions**: Check [Keyword Comparison](Keyword-Comparison)
- **Memory Management**: Read [RazorForge Memory Model](RazorForge-Memory-Model)
  or [Suflae Memory Model](Suflae-Memory-Model)
- **Performance**: Explore [RazorForge Collections](RazorForge-Collections) performance characteristics
- **Embedded Systems**: Start with [RazorForge Freestanding Mode](RazorForge-Freestanding-Mode)

---

## External Resources

- **GitHub Repository**: [github.com/dj-lumiere/razorforge-lang](https://github.com/dj-lumiere/razorforge-lang)
- **Report Issues**: [GitHub Issues](https://github.com/dj-lumiere/razorforge-lang/issues)

---

*Last updated: 2025-12-30*
