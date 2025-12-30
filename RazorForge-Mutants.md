# Mutants in RazorForge

## Overview

A `mutant` is an **untagged union** - raw memory that can be interpreted as different types. Unlike `variant` which has
a runtime tag to identify the active case, mutants have no tag. You must track externally which interpretation is valid.

Mutants are **dangerous** and require `danger!` blocks for access. They exist for FFI, low-level memory manipulation,
and performance-critical code where the tag overhead is unacceptable.

## Mutant vs Variant

| Feature         | `variant`          | `mutant`                     |
|-----------------|--------------------|------------------------------|
| Runtime tag     | Yes                | No                           |
| Safe access     | Yes                | No (requires `danger!`)      |
| Empty cases     | Allowed            | Not allowed                  |
| Duplicate types | Allowed            | Not allowed                  |
| Memory overhead | Tag + largest case | Largest case only            |
| Use case        | Safe sum types     | FFI, memory reinterpretation |

## Syntax

```razorforge
mutant RawData {
    AS_INT: S32
    AS_FLOAT: F32
    AS_BYTES: ValueBytes<4>
}
```

Note: No trailing commas. Cases are separated by newlines.

## Rules

### Rule 1: All Cases Must Have a Type

Every mutant case must have an associated type. Empty cases are not allowed because without a tag, there's no way to
distinguish "nothing" from something else.

```razorforge
# COMPILE ERROR - empty case not allowed
mutant Bad {
    AS_INT: S32
    NONE            # Error: Mutant case 'NONE' must have an associated type
}

# VALID - all cases have types
mutant Good {
    AS_INT: S32
    AS_FLOAT: F32
}
```

### Rule 2: All Types Must Be Unique

Since the type IS the discriminator in a mutant (memory reinterpretation), having duplicate types would be redundant.
Each case must have a distinct type.

```razorforge
# COMPILE ERROR - duplicate type
mutant Bad {
    AS_INT: S32
    AS_NUMBER: S32  # Error: type 'S32' already used by case 'AS_INT'
}

# VALID - all types are unique
mutant Good {
    AS_SIGNED: S32
    AS_UNSIGNED: U32
    AS_FLOAT: F32
}
```

## Usage with danger! Blocks

Mutants require `danger!` blocks for access because you're reinterpreting raw memory:

```razorforge
mutant IntFloat {
    AS_INT: S32
    AS_FLOAT: F32
}

routine example() {
    # Create mutant with initial interpretation
    danger! {
        var data = IntFloat.AS_INT(0x3F800000s32)

        # Reinterpret as float (this is the IEEE 754 representation of 1.0)
        let float_val = data.AS_FLOAT
        show(f"As float: {float_val}")  # Output: 1.0

        # Reinterpret as int
        let int_val = data.AS_INT
        show(f"As int: {int_val}")      # Output: 1065353216
    }
}
```

## Memory Layout

Mutants use the size of the largest case with no tag overhead:

```razorforge
mutant Compact {
    AS_BYTE: Byte     # 1 byte
    AS_INT: S32       # 4 bytes
    AS_LONG: S64      # 8 bytes
}

# Total size: 8 bytes (largest case, no tag)
```

Compare to variant:

```razorforge
variant Tagged {
    AS_BYTE: Byte     # 1 byte
    AS_INT: S32       # 4 bytes
    AS_LONG: S64      # 8 bytes
}

# Total size: 9 bytes (8 bytes + 1 byte tag)
```

## FFI Use Case

Mutants are primarily useful for C interop where unions are common:

```c
// C union
union Value {
    int as_int;
    float as_float;
    char as_bytes[4];
};
```

```razorforge
# RazorForge equivalent
mutant Value {
    AS_INT: S32
    AS_FLOAT: F32
    AS_BYTES: ValueBytes<4>
}

imported("C") routine get_value() -> Value

routine use_c_value() {
    danger! {
        let val = get_value()
        # Caller must know which interpretation is valid
        let int_val = val.AS_INT
    }
}
```

## Why These Rules?

### Why no empty cases?

In a `variant`, the tag distinguishes cases:

```razorforge
variant Maybe<T> {
    SOME: T
    NONE      # Tag says "this is NONE"
}
```

In a `mutant`, there's no tag. An empty case would be indistinguishable from uninitialized memory or any other case.
It's meaningless.

### Why unique types?

The type is how you interpret the memory. If two cases have the same type, they're accessing the same memory in the same
way - there's no difference. The case names are just aliases, so duplicates add nothing.

```razorforge
# These would be functionally identical:
mutant Pointless {
    AS_INT: S32      # Interprets memory as S32
    AS_NUMBER: S32   # Also interprets memory as S32 - what's the point?
}
```

## Best Practices

1. **Prefer variant** unless you have a specific need for untagged unions
2. **Use for FFI** when matching C union layouts
3. **Document the protocol** - caller must track which case is active
4. **Keep it small** - mutants should have few cases
5. **Use meaningful names** - case names should indicate the interpretation

## API Reference

### Basic Operations

#### mutant.set_member(union, member_name, value)

Sets the value of a specific member. **Invalidates all other members**.

```razorforge
danger! {
    mutant IpAddress {
        AS_IPV4: ValueList<Byte, 4>
        AS_U32: U32
    }

    let ip = IpAddress()
    mutant.set_member(ip, "AS_IPV4", [192, 168, 1, 1])

    # Now AS_U32 contains the bit pattern of the IPv4 address
    let as_number = mutant.get_member<U32>(ip, "AS_U32")
}
```

#### mutant.get_member<T>(union, member_name) -> T

Reads a member value **without any validation**. You must ensure the correct member is active.

```razorforge
danger! {
    # SAFE: Reading the member we just set
    let correct = mutant.get_member<S32>(num, "AS_INT")

    # UNSAFE: Reading a different member than we set
    let garbage = mutant.get_member<F32>(num, "AS_FLOAT")  # Undefined behavior!
}
```

#### mutant.get_size<T>() -> MemorySize

Returns the size of a mutant type (size of largest member).

```razorforge
danger! {
    let size = mutant.get_size<NumberUnion>()
    # Returns: 4b—largest member is 4 bytes
}
```

#### mutant.get_alignment<T>() -> MemorySize

Returns the alignment requirement of a mutant type.

```razorforge
danger! {
    let align = mutant.get_alignment<NumberUnion>()
    # Returns: 4b—strictest alignment requirement
}
```

### Inspection Operations

#### mutant.get_members<T>() -> List<MemberInfo>

Returns information about all members in a mutant type.

```razorforge
danger! {
    let members = mutant.get_members<NumberUnion>()
    for member in members {
        show("Member: {member.name}, Type: {member.type}, Size: {member.size}")
    }
    # Output:
    # Member: as_int, Type: S32, Size: 4
    # Member: as_float, Type: F32, Size: 4
    # Member: as_bytes, Type: FixedList<Byte, 4>, Size: 4
}
```

#### mutant.get_largest_member<T>() -> MemberInfo

Returns information about the largest member (determines union size).

```razorforge
danger! {
    let largest = mutant.get_largest_member<NumberUnion>()
    show("Largest member: {largest.name} ({largest.size} bytes)")
}
```

### Bit Manipulation

#### mutant.copy_bits(src, dest)

Copies the raw bit pattern from one mutant to another of the same type.

```razorforge
danger! {
    let source = NumberUnion()
    let target = NumberUnion()

    mutant.set_member(source, "AS_INT", 42)
    mutant.copy_bits(source, target)

    # target now has the same bit pattern as source
    let copied_int = mutant.get_member<S32>(target, "AS_INT")  # 42
}
```

#### mutant.zero_memory(union)

Fills the mutant with zero bytes.

```razorforge
danger! {
    mutant.zero_memory(num)
    let zero_int = mutant.get_member<S32>(num, "AS_INT")  # 0
}
```

#### mutant.get_raw_bytes(union) -> ValueList<Byte>

Returns the raw byte representation of the mutant.

```razorforge
danger! {
    mutant.set_member(num, "AS_INT", 0x12345678)
    let bytes = mutant.get_raw_bytes(num)
    # Returns: ValueList<Byte>([0x78, 0x56, 0x34, 0x12]) (little-endian)
}
```

#### mutant.set_raw_bytes(union, bytes: ValueList<Byte>)

Sets the mutant from raw bytes.

```razorforge
danger! {
    let raw_data: ValueList<Byte> = [0xFF, 0xFF, 0xFF, 0xFF]
    mutant.set_raw_bytes(num, raw_data)
    let result = mutant.get_member<S32>(num, "AS_INT")  # -1 (all bits set)
}
```

## Common Use Cases

### C FFI Integration

```razorforge
# Matching C union from external library
danger! {
    # C code: union value { int i; float f; char bytes[4]; };
    mutant CValue {
        I: S32
        F: F32
        BYTES: ValueList<Byte, 4>
    }

    routine call_c_function(val: CValue) {
        # Pass to C function that expects exact union layout
        external.c_function_taking_union(val)
    }
}
```

### Bit Pattern Inspection

```razorforge
danger! {
    mutant FloatBits {
        AS_FLOAT: F32
        AS_INT: S32
        AS_BYTES: ValueList<Byte, 4>
    }

    routine inspect_float(f: F32) {
        let bits = FloatBits()
        mutant.set_member(bits, "AS_FLOAT", f)

        let int_view = mutant.get_member<S32>(bits, "AS_INT")
        let bytes = mutant.get_member<ValueList<Byte, 4>>(bits, "AS_BYTES")

        show("Float {f} as int: {int_view}")
        show("As bytes: {bytes}")
    }
}
```

### Network Protocol Parsing

```razorforge
danger! {
    mutant PacketHeader {
        AS_STRUCT: PacketStruct
        AS_BYTES: ValueList<Byte, 20>
    }

    record PacketStruct {
        version: Byte
        type: Byte
        length: U16
        checksum: U32
        payload: ValueList<Byte, 12>
    }

    routine parse_packet(raw_bytes: ValueList<Byte, 20>) -> PacketStruct {
        let header = PacketHeader()
        mutant.set_member(header, "AS_BYTES", raw_bytes)
        return mutant.get_member<PacketStruct>(header, "AS_STRUCT")
    }
}
```

## Safety Guidelines

### ✅ Safe Practices

1. **Document active member**: Always track which member was last set
2. **Use type-safe wrappers**: Wrap mutants in safe interfaces
3. **Validate before use**: Check data validity after reading
4. **Single responsibility**: Each mutant should have one clear purpose

```razorforge
# Safe wrapper around mutant
entity SafeNumberUnion {
    private var data: NumberUnion
    private var active_member: Text

    routine set_int(value: S32) {
        danger! {
            mutant.set_member(me.data, "AS_INT", value)
        }
        me.active_member = "AS_INT"
    }

    routine get_int!() -> S32 {
        if me.active_member == "AS_INT" {
            danger! {
                return mutant.get_member<S32>(me.data, "AS_INT")
            }
        } else {
            absent
        }
    }
}
```

### ❌ Dangerous Practices

1. **Mixed member access**: Reading different member than you set
2. **Uninitialized access**: Reading before setting any member
3. **Size mismatches**: Assuming members are same size
4. **Concurrent access**: Multiple threads accessing same mutant

```razorforge
# DANGEROUS—DO NOT DO THIS
danger! {
    let bad = NumberUnion()
    mutant.set_member(bad, "AS_INT", 42)

    # UNDEFINED BEHAVIOR—reading float representation of integer
    let garbage = mutant.get_member<F32>(bad, "AS_FLOAT")

    # ALSO BAD—uninitialized access
    let uninitialized = NumberUnion()
    let random = mutant.get_member<S32>(uninitialized, "AS_INT")  # Random memory!
}
```

## Performance Characteristics

| Operation      | Cost    | Notes               |
|----------------|---------|---------------------|
| **set_member** | Zero    | Direct memory write |
| **get_member** | Zero    | Direct memory read  |
| **copy_bits**  | Minimal | Single memcpy       |
| **Validation** | None    | No safety checks    |

Mutants provide **maximum performance** at the cost of **zero safety**.

## Debugging Mutants

```razorforge
danger! {
    # Debug utilities for tracking mutant state
    mutant.debug_print_hex(union)              # Print as hex dump
    mutant.debug_print_all_members(union)      # Show all interpretations
    mutant.validate_member_access(union, "member")  # Check if access is "sane"
}
```

Example debug output:

```
NumberUnion @ 0x7fff5fbff6bc:
  Hex: 2A 00 00 00
  as_int: 42
  as_float: 5.88e-44 (likely garbage)
  as_bytes: ValueList<Byte> [42, 0, 0, 0]
```

## Security Implications

Mutants can create serious security vulnerabilities:

### Type Confusion Attacks

```razorforge
danger! {
    mutant Exploit {
        SAFE_VALUE: S32
        FUNCTION_POINTER: UAddr  # Pointer to function
    }

    let attack = Exploit()
    mutant.set_member(attack, "SAFE_VALUE", 42)

    # Attacker controls safe_value, reads as function pointer
    let evil_ptr = mutant.get_member<UAddr>(attack, "FUNCTION_POINTER")
    # Could jump to arbitrary code!
}
```

### Buffer Overflow via Size Confusion

```razorforge
danger! {
    mutant SizeConfusion {
        SMALL_BUFFER: ValueList<Byte, 4>
        LARGE_BUFFER: ValueList<Byte, 1024>
    }

    # Set small buffer
    mutant.set_member(data, "SMALL_BUFFER", ValueList<Byte> [1, 2, 3, 4])

    # Read as large buffer—accesses memory beyond bounds!
    let overflow = mutant.get_member<ValueList<Byte, 1024>>(data, "LARGE_BUFFER")
}
```

## Comparison with Other Languages

| Language       | Union Type               | Safety         | Performance | Use Cases              |
|----------------|--------------------------|----------------|-------------|------------------------|
| **RazorForge** | `mutant` (danger!)       | None           | Maximum     | FFI, bit manipulation  |
| **C/C++**      | `union`                  | None           | Maximum     | System programming     |
| **Rust**       | `union` (unsafe)         | Manual         | Maximum     | FFI, performance       |
| **C#**         | `struct` + `FieldOffset` | Runtime checks | Good        | Interop                |
| **Go**         | No unions                | N/A            | N/A         | Use interfaces instead |

## When NOT to Use Mutants

❌ **Almost always**—consider these alternatives first:

```razorforge
# Instead of mutant for bit manipulation:
# Use bitwise operations on integers:
let packed = (U32(r)) << 24 | (U32(g)) << 16 | (U32(b)) << 8 | (U32(a))

# Instead of mutant for serialization:
# Use proper serialization libraries
```

## When Mutants ARE Justified

✅ **Only when necessary**:

1. **Exact C FFI matching**—C library requires specific union layout
2. **Performance-critical bit manipulation**—Hot loops where every cycle counts
3. **Memory-constrained systems**—Embedded where every byte matters
4. **Legacy protocol compatibility**—Must match existing binary formats

## Migration Strategy

If you have mutant code, consider safer alternatives:

```razorforge
# Before (mutant):
danger! {
    mutant IpAddress {
        AS_BYTES: ValueList<Byte, 4>
        AS_U32: U32
    }
}

# After (safe record):
record IpAddress {
    bytes: ValueList<Byte, 4>
}
routine U32.__create__(from: IpAddress) -> U32 {
    return U32(from[0]) << 24 |
           U32(from[1]) << 16 |
           U32(from[2]) << 8 |
           U32(from[3])
}
routine IpAddress.__create__(from: U32) -> IpAddress {
    return IpAddress([
        Byte(from >> 24),
        Byte(from >> 16),
        Byte(from >> 8),
        Byte(from)
    ])
}
```

## See Also

- [RazorForge Variants](RazorForge-Variants.md) - Safe tagged unions
- [RazorForge Danger Blocks](RazorForge-Danger-Blocks.md) - Unsafe code regions
- [RazorForge C Subsystem](RazorForge-C-Subsystem.md) - C interop
- [RazorForge Data Types](RazorForge-Data-Types.md) - Overview of the type system
- [RazorForge Reality Bender](RazorForge-Reality-Bender.md) - Other dangerous operations
