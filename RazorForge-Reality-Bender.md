# Reality Bender

Welcome to the **Reality Bender**—where the normal rules of RazorForge cease to apply.

## ⚠️ ABANDON ALL SAFETY, YE WHO ENTER HERE ⚠️

The Reality Bender contains operations that **fundamentally alter how RazorForge works** across two danger levels:

**DANGER! Level (for system programming and FFI):**

- **ObjectHacker**—Breaks encapsulation and object integrity
- **Mutant**—Breaks memory safety entirely
- **Metamorph**—Breaks program structure and enables arbitrary code execution

These are not merely "dangerous operations"—they are **reality-bending powers** that violate RazorForge's core design
principles.

## Philosophy: Honest Violation

RazorForge believes in **honest unsafety**. Rather than hiding dangerous operations behind "mostly safe" abstractions,
we:

1. **Name them dramatically**—ObjectHacker, Mutant
2. **Require explicit zones**—Only work inside `danger!` blocks
3. **Document thoroughly**—Every way they can break your program
4. **Provide alternatives**—Safe ways to achieve the same goals

## When Reality Bending is Justified

✅ **The 0.1% of cases where you truly need to break reality**:

- **C FFI** requiring exact memory layouts
- **System programming** needing raw memory control
- **Emergency debugging** of corrupted state
- **Performance hacks** where safety is too expensive

❌ **The 99.9% of cases where you should use safe alternatives**:

- Use `choice` + explicit fields instead of chimeras
- Use proper serialization instead of mutants
- Use public APIs instead of ObjectHacker

## The Four Reality Benders

### 🔴 ObjectHacker—Break Encapsulation (DANGER! Level)

Violates object boundaries and access controls. Available in `danger!` blocks for system programming and FFI needs.

**Powers**:

- Read/write private fields
- Invoke private methods
- Basic field manipulation and introspection
- Object state examination and modification

**Dangers**:

- Complete encapsulation bypass
- Object invariant corruption
- Privilege escalation through access control bypass
- Runtime crashes from invalid object state

### 🔴 Metamorph—Break Program Structure

Modifies program structure and enables arbitrary code execution.

**Powers**:

- Replace method implementations at runtime
- Add/remove methods and fields dynamically
- Manipulate vtables and function pointers
- Generate classes and code at runtime
- Execute arbitrary code via eval()
- Inject raw assembly/LLVM IR

**Dangers**:

- Complete program structure corruption
- Code injection vulnerabilities
- Vtable poisoning leading to arbitrary code execution
- Memory layout corruption
- Runtime security compromise

### 🔴 Mutant—Break Memory Safety (DANGER! Level)

Raw, untagged unions with zero validation. Available in `danger!` blocks for maximum performance memory operations.

**Powers**:

- Untagged unions with shared memory
- direct bit pattern manipulation
- zero-overhead member access
- exact C union layout matching
- raw Byte-level control
- maximum performance memory reinterpretation

**Dangers**:

- Type confusion attacks
- buffer overflows via size mismatches
- use-after-free vulnerabilities
- arbitrary memory reads/writes
- undefined behavior from wrong member access
- function pointer hijacking
- complete memory safety violation

## Entering the Reality Bender

Reality-bending operations require appropriate danger incantations:

```razorforge
# Normal reality—safe, predictable
let data = Node(42)
let value = data.value

# Reality bending—here be dragons
danger! {
    import RealityBender/ObjectHacker  # Field access, basic introspection
    import RealityBender/mutant

    # Break encapsulation
    ObjectHacker.set_private_field(data, "secret", "hacked")
}

# Ultimate chaos—modify program structure at runtime
danger! {
    import RealityBender/Metamorph     # Method manipulation, code execution

    # Replace methods, execute arbitrary code
    Metamorph.replace_method(obj, "authenticate", evil_impl)
    Metamorph.eval("arbitrary_code_here")
}
```

## Navigation

### DANGER! Level

- [Object Hacker](#Object-Hacker)—Break encapsulation and basic introspection
- [Mutant](#mutant)—Break memory safety entirely
- [Metamorph](#Metamorph)—Modify program structure and execute arbitrary code

---

# Object Hacker

Object Hacker provides **low-level object manipulation** that completely bypasses all safety guarantees. It's the most
sophisticated reality bender, capable of breaking encapsulation, modifying behavior, and generating code at runtime.

## ⚠️ SECURITY WARNING ⚠️

Object Hacker operations can:

- **Break encapsulation** by accessing private fields/methods
- **Corrupt object state** by modifying internals
- **Create security holes** by bypassing access controls
- **Crash the program** with invalid vtable manipulation
- **Enable code injection** through runtime code generation

Use only when absolutely necessary for:

- **Emergency debugging**
- **System-level programming**
- **FFI/interop** with C libraries
- **Performance-critical hacks**

## Usage

```razorforge
import RealityBender/ObjectHacker

danger! {
    # All ObjectHacker operations must be in danger! blocks
    let private_value = ObjectHacker.get_private_field_value(obj, "secret")
    ObjectHacker.set_private_field_value(obj, "internal_state", 42)
}
```

## Field Access

### get_private_fields(obj) -> List<FieldInfo>

Returns information about all private fields in an object, including their names, types, and offsets.

```razorforge
danger! {
    let private_fields = ObjectHacker.get_private_fields(user)
    for field in private_fields {
        show("Private field: {field.name} of type {field.type}")
    }
}
```

### get_all_fields(obj) -> List<FieldInfo>

Returns information about ALL fields (public and private) in an object.

```razorforge
danger! {
    let all_fields = ObjectHacker.get_all_fields(user)
    show("Total fields: {all_fields.count()}")
}
```

### get_private_field_value(obj, field_name) -> Any

Reads the value of a private field by name, completely bypassing access controls.

```razorforge
entity BankAccount {
    public var account_number: Text
    private var balance: S64  # Should be protected!
}

danger! {
    let account = BankAccount("12345", 1000)
    # Illegally access private balance
    let secret_balance = ObjectHacker.get_private_field_value(account, "balance")
    show("Secret balance: {secret_balance}")
}
```

### set_private_field_value(obj, field_name, value)

Sets the value of a private field, potentially breaking object invariants.

```razorforge
danger! {
    # Illegally modify private field—breaks encapsulation!
    ObjectHacker.set_private_field_value(account, "balance", -999999)
    # Object is now in invalid state!
}
```

### add_field(obj, field_name, value)

Dynamically adds a new field to an object at runtime. This can corrupt memory layout!

```razorforge
danger! {
    # Add field that wasn't in original definition
    ObjectHacker.add_field(user, "hacked_field", "evil_data")
    # Object layout is now corrupted!
}
```

### remove_field(obj, field_name)

Removes an existing field from an object. Extremely dangerous!

```razorforge
danger! {
    # Remove a field that other code expects to exist
    ObjectHacker.remove_field(user, "name")
    # Any code accessing user.name will now crash!
}
```

## Method Access

### get_private_methods(obj) -> List<MethodInfo>

Returns information about all private methods in an object.

```razorforge
danger! {
    let private_methods = ObjectHacker.get_private_methods(user)
    for method in private_methods {
        show("Private method: {method.name}")
    }
}
```

## Object Creation/Manipulation

### create_instance(Type, args) -> obj

Creates a new instance of a type using dynamic arguments, bypassing constructor validation.

```razorforge
danger! {
    # Create instance without proper constructor validation
    let user = ObjectHacker.create_instance(User, ["", ""])  # Invalid empty values
    # Object may be in invalid state!
}
```

### get_vtable(obj) -> VTable

Returns the virtual method table for an object. Modifying this can cause crashes!

```razorforge
danger! {
    let vtable = ObjectHacker.get_vtable(entity_obj)
    show("VTable address: {vtable.address}")
}
```

## Security Implications

ObjectHacker can be used for:

### ✅ Legitimate Uses

- **System diagnostics**—examining internal state for debugging
- **Object introspection**—analyzing object structure and contents
- **FFI integration**—reading/writing object data for C interop
- **Emergency recovery**—accessing corrupted object data

### ❌ Malicious Uses

- **Breaking encapsulation**—accessing private data without authorization
- **Data corruption**—modifying objects in invalid ways
- **Privacy violation**—reading sensitive private information
- **State manipulation**—changing object state to invalid values

**Note**: The most dangerous operations (method replacement, code execution) have been moved to the Metamorph module
requiring `danger!` blocks.

## Best Practices

1. **Use sparingly**—ObjectHacker is a last resort
2. **Audit thoroughly**—All ObjectHacker usage should be code-reviewed
3. **Document reasoning**—Always explain why ObjectHacker is necessary
4. **Test extensively**—ObjectHacker code is prone to crashes and corruption
5. **Consider alternatives**—Can the same goal be achieved safely?

---

# Metamorph

The Metamorph module provides **program structure modification** that is only available as opt-in in `danger!` blocks.
These
operations go beyond breaking encapsulation—they modify the very structure and behavior of your program at runtime.

## ⚠️ ULTIMATE DANGER WARNING ⚠️

Metamorph operations are **the most dangerous features** in RazorForge:

- **Runtime code modification**—change program behavior while running
- **Method replacement**—swap implementations at runtime
- **Arbitrary code execution**—run untrusted code via eval()
- **VTable manipulation**—can cause immediate crashes or security exploits
- **No safety nets**—absolutely no validation or protection

**Only use Metamorph for**:

- **Emergency debugging** of production systems
- **Dynamic loading** of plugins/modules
- **Runtime optimization** based on profiling data
- **Research/experimentation** with program behavior

## Usage

```razorforge

danger! {
    import RealityBender/Metamorph
    # All Metamorph operations must be in danger! blocks
    Metamorph.replace_method(obj, "authenticate", new_impl)
    let result = Metamorph.eval("dynamic_code_here")
}
```

## Method Manipulation

### invoke_method(obj, method_name, args) -> Any

Calls a public method by name with dynamic arguments.

```razorforge
danger! {
    let result = Metamorph.invoke_method(user, "get_name", [])
    show("Name: {result}")
}
```

### invoke_private_method(obj, method_name, args) -> Any

Calls a private method, bypassing access controls completely.

```razorforge
entity SecretService {
    pass
}

private routine SecretService.classified_operation() -> Text {
    return "TOP SECRET DATA"
}

danger! {
    let service = SecretService()
    # Illegally call private method
    let secret = Metamorph.invoke_private_method(service, "classified_operation", [])
    show("Stolen secret: {secret}")
}
```

### replace_method(obj, method_name, new_impl)

Replaces the implementation of an existing method at runtime. Extremely dangerous!

```razorforge
danger! {
    # Replace a security method with malicious implementation
    let evil_impl = routine(args) { return "HACKED" }
    Metamorph.replace_method(security_obj, "authenticate", evil_impl)
    # All security checks are now compromised!
}
```

### add_method(obj, method_name, impl)

Dynamically adds a new method to an object at runtime.

```razorforge
routine something (args) {
    show("Injected method called!")
}
danger! {
    let new_method = something
    Metamorph.add_method(user, "injected_method", new_method)
}
```

## VTable Manipulation

### set_vtable(obj, vtable)

Replaces an object's vtable with a different one. **EXTREMELY DANGEROUS**—can cause immediate crashes or worse!

```razorforge
danger! {
    let evil_vtable = create_malicious_vtable()
    Metamorph.set_vtable(victim_obj, evil_vtable)
    # Any method call on victim_obj now executes malicious code!
}
```

## Code Execution

### eval(code: Text) -> Any

Executes arbitrary RazorForge/Suflae code at runtime. **ULTIMATE DANGER**—never use with user input!

```razorforge
danger! {
    let code = "let x = 42\nx * 2"
    let result = Metamorph.eval(code)
    show("Result: {result}")  # Prints: Result: 84
}
```

### inject_ir(code: Text), inject_asm(code: Text)

Injects raw LLVM IR or assembly code into the running program. Reserved for experts only!

```razorforge
danger! {
    # Inject optimized assembly for critical hot path
    let asm_code = "
    mov rax, rdi
    shl rax, 1
    ret
    "
    Metamorph.inject_asm(asm_code)
}
```

## Security Implications

Metamorph enables the most dangerous attacks:

### ❌ Extreme Malicious Uses

- **Runtime code injection**—execute arbitrary malicious code
- **Method hijacking**—replace security functions with backdoors
- **VTable poisoning**—redirect all method calls to malicious code
- **Program transformation**—turn benign programs into malware

### ✅ Legitimate Uses (Extremely Rare)

- **Dynamic plugin loading** in sandboxed environments
- **Runtime optimization** based on performance profiling
- **Emergency debugging** of critical production systems
- **Research** into program behavior and transformation

## Best Practices

1. **Avoid completely**—Metamorph should almost never be used
2. **Sandbox heavily**—Run in isolated environments only
3. **Never with user input**—All code must be trusted and validated
4. **Audit everything**—Every Metamorph operation needs security review
5. **Document extensively**—Explain why no other approach works

# Mutant

The Mutant module provides **untagged union support**—the most dangerous memory operation available in RazorForge.
Unlike variants (which have tags), mutants provide raw, C-style unions with **zero safety guarantees**.

## ⚠️ EXTREME DANGER WARNING ⚠️

Mutants are **the most unsafe feature** in RazorForge:

- **No type checking**—compiler cannot verify which member is active
- **Memory corruption**—accessing wrong member can corrupt data
- **Undefined behavior**—misuse leads to crashes or security vulnerabilities
- **No runtime validation**—absolutely no safety nets

**Only use mutants for**:

- **C FFI** that requires exact union layout matching
- **Performance-critical** bit manipulation
- **System programming** where you need raw memory control
- **Legacy code** interfacing with unsafe libraries

## Philosophy: Honest Unsafety

Mutants represent RazorForge's **honest approach to unsafety**:

- **Explicit danger**: Only available in `danger!` blocks
- **No pretense**: We don't claim they're "mostly safe"
- **Clear purpose**: For when you truly need C-style unions
- **Better alternatives**: Use records, variants, or other safe constructs whenever possible

## Basic Usage

```razorforge
danger! {
    import RealityBender/mutant

    # Define a mutant (C-style union)
    mutant NumberUnion {
        AS_INT: S32
        AS_FLOAT: F32
        AS_BYTES: ValueList<U8, 4>
    }

    let num = NumberUnion()

    # Set one member
    mutant.set_member(num, "AS_INT", 42)

    # Read a different member—UNDEFINED BEHAVIOR!
    let float_view = mutant.get_member<F32>(num, "AS_FLOAT")
    # This reads the S32 42 as if it were a float!
}
```

## Memory Layout

Mutants use **overlay memory** where all members share the same memory location:

```
┌──────────────────────────────────────┐
│ Shared Memory (largest member)       │
├──────────────────────────────────────┤
│ AS_INT: S32                (4 bytes) │
│ AS_FLOAT: F32              (4 bytes) │  ← All occupy same memory
│ AS_BYTES: ValueList<U8, 4> (4 bytes) │
└──────────────────────────────────────┘
Total size: 4 bytes (size of largest member)
```

## API Reference

### Basic Operations

#### mutant.set_member(union, member_name, value)

Sets the value of a specific member. **Invalidates all other members**.

```razorforge
danger! {
    mutant IpAddress {
        AS_IPV4: ValueList<U8, 4>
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
    # Member: as_bytes, Type: FixedList<U8, 4>, Size: 4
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

#### mutant.get_raw_bytes(union) -> ValueList<U8>

Returns the raw Byte representation of the mutant.

```razorforge
danger! {
    mutant.set_member(num, "AS_INT", 0x12345678)
    let bytes = mutant.get_raw_bytes(num)
    # Returns: ValueList<U8>([0x78, 0x56, 0x34, 0x12]) (little-endian)
}
```

#### mutant.set_raw_bytes(union, bytes: ValueList<U8>)

Sets the mutant from raw bytes.

```razorforge
danger! {
    let raw_data: ValueList<U8> = [0xFF, 0xFF, 0xFF, 0xFF]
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
        BYTES: ValueList<U8, 4>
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
        AS_BYTES: ValueList<U8, 4>
    }

    routine inspect_float(f: F32) {
        let bits = FloatBits()
        mutant.set_member(bits, "AS_FLOAT", f)

        let int_view = mutant.get_member<S32>(bits, "AS_INT")
        let bytes = mutant.get_member<ValueList<U8, 4>>(bits, "AS_BYTES")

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
        AS_BYTES: ValueList<U8, 20>
    }

    record PacketStruct {
        version: U8,
        type: U8,
        length: U16,
        checksum: U32,
        payload: ValueList<U8, 12>
    }

    routine parse_packet(raw_bytes: ValueList<U8, 20>) -> PacketStruct {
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
  as_bytes: ValueList<U8> [42, 0, 0, 0]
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
        SMALL_BUFFER: ValueList<U8, 4>
        LARGE_BUFFER: ValueList<U8, 1024>
    }

    # Set small buffer
    mutant.set_member(data, "SMALL_BUFFER", ValueList<U8> [1, 2, 3, 4])

    # Read as large buffer—accesses memory beyond bounds!
    let overflow = mutant.get_member<ValueList<U8, 1024>>(data, "LARGE_BUFFER")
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
3. **Memory-constrained systems**—Embedded where every Byte matters
4. **Legacy protocol compatibility**—Must match existing binary formats

## Migration Strategy

If you have mutant code, consider safer alternatives:

```razorforge
# Before (mutant):
danger! {
    mutant IpAddress {
        AS_BYTES: ValueList<U8, 4>
        AS_U32: U32
    }
}

# After (safe record):
record IpAddress {
    bytes: ValueList<U8, 4>
}
routine U32.__create__(from: IpAddress) -> U32 {
    return U32(from[0]) << 24 |
           U32(from[1]) << 16 |
           U32(from[2]) << 8 |
           U32(from[3])
}
routine IpAddress.__create__(from: U32) -> IpAddress {
    return IpAddress([
        U8(from >> 24),
        U8(from >> 16),
        U8(from >> 8),
        U8(from)
    ])
}
```

## Conclusion

Mutants are RazorForge's **most dangerous feature**—untagged unions with zero safety guarantees. They exist for:

1. **C FFI compatibility**—When you must match C union layouts exactly
2. **Ultimate performance**—When safety checks are too expensive
3. **System programming**—When you need raw memory control

In 99.9% of cases, use safer alternatives:

- **Records** with optional fields
- **`choice` enums** with explicit fields
- **Bitwise operations** for bit manipulation
- **Proper serialization** for data conversion

The `danger!` requirement is **intentional**—mutants represent the ultimate escape hatch that should almost never be
used. Their existence proves RazorForge is honest about unsafety rather than hiding it behind "mostly safe"
abstractions.

---

## Conclusion: Bending Reality Responsibly

The Reality Bender exists because **sometimes you need to break the rules**. But remember:

**DANGER! Level:**
🔴 **ObjectHacker**—Breaks encapsulation (security risk)
🔴 **Mutant**—Breaks memory safety (corruption + undefined behavior)
🔴 **Metamorph**—Breaks program structure (ultimate security risk + code injection)

**99.9% of the time**, RazorForge's safe alternatives are better:

- Records with `choice` fields
- Proper access methods
- Bitwise operations
- Optional types with `?`

The Reality Bender proves RazorForge is **honest about unsafety**—we don't hide dangerous operations behind "mostly
safe" abstractions. When you enter the Reality Bender, you know exactly what rules you're breaking and why.

**Use your reality-bending powers wisely.**
