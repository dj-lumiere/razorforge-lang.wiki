# The Declarative Runtime: A Guide to Bare-Metal RazorForge

While RazorForge provides a standard OS-symbiotic mode for building high-performance applications, its ultimate power lies in its ability to operate on bare metal. This is achieved through the Declarative Runtime system—a powerful, convention-based approach that allows a developer to define their own custom runtime environment.

This system is the final step on the "smooth gradient." It is the tool for "true systems programming," enabling the creation of operating systems, firmware, and kernels.

## The Core Idea: The "Target" Convention

A RazorForge project signals its bare-metal nature by including a `target/` directory at its root. If this directory is present, the build system enters a custom runtime mode. If not, it defaults to the standard mode, linking against the OS.

The `target/` directory must contain a set of conventional files that, together, define the entire runtime environment.

## The Five Files of a Custom Runtime

To build a bare-metal program, you must provide the following five files inside the `target/` directory. Each file has a specific, crucial job.

### 1. The Blueprint: `target/declare.toml`

This file is the "master plan" for your hardware. It's a declarative TOML file where you define the physical memory map and other core properties of your target system.

**Job:** To declare the `.code`, `.rodata` (read-only data), and custom memory sections like `.sram`. It also points to the entry point routine.

```toml
# target/declare.toml

# Define the entry point for the program. The build system will ensure
# the boot process ultimately calls this routine.
entry_point = "_start"

# Define the physical memory layout of our hardware.
[memory.regions]
flash = { start = "0x08000000", size = "2mib", readonly = true }
sram  = { start = "0x20000000", size = "512kib" }

# Map the standard code/data sections to our physical regions.
[memory.sections]
code   = { region = "flash" }
rodata = { region = "flash" }
stack  = { region = "sram", size = "128kib", start = "0x20000000"}
bss    = { region = "sram", size =  "64kib", start = "0x20020000"}
data   = { region = "sram", size =  "64kib", start = "0x20030000"}
heap   = { region = "sram", size = "258kib", start = "0x20040000"}
```

### 2. The First Routine: `target/entry.rf`

This is where your RazorForge code begins. It must contain the routine specified as the `entry_point` in your `declare.toml`.

**Job:** To provide the `_start` routine, the first line of high-level code that runs after the initial hardware setup.

```razorforge
# target/entry.rf

# This is the entry point specified in declare.toml.
# It is the first RazorForge routine to be executed.
@disable_name_mangling
@external("C")
routine _start() -> None { # This routine never returns

    # 1. Initialize the heap.
    heap.initialize()

    # 2. Call the main logic of our kernel or application.
    kernel_main()

    # 3. If main returns, halt the system.
    loop {}
}

routine kernel_main() {
    # ... your OS or application logic starts here ...
}
```

### 3. The Stack Definition: `target/stack.rf`

This file doesn't contain executable code. It contains a declarative attribute that tells the compiler about the stack.

**Job:** To inform the compiler where the stack memory is located and how it behaves. This information is used to set up the stack pointer register during the boot sequence. Records will live here.

```razorforge
# target/stack.rf
import target/declare.{regions}

# Declare the location and properties of the stack to the compiler.
# The boot code will use this to set the initial stack pointer.
@[stack_region(
    region = "sram",
    size = "64kib",
    grows_downward = true
)]
```

### 4. The Heap Implementation: `target/heap.rf`

This is where your custom memory allocation logic lives. This code must be written in a "core" subset of RazorForge.

**Job:** To implement the heap allocator that will be used whenever an entity is created.

**The "Core Subset" Rule:** This file (and any modules it imports) is compiled in a special mode. The compiler will produce an error if this code attempts to use any feature that itself requires a heap allocation (e.g., creating an entity or using a List). The allocator must be built using only primitive types, records, global variables, and direct memory access inside `danger!` blocks.

```razorforge
# target/heap.rf

# A simple "bump" allocator implementation.
global next_free: sysuint = 0
global heap_end: sysuint = 0

# An initialization routine called from _start.
routine initialize() {
    # ... logic to set up next_free and heap_end from declare.toml ...
}

@[heap_allocator]
routine my_allocator(size: sysuint, align: sysuint) -> cptr<u8> {
    if next_free + size > heap_end {
        return cnull # Signal Out-of-Memory
    }
    let current_addr = next_free
    next_free += size
    return current_addr as cptr<u8>
}
```

#### The Extreme Case: No Heap

For ultra-constrained environments or systems that demand absolute determinism, you can omit the heap entirely. If no heap section is defined in `declare.toml` and no `@[heap_allocator]` is provided in `heap.rf`, the compiler will operate in **heap-free mode**.

In this mode:
- The compiler will reject any attempt to create `entity`s or use heap-allocating types (like `List`, `Dict`, etc.)
- Only stack-allocated types are permitted: primitives, fixed-size arrays, and records
- This enforces a purely stack-based, deterministic memory model ideal for safety-critical firmware

**Example of a minimal no-heap configuration:**

```toml
# target/declare.toml (no heap section)
[memory.sections]
code   = { region = "flash" }
rodata = { region = "flash" }
stack  = { region = "sram", size = "64kib", start = "0x20000000" }
bss    = { region = "sram", size = "64kib", start = "0x20010000" }
data   = { region = "sram", size = "64kib", start = "0x20020000" }
```

```razorforge
# target/heap.rf (minimal, no allocator)
# No @[heap_allocator] defined - heap allocations are forbidden
```

This constraint is enforced at compile-time, making it impossible to accidentally introduce dynamic allocation into a heap-free system.

### 5. The Crash Handler: `target/panic.rf`

This file defines what the system should do in the case of an unrecoverable error, such as running out of memory.

**Job:** To provide a `@[panic_handler]` routine that the compiler will automatically call on fatal errors.

```razorforge
# target/panic.rf

@[panic_handler]
routine on_fatal_error(message: Text8) -> None {
    # The developer's custom panic logic.
    # In a real system, this might blink an error LED,
    # write to a serial port, or reset the device.

    # For now, just halt the CPU.
    loop {}
}
```

## Conclusion

This complete, five-file system is the "first building block" for true systems programming. It is a powerful, explicit, and structured framework that transforms the chaotic process of bootstrapping a system into a clean, declarative, and enjoyable engineering task.
