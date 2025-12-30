# RazorForge and Suflae Programming Languages

Welcome to the official wiki for the Suflae and RazorForge ecosystem—a new generation of programming languages designed
to
bridge the world of high-productivity applications and high-performance systems.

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

**Read more**: [Philosophy](https://github.com/dj-lumiere/razorforge-lang/wiki/Philosophy)

---

## 🚀 Getting Started

New to our languages? Start here:

- **[Philosophy](https://github.com/dj-lumiere/razorforge-lang/wiki/Philosophy)**—Our design principles and values
- **[Choosing Between Languages](https://github.com/dj-lumiere/razorforge-lang/wiki/Choosing-Language)**—Suflae vs
  RazorForge: Which is right for you?
- **[Hello World](https://github.com/dj-lumiere/razorforge-lang/wiki/Hello-World)**—Your first program in both languages
- **[Keyword Comparison](https://github.com/dj-lumiere/razorforge-lang/wiki/Keyword-Comparison)**—Quick syntax reference
- **[IDE Support](https://github.com/dj-lumiere/razorforge-lang/wiki/IDE-Support)**—Editor and tooling setup
- **[Modules and Imports](https://github.com/dj-lumiere/razorforge-lang/wiki/Modules-and-Imports)**—Module system and
  namespace organization ✨ NEW

---

## 📚 Core Language Features

Features shared by both Suflae and RazorForge:

### Type System & Data Structures

- **[Type System](https://github.com/dj-lumiere/razorforge-lang/wiki/Type-System)**—Overview of the type system
- **[Numeric Types](https://github.com/dj-lumiere/razorforge-lang/wiki/Numeric-Types)**—Integer and floating-point types
- **[Numeric Operators](https://github.com/dj-lumiere/razorforge-lang/wiki/Numeric-Operators)**—Arithmetic operations
- **[Comparison Operators](https://github.com/dj-lumiere/razorforge-lang/wiki/Comparison-Operators)**—Equality and
  ordering
- **[Collections](https://github.com/dj-lumiere/razorforge-lang/wiki/Collections)**—Lists, Sets, Dicts, and Fixed
  Collections
- **[DateTime & Duration](https://github.com/dj-lumiere/razorforge-lang/wiki/DateTime-Duration)**—Date and time types
- **[Range Records](https://github.com/dj-lumiere/razorforge-lang/wiki/Range-Records)**—Range types and operations
- **[Memory Size Literals](https://github.com/dj-lumiere/razorforge-lang/wiki/Memory-Size-Literals)**—Size units (KiB,
  MiB, etc.)

### Control Flow & Patterns

- **[Pattern Matching](https://github.com/dj-lumiere/razorforge-lang/wiki/Pattern-Matching)**—Powerful pattern matching
  with `when`
- **[RazorForge Error Handling](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Error-Handling)**—Maybe,
  Result, Lookup types and error propagation in RazorForge
- **[Suflae Error Handling](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Error-Handling)**—Maybe, Result,
  Lookup types and error propagation in Suflae
- **[Generics](https://github.com/dj-lumiere/razorforge-lang/wiki/Generics)**—Generic programming and type parameters
- **[Itertools](https://github.com/dj-lumiere/razorforge-lang/wiki/Itertools)**—Functional iteration utilities

### Input/Output

- **[Console I/O](https://github.com/dj-lumiere/razorforge-lang/wiki/Console-IO)**—Reading from and writing to the
  console
- **[File I/O](https://github.com/dj-lumiere/razorforge-lang/wiki/File-IO)**—File system operations

---

## ⚙️ RazorForge: Systems Programming Language

**"Make Programming Sharp Again"**—A precision systems language for absolute control and deterministic performance.

### Core Concepts

- **[Data Types](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Data-Types)**—record, resident, entity,
  choice, variant
- **[Memory Model](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Model)**—The theatrical memory
  system (share, track, consume!)
- **[Resident Types](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Resident)**—Fixed-size reference
  types for embedded systems
- **[Code Style](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Code-Style)**—RazorForge coding
  conventions
- **[Text](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Text)**—Unicode text handling (Letter, Text, TextBuffer)
- **[Bytes](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Bytes)**—Raw binary data (Byte, Bytes, BytesBuffer)
- **[Core Prelude](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Core)**—Always-loaded types and
  primitives

### Advanced Systems Features

- **[Danger Blocks](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Danger-Blocks)**—Unsafe operations and
  raw memory access
- **[Freestanding Mode](https://github.com/dj-lumiere/razorforge-lang/wiki/Freestanding-Mode)**—Bare metal and embedded
  programming
- **[C Subsystem](https://github.com/dj-lumiere/razorforge-lang/wiki/C-Subsystem)**—C FFI and interoperability
- **[Reality Bender](https://github.com/dj-lumiere/razorforge-lang/wiki/Reality-Bender)**—Low-level memory manipulation
- **[Memory Slice Implementation](https://github.com/dj-lumiere/razorforge-lang/wiki/Memory-Slice-Implementation)**
  —Slice internals

---

## 🍰 Suflae: Application Development Language

**"Make Programming Sweet Again"**—A productivity-first language for building modern applications quickly and safely.

### Core Concepts

- **[Overview](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Overview)**—Introduction to Suflae
- **[Data Types](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Data-Types)**—Suflae's simplified type system
- **[Memory Model](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Memory-Model)**—Automatic memory management
- **[Entities](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Entities)**—Reference types and object
  lifecycle
- **[Code Style](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Code-Style)**—Suflae coding conventions
- **[Text](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Text)**—Unicode text handling (Letter, Text, TextBuffer)
- **[Bytes](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Bytes)**—Raw binary data (Byte, Bytes, BytesBuffer)
- **[Core Prelude](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Core)**—Always-loaded types and
  abstractions

### Concurrency

- **[Concurrency Model](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Concurrency-Model)**—Easy parallelism
  with `shared` keyword

---

## 🔧 Development Tools & System

### Build & Runtime

- **[Build System](https://github.com/dj-lumiere/razorforge-lang/wiki/Build-System)**—Project structure and compilation
- **[Runtime System](https://github.com/dj-lumiere/razorforge-lang/wiki/Runtime)**—Runtime information and compiler
  service
- **[Standard Libraries](https://github.com/dj-lumiere/razorforge-lang/wiki/Standard-Libraries)**—Built-in library
  overview

### Development Environment

- **[IDE Support](https://github.com/dj-lumiere/razorforge-lang/wiki/IDE-Support)**—Editor plugins and language servers

---

## 📖 Quick Reference

- **[Keyword Comparison](https://github.com/dj-lumiere/razorforge-lang/wiki/Keyword-Comparison)**—Side-by-side syntax
  comparison
- **[Comparison Operators](https://github.com/dj-lumiere/razorforge-lang/wiki/Comparison-Operators)**—Operator reference
- **[Numeric Operators](https://github.com/dj-lumiere/razorforge-lang/wiki/Numeric-Operators)**—Math operators reference
- **[Memory Size Literals](https://github.com/dj-lumiere/razorforge-lang/wiki/Memory-Size-Literals)**—Size unit
  reference

---

## 🎯 By Use Case

### I'm Building...

**Web Applications / Services** → Start with *
*[Suflae](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Overview)**

- High productivity, automatic memory management
- Easy concurrency with `shared` keyword

**Game Engines / Systems Software** → Start with *
*[RazorForge](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Data-Types)**

- Precise memory control with theatrical memory model
- Zero-cost abstractions

**Embedded Systems / Firmware** → Use *
*[RazorForge Freestanding Mode](https://github.com/dj-lumiere/razorforge-lang/wiki/Freestanding-Mode)**

- Bare metal programming
- Custom runtime and memory layout

**Command-Line Tools** → Either language works!

- **Suflae** for quick development
- **RazorForge** for maximum performance

---

## 📚 Learning Paths

### Path 1: Application Developer (Suflae)

1. [Hello World](https://github.com/dj-lumiere/razorforge-lang/wiki/Hello-World)—First program
2. [Suflae Overview](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Overview)—Language introduction
3. [Suflae Data Types](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Data-Types)—Understanding types
4. [Pattern Matching](https://github.com/dj-lumiere/razorforge-lang/wiki/Pattern-Matching)—Control flow
5. [Collections](https://github.com/dj-lumiere/razorforge-lang/wiki/Collections)—Data structures
6. [Suflae Concurrency](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Concurrency-Model)—Parallel
   programming

### Path 2: Systems Programmer (RazorForge)

1. [Hello World](https://github.com/dj-lumiere/razorforge-lang/wiki/Hello-World)—First program
2. [RazorForge Data Types](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Data-Types)—Type system
3. [RazorForge Memory Model](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Model)—Memory
   management
4. [Collections](https://github.com/dj-lumiere/razorforge-lang/wiki/Collections)—Including fixed collections
5. [Resident Types](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Resident)—Embedded programming
6. [Freestanding Mode](https://github.com/dj-lumiere/razorforge-lang/wiki/Freestanding-Mode)—Bare metal

### Path 3: From Suflae to RazorForge (The Smooth Gradient)

1. Master Suflae basics
2. Read [Choosing Between Languages](https://github.com/dj-lumiere/razorforge-lang/wiki/Choosing-Language)
3. Learn [RazorForge Memory Model](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Model)
4. Understand [Resident Types](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Resident)
5. Explore [Danger Blocks](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Danger-Blocks)
6. Deep dive into [Freestanding Mode](https://github.com/dj-lumiere/razorforge-lang/wiki/Freestanding-Mode)

---

## 🆘 Need Help?

- **Language Design Questions**: See [Philosophy](https://github.com/dj-lumiere/razorforge-lang/wiki/Philosophy)
  and [The Vision](#the-vision-a-smooth-gradient)
- **Syntax Questions**:
  Check [Keyword Comparison](https://github.com/dj-lumiere/razorforge-lang/wiki/Keyword-Comparison)
- **Memory Management**:
  Read [RazorForge Memory Model](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Memory-Model)
  or [Suflae Memory Model](https://github.com/dj-lumiere/razorforge-lang/wiki/Suflae-Memory-Model)
- **Performance**: Explore [Collections](https://github.com/dj-lumiere/razorforge-lang/wiki/Collections) performance
  characteristics
- **Embedded Systems**: Start
  with [Freestanding Mode](https://github.com/dj-lumiere/razorforge-lang/wiki/Freestanding-Mode)

---

## 🔗 External Resources

- **GitHub Repository**: [github.com/dj-lumiere/razorforge-lang](https://github.com/dj-lumiere/razorforge-lang)
- **Report Issues**: [GitHub Issues](https://github.com/dj-lumiere/razorforge-lang/issues)

---

*Last updated: 2025-12-22*
