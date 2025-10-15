# RazorForge Freestanding Mode: Complete Guide

This is the complete guide to bare-metal programming with RazorForge. It covers everything from enabling freestanding mode to creating shareable Hardware Abstraction Packages.

## Table of Contents

**Part I: Getting Started**
1. [Introduction](#part-i-introduction)
2. [Enabling Freestanding Mode](#enabling-freestanding-mode)
3. [Using a HAL Package](#using-a-hal-package)

**Part II: Creating Your Runtime**
4. [The Target Directory](#the-target-directory)
5. [Writing declare.toml](#writing-declaretoml)
6. [Writing entry.rf](#writing-entryrf)
7. [Writing dynamic.rf](#writing-dynamicrf)
8. [Writing panic.rf](#writing-panicrf)

**Part III: declare.toml Reference**
9. [Complete Field Reference](#part-iii-declaretoml-reference)
10. [Common Patterns](#common-patterns)
11. [Architecture Examples](#architecture-examples)

**Part IV: Creating HAL Packages**
12. [Why Create HAL Packages](#why-create-hal-packages)
13. [Step-by-Step HAL Creation](#step-by-step-hal-creation)
14. [Distributing Your HAL](#distributing-your-hal)

**Part V: Reference**
15. [Troubleshooting](#troubleshooting)
16. [Best Practices](#best-practices)

---

# Part I: Introduction

## What is Freestanding Mode?

While RazorForge provides a standard OS-symbiotic mode for building high-performance applications, its ultimate power lies in its ability to operate on bare metal. This is achieved through the **Declarative Runtime** system—a powerful, convention-based approach that allows you to define your own custom runtime environment.

Freestanding mode enables:
- **Operating system development**
- **Firmware programming**
- **Kernel development**
- **Embedded systems**
- **Real-time systems**

This is the final step on the "smooth gradient"—the tool for true systems programming.

## The Three Memory Spaces

RazorForge's declarative runtime organizes memory into three distinct spaces:

1. **Temporary** - The "scratchpad." Fast, automatically managed storage for local variables, call frames, and records. Memory is allocated and freed automatically as routines are called and return.

2. **Persistent** - Storage for global variables that persist for the program's lifetime. Contains `.bss` (zero-initialized) and `.data` (initialized from ROM). Optional—if not defined, the `global` keyword is disabled.

3. **Dynamic** - The heap for `entity` allocations. Managed by your custom allocator. Optional—if not defined (or if `persistent` is not defined), the `entity` keyword is disabled.

By making these spaces optional, RazorForge allows you to build extremely minimal systems—for example, a pure temporary-only system for simple firmware.

---

## Enabling Freestanding Mode

To enable freestanding (bare-metal) mode, add **one line** to your `project.toml`:

```toml
# project.toml
[project]
name = "my-embedded-project"
version = "0.1.0"

# Enable freestanding mode
freestanding_mode = true
```

That's it! With `freestanding_mode = true`, the build system will:
- Look for a `target/` directory in your project root
- Use your custom runtime instead of the standard OS runtime
- Disable OS-dependent features
- Link against bare-metal libraries

---

## Using a HAL Package

If someone has already created a Hardware Abstraction Layer (HAL) package for your hardware, using it is simple.

### Step 1: Enable Freestanding Mode

Add to your `project.toml`:

```toml
[project]
name = "my-robot"
version = "0.1.0"
freestanding_mode = true
```

### Step 2: Copy the HAL Package

Download or clone the HAL package and copy its `target/` directory:

```bash
# Example: Using a HAL from a git repository
git clone https://github.com/razorforge-hals/stm32f407-discovery.git
cp -r stm32f407-discovery/target ./target
```

Your project structure:

```
my-robot/
├── project.toml          # freestanding_mode = true
├── src/
│   └── main.rf
└── target/               # HAL package
    ├── declare.toml
    ├── entry.rf
    ├── dynamic.rf
    └── panic.rf
```

### Step 3: Write Your Application

The HAL provides `kernel_main()` that you implement:

```razorforge
# src/main.rf

# This routine is called by the HAL's entry.rf
routine kernel_main() {
    # Your application logic here
    loop {
        blink_led()
        delay(500)
    }
}
```

That's it! The HAL handles hardware setup, memory management, and boot process.

---

# Part II: Creating Your Runtime

If no HAL exists for your hardware, or you need custom control, you'll create your own `target/` directory.

## The Target Directory

A freestanding RazorForge project requires a `target/` directory at the project root containing 3-4 files:

```
my-project/
├── project.toml          # freestanding_mode = true
├── src/
│   └── main.rf
└── target/
    ├── declare.toml      # Hardware specification (required)
    ├── entry.rf          # Entry point and startup (required)
    ├── dynamic.rf        # Memory allocator (optional)
    └── panic.rf          # Error handler (required)
```

**Required files:**
- `declare.toml` - Declares memory layout and hardware properties
- `entry.rf` - Entry point and startup code
- `panic.rf` - Fatal error handler

**Optional files:**
- `dynamic.rf` - Only needed if using the `dynamic` memory space

---

## Writing declare.toml

The `declare.toml` file is the "master plan" for your hardware. It declaratively defines memory regions, architecture, and the three memory spaces.

### Minimal Example

```toml
# target/declare.toml - Minimal configuration

[boot]
entry_point = "_start"
is_little_endian = true

[memory.regions]
flash = { start = "0x08000000", size = "1mib", readonly = true }
sram = { start = "0x20000000", size = "128kib" }

[memory.sections]
code = { region = "flash" }
rodata = { region = "flash" }

[memory.spaces]
temporary = { region = "sram", size = "16kib", start = "0x20000000", grows_downward = false }
persistent = { region = "sram", size = "48kib", start = "0x20004000" }
dynamic = { region = "sram", size = "64kib", start = "0x20010000" }
```

### Structure Breakdown

**1. Boot Configuration**

```toml
[boot]
entry_point = "_start"        # Name of entry routine in entry.rf
is_little_endian = true       # Byte order
```

**2. Memory Regions (Physical Hardware)**

Define where physical memory exists:

```toml
[memory.regions]
flash = { start = "0x08000000", size = "1mib", readonly = true }
sram = { start = "0x20000000", size = "128kib" }

# Optional: Special regions
ccm = { start = "0x10000000", size = "64kib" }          # Core-coupled memory
backup_sram = { start = "0x40024000", size = "4kib" }   # Battery-backed
```

**3. Memory Sections (Code/Data Placement)**

Tell the compiler where to put code and constants:

```toml
[memory.sections]
code = { region = "flash" }      # Executable code
rodata = { region = "flash" }    # Read-only data (constants)
```

**4. Memory Spaces (RazorForge Runtime)**

Configure the three memory spaces:

```toml
[memory.spaces]
# Temporary space - always required
temporary = {
    region = "sram",
    size = "16kib",
    start = "0x20000000",
    grows_downward = false     # false = upward, true = downward
}

# Persistent space - optional, required for 'global'
persistent = {
    region = "sram",
    size = "48kib",
    start = "0x20004000"
}

# Dynamic space - optional, required for 'entity'
dynamic = {
    region = "sram",
    size = "64kib",
    start = "0x20010000"
}
```

**5. Advanced: Explicit .bss/.data Layout (Optional)**

```toml
[memory.spaces.persistent]
bss = { region = "sram", size = "32kib", start = "0x20004000" }
data = { region = "sram", size = "16kib", start = "0x2000C000", load_from = "flash" }
noinit = { region = "sram", size = "8kib", start = "0x20010000" }  # Optional
```

For complete field reference, see [Part III](#part-iii-declaretoml-reference).

---

## Writing entry.rf

This is your entry point—the first RazorForge code that runs.

```razorforge
# target/entry.rf

# Entry point specified in declare.toml
@disable_name_mangling
@external("C")
routine _start() -> None {
    # 1. Initialize the dynamic memory allocator (if it exists)
    dynamic.initialize()

    # 2. Call the main logic
    kernel_main()

    # 3. If main returns, halt the system
    loop {}
}

# User implements this in their application code
routine kernel_main() {
    # Application logic starts here
}
```

**For HAL packages, you might add hardware initialization:**

```razorforge
# target/entry.rf

@disable_name_mangling
@external("C")
routine _start() -> None {
    # 1. Initialize hardware (board-specific)
    hardware_init()

    # 2. Initialize dynamic allocator
    dynamic.initialize()

    # 3. Call user's main
    kernel_main()

    # 4. Halt if returns
    loop {}
}

routine hardware_init() {
    # Configure system clocks
    # Enable peripheral clocks
    # Initialize GPIO for LEDs, buttons
    # etc.
}

routine kernel_main() {
    # User code
}
```

---

## Writing dynamic.rf

This file implements the memory allocator for the `dynamic` space. **Only needed if you define a `dynamic` section in declare.toml.**

```razorforge
# target/dynamic.rf

# Simple "bump" allocator for the dynamic memory space
# These globals live in the persistent space
global next_free: sysuint = 0
global dynamic_end: sysuint = 0

# Initialization routine called from _start
routine initialize() {
    next_free = 0x20010000      # Start of dynamic space from declare.toml
    dynamic_end = 0x20020000    # End of dynamic space (64 KiB)
}

@[dynamic_allocator]
routine my_allocator(size: sysuint, align: sysuint) -> cptr<u8> {
    if next_free + size > dynamic_end {
        return cnull  # Out of memory
    }
    let current_addr = next_free
    next_free += size
    return cptr<u8>(current_addr)
}
```

**The "Core Subset" Rule:**

This file (and any modules it imports) is compiled in a special mode. The compiler will error if this code attempts to use any feature requiring heap allocation (e.g., creating an `entity` or using a `List`).

You must use only:
- Primitive types
- Records
- Global variables
- Direct memory access in `danger!` blocks

---

## Writing panic.rf

This defines what happens on fatal errors.

```razorforge
# target/panic.rf

@[panic_handler]
routine on_fatal_error(message: Text8) -> None {
    # Custom panic logic
    # In a real system:
    # - Blink an LED in an error pattern
    # - Write to a serial port
    # - Reset the device
    # - Log to flash

    # For now, just halt
    loop {}
}
```

**Example: Blink LED on panic**

```razorforge
# target/panic.rf

@[panic_handler]
routine on_fatal_error(message: Text8) -> None {
    # Blink LED rapidly to indicate error
    loop {
        led_on()
        delay(100)
        led_off()
        delay(100)
    }
}
```

---

# Part III: declare.toml Reference

This is the complete field-by-field reference for `declare.toml`.

## `[package]` - Package Metadata (Optional)

For distributing HAL packages:

```toml
[package]
name = "stm32f407-discovery"           # Package name
version = "1.0.0"                      # Semantic version
description = "HAL for STM32F407..."   # Brief description
author = "Your Name"                   # Author
chip = "STM32F407VGT6"                 # Exact chip model
manufacturer = "STMicroelectronics"    # Manufacturer
board_url = "https://..."              # Board info URL
datasheet_url = "https://..."          # Datasheet URL
```

## `[target]` - Target Architecture (Optional)

```toml
[target]
arch = "arm"                # "arm", "riscv", "x86", "x86_64", "xtensa", "mips"
cpu = "cortex-m4"           # Specific CPU model
pointer_width = 32          # 16, 32, or 64
is_little_endian = true     # Byte order
features = ["fpu", "dsp"]   # Optional CPU features
```

## `[fpu]` - Floating Point (Optional)

```toml
[fpu]
has_fpu = true
fpu_type = "fpv4-sp-d16"   # ARM-specific FPU variant
soft_float = false          # Use hardware FPU
```

## `[boot]` - Boot Configuration

```toml
[boot]
entry_point = "_start"         # Required: Entry routine name
initial_sp = "0x20020000"      # Optional: Initial stack pointer
copy_data_to_ram = true        # Optional: Copy .data to RAM (default: true)
zero_bss = true                # Optional: Zero .bss (default: true)
bootloader_offset = "0x0000"   # Optional: Bootloader offset
```

## `[interrupts]` - Interrupts (Optional)

```toml
[interrupts]
vector_table_address = "0x08000000"  # Vector table location
num_interrupts = 82                   # Number of IRQ lines
supports_nested = true                # Nested interrupts supported?
```

## `[memory.regions]` - Physical Memory

Define physical memory regions:

```toml
[memory.regions]
flash = {
    start = "0x08000000",      # Required: Starting address (hex string)
    size = "1mib",             # Required: Size (b, kib, mib, gib)
    readonly = true,           # Optional: Read-only? (default: false)
    executable = true,         # Optional: Executable? (default: false)
    cacheable = true           # Optional: Cacheable? (default: true)
}

sram = {
    start = "0x20000000",
    size = "128kib",
    executable = false,
    cacheable = true
}

# Special regions
ccm = {
    start = "0x10000000",
    size = "64kib",
    cacheable = false          # Already fast
}

backup_sram = {
    start = "0x40024000",
    size = "4kib",
    battery_backed = true      # Survives power loss
}

peripheral = {
    start = "0x40000000",
    size = "512mib",
    mmio = true,               # Memory-mapped I/O
    executable = false,
    cacheable = false          # Never cache peripherals!
}
```

**Field Reference:**
- `start` (Required) - Starting address as hex string
- `size` (Required) - Size with unit: `"b"`, `"kib"`, `"mib"`, `"gib"`
- `readonly` (Optional, default: `false`) - ROM/flash?
- `executable` (Optional, default: `false`) - Code can run?
- `cacheable` (Optional, default: `true`) - CPU should cache?
- `mmio` (Optional, default: `false`) - Memory-mapped I/O?
- `battery_backed` (Optional, default: `false`) - Survives power loss?
- `shared` (Optional, default: `false`) - Shared between cores?

## `[memory.sections]` - Code/Data Placement

```toml
[memory.sections]
code = { region = "flash" }      # Executable code
rodata = { region = "flash" }    # Read-only data
```

## `[linker]` - Linker Configuration (Optional)

```toml
[linker]
min_alignment = 4
section_order = ["vector_table", "code", "rodata", "data", "bss"]
```

## `[memory.spaces]` - Runtime Memory Spaces

### Temporary Space (Required)

```toml
[memory.spaces]
temporary = {
    region = "sram",           # Required: Physical region name
    size = "16kib",            # Required: Size
    start = "0x20000000",      # Required: Starting address
    grows_downward = false     # Required: Growth direction
}
```

- `grows_downward = false` - Grows toward higher addresses
- `grows_downward = true` - Grows toward lower addresses (traditional)

### Persistent Space (Optional)

```toml
persistent = {
    region = "sram",
    size = "48kib",
    start = "0x20004000"
}
```

If not defined, the `global` keyword is disabled.

### Dynamic Space (Optional)

```toml
dynamic = {
    region = "sram",
    size = "64kib",
    start = "0x20010000"
}
```

If not defined (or if `persistent` is not defined), the `entity` keyword is disabled.

## `[memory.spaces.persistent]` - Advanced Layout (Optional)

```toml
[memory.spaces.persistent]
bss = { region = "sram", size = "32kib", start = "0x20004000" }
data = { region = "sram", size = "16kib", start = "0x2000C000", load_from = "flash" }
noinit = { region = "sram", size = "8kib", start = "0x20010000" }  # Optional
```

## `[atomics]` - Atomic Operations (Optional)

```toml
[atomics]
supports_atomic_8 = true
supports_atomic_16 = true
supports_atomic_32 = true
supports_atomic_64 = false
```

## `[multicore]` - Multi-Core (Optional)

```toml
[multicore]
num_cores = 2
core0_entry = "_start_core0"
core1_entry = "_start_core1"

shared_memory = {
    region = "sram",
    start = "0x20040000",
    size = "4kib"
}
```

---

## Common Patterns

### Pattern 1: Minimal Firmware (No Heap)

```toml
[memory.spaces]
temporary = { region = "sram", size = "8kib", start = "0x20000000", grows_downward = false }
persistent = { region = "sram", size = "24kib", start = "0x20002000" }
# No dynamic space - entity keyword disabled
```

### Pattern 2: Using Fast Core-Coupled Memory

```toml
[memory.regions]
flash = { start = "0x08000000", size = "1mib", readonly = true }
sram = { start = "0x20000000", size = "128kib" }
ccm = { start = "0x10000000", size = "64kib" }  # Fast memory

[memory.spaces]
temporary = { region = "sram", size = "16kib", start = "0x20000000", grows_downward = false }
persistent = { region = "sram", size = "48kib", start = "0x20004000" }
dynamic = { region = "ccm", size = "64kib", start = "0x10000000" }  # Heap in CCM!
```

### Pattern 3: Battery-Backed Persistent

```toml
[memory.regions]
sram = { start = "0x20000000", size = "128kib" }
backup_sram = { start = "0x40024000", size = "4kib", battery_backed = true }

[memory.spaces]
temporary = { region = "sram", size = "16kib", start = "0x20000000", grows_downward = false }
persistent = { region = "backup_sram", size = "4kib", start = "0x40024000" }  # Survives power loss!
dynamic = { region = "sram", size = "100kib", start = "0x20004000" }
```

### Pattern 4: Multi-Core System

```toml
[multicore]
num_cores = 2
core0_entry = "_start"
core1_entry = "_start_core1"

[memory.regions]
flash = { start = "0x10000000", size = "2mib", readonly = true }
sram = { start = "0x20000000", size = "264kib" }
sram_shared = { start = "0x20040000", size = "4kib", shared = true }

[memory.spaces]
temporary = { region = "sram", size = "32kib", start = "0x20000000", grows_downward = false }
persistent = { region = "sram", size = "128kib", start = "0x20008000" }
dynamic = { region = "sram", size = "100kib", start = "0x20028000" }
```

---

## Architecture Examples

### ARM Cortex-M4 (STM32F407)

```toml
[package]
name = "stm32f407-discovery"
chip = "STM32F407VGT6"

[target]
arch = "arm"
cpu = "cortex-m4"
pointer_width = 32
is_little_endian = true
features = ["fpu", "dsp"]

[fpu]
has_fpu = true
fpu_type = "fpv4-sp-d16"

[boot]
entry_point = "_start"
initial_sp = "0x20020000"

[memory.regions]
flash = { start = "0x08000000", size = "1mib", readonly = true, executable = true }
sram = { start = "0x20000000", size = "128kib" }
ccm = { start = "0x10000000", size = "64kib" }

[memory.sections]
code = { region = "flash" }
rodata = { region = "flash" }

[memory.spaces]
temporary = { region = "sram", size = "16kib", start = "0x20000000", grows_downward = false }
persistent = { region = "sram", size = "48kib", start = "0x20004000" }
dynamic = { region = "ccm", size = "64kib", start = "0x10000000" }
```

### RISC-V (SiFive FE310)

```toml
[package]
name = "sifive-hifive1-revb"
chip = "FE310-G002"

[target]
arch = "riscv"
cpu = "rv32imac"
pointer_width = 32
is_little_endian = true

[fpu]
has_fpu = false

[boot]
entry_point = "_start"

[memory.regions]
flash = { start = "0x20000000", size = "16mib", readonly = true, executable = true }
sram = { start = "0x80000000", size = "16kib" }

[memory.sections]
code = { region = "flash" }
rodata = { region = "flash" }

[memory.spaces]
temporary = { region = "sram", size = "4kib", start = "0x80000000", grows_downward = false }
persistent = { region = "sram", size = "4kib", start = "0x80001000" }
dynamic = { region = "sram", size = "8kib", start = "0x80002000" }
```

### Raspberry Pi Pico (RP2040)

```toml
[package]
name = "raspberry-pi-pico"
chip = "RP2040"

[target]
arch = "arm"
cpu = "cortex-m0plus"
pointer_width = 32
is_little_endian = true

[multicore]
num_cores = 2
core0_entry = "_start"
core1_entry = "_start_core1"

[boot]
entry_point = "_start"

[memory.regions]
flash = { start = "0x10000000", size = "2mib", readonly = true, executable = true }
sram = { start = "0x20000000", size = "264kib" }
sram_shared = { start = "0x20040000", size = "4kib", shared = true }

[memory.sections]
code = { region = "flash" }
rodata = { region = "flash" }

[memory.spaces]
temporary = { region = "sram", size = "32kib", start = "0x20000000", grows_downward = false }
persistent = { region = "sram", size = "128kib", start = "0x20008000" }
dynamic = { region = "sram", size = "100kib", start = "0x20028000" }
```

### ESP32-S3 (Xtensa)

```toml
[package]
name = "esp32-s3-devkitc"
chip = "ESP32-S3"

[target]
arch = "xtensa"
cpu = "lx7"
pointer_width = 32
is_little_endian = true

[multicore]
num_cores = 2

[boot]
entry_point = "_start"

[memory.regions]
# ESP32 has complex memory architecture
iram = { start = "0x40370000", size = "320kib", executable = true }
dram = { start = "0x3FC88000", size = "320kib" }
flash = { start = "0x42000000", size = "8mib", readonly = true }
rtc_fast = { start = "0x600FE000", size = "8kib", battery_backed = true }

[memory.sections]
code = { region = "iram" }   # Code can run from IRAM
rodata = { region = "flash" }

[memory.spaces]
temporary = { region = "dram", size = "32kib", start = "0x3FC88000", grows_downward = false }
persistent = { region = "dram", size = "128kib", start = "0x3FC90000" }
dynamic = { region = "dram", size = "160kib", start = "0x3FCB0000" }
```

---

# Part IV: Creating HAL Packages

## Why Create HAL Packages?

A HAL package is a **one-time expert effort** that benefits the entire community:

- **For experts:** Package your hardware knowledge once, share with everyone
- **For users:** Just reference a HAL package and start coding
- **For teams:** Standardize on tested, validated hardware configurations
- **For education:** Beginners can focus on learning RazorForge without hardware complexity

**The killer feature:** The same code runs on different hardware by just changing the HAL:

```bash
$ rf build --target stm32f4          # Test on dev board
$ rf build --target custom-pcb-v2    # Deploy to production
```

## Step-by-Step HAL Creation

### Step 1: Gather Hardware Information

You'll need the datasheet for your target hardware. Look for:

1. **Memory map** - Where is flash/RAM located?
2. **Memory sizes** - How much of each type?
3. **Architecture** - ARM Cortex-M4? RISC-V? x86?
4. **Special regions** - CCM, backup RAM, etc.
5. **Interrupt info** - How many interrupt lines?
6. **Boot process** - Where does execution start?

### Step 2: Create `declare.toml`

Start with the minimal template and add details from the datasheet. See [Part III](#part-iii-declaretoml-reference) for complete field reference.

### Step 3: Write `entry.rf`

Handle early initialization:

```razorforge
# target/entry.rf

@disable_name_mangling
@external("C")
routine _start() -> None {
    # 1. Initialize hardware (board-specific)
    hardware_init()

    # 2. Initialize dynamic allocator
    dynamic.initialize()

    # 3. Call user's main
    kernel_main()

    # 4. Halt if returns
    loop {}
}

routine hardware_init() {
    # Board-specific initialization
    # - Configure system clocks
    # - Enable peripheral clocks
    # - Initialize GPIO for LEDs, buttons
}

routine kernel_main() {
    # User implements this
}
```

### Step 4: Write `dynamic.rf` (if using dynamic space)

See [Part II: Writing dynamic.rf](#writing-dynamicrf) for examples.

### Step 5: Write `panic.rf`

```razorforge
# target/panic.rf

@[panic_handler]
routine on_fatal_error(message: Text8) -> None {
    # Board-specific error indication
    # Example: blink LED in error pattern
    loop {
        led_on()
        delay(100)
        led_off()
        delay(100)
    }
}
```

### Step 6: Document Your HAL

Create a `README.md` explaining:
- What hardware this supports
- Memory layout decisions you made
- Any special considerations
- Example usage

### Step 7: Test Thoroughly

Test with various programs to ensure:
- Memory spaces work correctly
- Allocator doesn't corrupt memory
- Panic handler provides useful feedback
- Startup code initializes hardware properly

---

## Distributing Your HAL

### Option 1: Git Repository

```bash
git clone https://github.com/razorforge-hals/stm32f407-discovery.git
cd my-project
cp -r ../stm32f407-discovery/target ./target
```

### Option 2: Package Manager (Future)

```toml
# razorforge.toml
[project]
name = "my-robot"
target = "stm32f407-discovery@1.2.0"
```

### Option 3: Monorepo of HALs

```
razorforge-targets/
├── stm32f407-discovery/
├── raspberry-pi-pico/
├── esp32-s3/
├── arduino-due/
└── ...
```

### HAL Package Structure

```
stm32f407-discovery/
├── target/
│   ├── declare.toml
│   ├── entry.rf
│   ├── dynamic.rf
│   └── panic.rf
├── README.md             # Documentation
├── LICENSE               # License file
└── examples/             # Optional: Example projects
    ├── blink/
    ├── serial/
    └── sensors/
```

---

# Part V: Reference

## Troubleshooting

### "Region 'xyz' not found"
- Check that the region name in `[memory.spaces]` matches a region in `[memory.regions]`

### "Memory spaces overlap"
- Verify that start + size of one space doesn't overlap with another
- Draw a memory map to visualize layout

### "Stack overflow"
- Increase `temporary` space size
- Check for large local variables or deep recursion

### "Out of memory in dynamic allocator"
- Increase `dynamic` space size
- Check for memory leaks in your code

### "`.data` section too large"
- Minimize initialized global variables
- Use `.bss` (zero-initialized) instead when possible
- Consider loading data from flash on demand

### "Bootloader not found" or "Entry point not found"
- Verify `entry_point` in `declare.toml` matches the routine name in `entry.rf`
- Check that `entry.rf` is in the `target/` directory

---

## Best Practices

### General

1. **Always consult the datasheet** - Memory addresses and sizes come from hardware documentation
2. **Check alignment requirements** - Some architectures require specific alignment for code/data
3. **Leave room for stack growth** - Don't pack memory spaces too tightly
4. **Use descriptive region names** - `ccm`, `backup_sram`, `peripheral` > `mem1`, `mem2`
5. **Document your choices** - Add comments explaining sizes/addresses
6. **Test on real hardware** - Emulators may not catch memory mapping errors
7. **Version your configurations** - Hardware revisions may have different memory layouts

### For HAL Authors

1. **Use descriptive names** - `stm32f407-discovery` not just `stm32`
2. **Version your HALs** - Hardware revisions happen
3. **Include examples** - Show how to blink an LED, use serial, etc.
4. **Document memory choices** - Explain why you allocated memory the way you did
5. **Test on real hardware** - Don't just check that it compiles
6. **Provide helpful panic** - Make debugging easier
7. **Link datasheets** - Help others understand your choices

### Memory Layout

- **Code/rodata → flash** - Almost always
- **Temporary/persistent/dynamic → RAM** - Almost always
- **Use CCM for dynamic if available** - Faster heap access
- **Use battery-backed RAM for critical persistent data** - Survives power loss
- **Never cache peripheral regions** - Will break MMIO

### Security Considerations

- **Mark peripheral regions as non-executable** - Prevent code execution from MMIO
- **Use read-only flash** - Prevent code modification
- **Separate stack and heap** - Prevent overflow corruption
- **Consider memory protection** - MPU on ARM, PMP on RISC-V

---

## Conclusion

RazorForge's freestanding mode provides a powerful, declarative approach to bare-metal programming. With just 3-4 simple files and one line in `project.toml`, you have complete control over your hardware:

- `project.toml` - Enable freestanding mode with `freestanding_mode = true`
- `target/declare.toml` - Define your memory layout
- `target/entry.rf` - Write your entry point
- `target/dynamic.rf` - Implement your allocator (optional)
- `target/panic.rf` - Handle fatal errors

The three-space memory model (`temporary`, `persistent`, `dynamic`) provides flexibility for systems from minimal firmware to complex operating systems. The compiler enforces constraints, disabling language features that require unavailable memory spaces.

**Hardware knowledge becomes a shareable asset.** An expert can package these files once, and thousands of developers can immediately start coding for that hardware.

This is systems programming made declarative, explicit, and enjoyable.
