# Reality Bender

Welcome to the **Reality Bender**—where the normal rules of RazorForge cease to apply.

## ⚠️ ABANDON ALL SAFETY, YE WHO ENTER HERE ⚠️

The Reality Bender contains operations that **fundamentally alter how RazorForge works** across two danger levels:

**DANGER! Level (for system programming and FFI):**
- **ObjectHacker**—Breaks encapsulation and object integrity
- **Chimera**—Breaks compile-time type safety
- **Mutant**—Breaks memory safety entirely

**MAYHEM! Level (for ultimate unsafe operations):**
- **Metamorph**—Breaks program structure and enables arbitrary code execution

These are not merely "dangerous operations"—they are **reality-bending powers** that violate RazorForge's core design
principles.

## Philosophy: Honest Violation

RazorForge believes in **honest unsafety**. Rather than hiding dangerous operations behind "mostly safe" abstractions,
we:

1. **Name them dramatically**—ObjectHacker, Chimera, Mutant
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

### 🔴 Metamorph—Break Program Structure (MAYHEM! Level)

Modifies program structure and enables arbitrary code execution. Only available in `mayhem!` blocks for ultimate unsafe operations.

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

### 🟡 Chimera—Break Compile-Time Safety (DANGER! Level)

Forces runtime type checking where compile-time checking should suffice. Available in `danger!` blocks for type-unsafe operations.

**Powers**: 
- Rust-style tagged unions with `entity`s
- exhaustive pattern matching
- safe field access through destructuring
- heterogeneous data storage in single type
- runtime type tag inspection
- algebraic data type simulation

**Dangers**: 
- Mandatory runtime type checking
- cache misses from pointer chasing
- branch prediction failures
- no compile-time optimization opportunities
- complexity explosion in pattern matching
- no heap/stack separation

### 🔴 Mutant—Break Memory Safety (DANGER! Level)

Raw, untagged unions with zero validation. Available in `danger!` blocks for maximum performance memory operations.

**Powers**: 
- Untagged unions with shared memory
- direct bit pattern manipulation
- zero-overhead member access
- exact C union layout matching
- raw byte-level control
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
    import realitybender/objecthacker  # Field access, basic introspection
    import realitybender/chimera
    import realitybender/mutant

    # Break encapsulation
    objecthacker.set_private_field(data, "secret", "hacked")
}

# Ultimate chaos—modify program structure at runtime
mayhem! {
    import realitybender/metamorph     # Method manipulation, code execution

    # Replace methods, execute arbitrary code
    metamorph.replace_method(obj, "authenticate", evil_impl)
    metamorph.eval("arbitrary_code_here")
}
```

## The Gradient of Danger

```
Safe Zone    →      DANGER!          →      MAYHEM!       →    Memory Violation
   ↓                   ↓                       ↓                     ↓
Records      →  ObjectHacker     →     Metamorph       →      Raw Assembly
Reflection   →    Chimera        →   Code Execution   →      Undefined Behavior
Safe Types   →    Mutant         →   Program Rewrite  →      Complete Chaos
```

The four reality benders span these danger levels:
- **DANGER!**: ObjectHacker, Chimera, Mutant (system programming, FFI)
- **MAYHEM!**: Metamorph (program structure modification, code execution)

## Navigation

### DANGER! Level
- [ObjectHacker](#objecthacker)—Break encapsulation and basic introspection
- [Chimera](#chimera)—Break compile-time type safety
- [Mutant](#mutant)—Break memory safety entirely

### MAYHEM! Level
- [Metamorph](#metamorph)—Modify program structure and execute arbitrary code

---

# ObjectHacker

ObjectHacker provides **low-level object manipulation** that completely bypasses all safety guarantees. It's the most
sophisticated reality bender, capable of breaking encapsulation, modifying behavior, and generating code at runtime.

## ⚠️ SECURITY WARNING ⚠️

ObjectHacker operations can:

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
import realitybender/objecthacker

danger! {
    # All ObjectHacker operations must be in danger! blocks
    let private_value = objecthacker.get_private_field_value(obj, "secret")
    objecthacker.set_private_field_value(obj, "internal_state", 42)
}
```

## Field Access

### get_private_fields(obj) -> List<FieldInfo>

Returns information about all private fields in an object, including their names, types, and offsets.

```razorforge
danger! {
    let private_fields = objecthacker.get_private_fields(user)
    for field in private_fields {
        display("Private field: {field.name} of type {field.type}")
    }
}
```

### get_all_fields(obj) -> List<FieldInfo>

Returns information about ALL fields (public and private) in an object.

```razorforge
danger! {
    let all_fields = objecthacker.get_all_fields(user)
    display("Total fields: {all_fields.count()}")
}
```

### get_private_field_value(obj, field_name) -> Any

Reads the value of a private field by name, completely bypassing access controls.

```razorforge
entity BankAccount {
    public account_number: Text
    private balance: s64  # Should be protected!
}

danger! {
    let account = BankAccount("12345", 1000)
    # Illegally access private balance
    let secret_balance = objecthacker.get_private_field_value(account, "balance")
    display("Secret balance: {secret_balance}")
}
```

### set_private_field_value(obj, field_name, value)

Sets the value of a private field, potentially breaking object invariants.

```razorforge
danger! {
    # Illegally modify private field—breaks encapsulation!
    objecthacker.set_private_field_value(account, "balance", -999999)
    # Object is now in invalid state!
}
```

### add_field(obj, field_name, value)

Dynamically adds a new field to an object at runtime. This can corrupt memory layout!

```razorforge
danger! {
    # Add field that wasn't in original definition
    objecthacker.add_field(user, "hacked_field", "evil_data")
    # Object layout is now corrupted!
}
```

### remove_field(obj, field_name)

Removes an existing field from an object. Extremely dangerous!

```razorforge
danger! {
    # Remove a field that other code expects to exist
    objecthacker.remove_field(user, "name")
    # Any code accessing user.name will now crash!
}
```

## Method Access

### get_private_methods(obj) -> List<MethodInfo>

Returns information about all private methods in an object.

```razorforge
danger! {
    let private_methods = objecthacker.get_private_methods(user)
    for method in private_methods {
        display("Private method: {method.name}")
    }
}
```


## Object Creation/Manipulation

### create_instance(Type, args) -> obj

Creates a new instance of a type using dynamic arguments, bypassing constructor validation.

```razorforge
danger! {
    # Create instance without proper constructor validation
    let user = objecthacker.create_instance(User, ["", ""])  # Invalid empty values
    # Object may be in invalid state!
}
```

### get_vtable(obj) -> VTable

Returns the virtual method table for an object. Modifying this can cause crashes!

```razorforge
danger! {
    let vtable = objecthacker.get_vtable(entity_obj)
    display("VTable address: {vtable.address}")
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

**Note**: The most dangerous operations (method replacement, code execution) have been moved to the Metamorph module requiring `mayhem!` blocks.

## Best Practices

1. **Use sparingly**—ObjectHacker is a last resort
2. **Audit thoroughly**—All ObjectHacker usage should be code-reviewed
3. **Document reasoning**—Always explain why ObjectHacker is necessary
4. **Test extensively**—ObjectHacker code is prone to crashes and corruption
5. **Consider alternatives**—Can the same goal be achieved safely?

---

# Metamorph

The Metamorph module provides **program structure modification** that is only available in `mayhem!` blocks. These operations go beyond breaking encapsulation—they modify the very structure and behavior of your program at runtime.

## ⚠️ ULTIMATE DANGER WARNING ⚠️

Metamorph operations are **the most dangerous features** in RazorForge:

- **Runtime code modification**—change program behavior while running
- **Method replacement**—swap implementations at runtime
- **Arbitrary code execution**—run untrusted code via eval()
- **VTable manipulation**—can cause immediate crashes or security exploits
- **No safety nets**—absolutely no validation or protection

**Only use metamorph for**:

- **Emergency debugging** of production systems
- **Dynamic loading** of plugins/modules
- **Runtime optimization** based on profiling data
- **Research/experimentation** with program behavior

## Usage

```razorforge
import realitybender/metamorph

mayhem! {
    # All Metamorph operations must be in mayhem! blocks
    metamorph.replace_method(obj, "authenticate", new_impl)
    let result = metamorph.eval("dynamic_code_here")
}
```

## Method Manipulation

### invoke_method(obj, method_name, args) -> Any

Calls a public method by name with dynamic arguments.

```razorforge
mayhem! {
    let result = metamorph.invoke_method(user, "get_name", [])
    display("Name: {result}")
}
```

### invoke_private_method(obj, method_name, args) -> Any

Calls a private method, bypassing access controls completely.

```razorforge
entity SecretService {
    private recipe classified_operation() -> Text {
        return "TOP SECRET DATA"
    }
}

mayhem! {
    let service = SecretService()
    # Illegally call private method
    let secret = metamorph.invoke_private_method(service, "classified_operation", [])
    display("Stolen secret: {secret}")
}
```

### replace_method(obj, method_name, new_impl)

Replaces the implementation of an existing method at runtime. Extremely dangerous!

```razorforge
mayhem! {
    # Replace a security method with malicious implementation
    let evil_impl = recipe(args) { return "HACKED" }
    metamorph.replace_method(security_obj, "authenticate", evil_impl)
    # All security checks are now compromised!
}
```

### add_method(obj, method_name, impl)

Dynamically adds a new method to an object at runtime.

```razorforge
mayhem! {
    let new_method = recipe(args) { display("Injected method called!") }
    metamorph.add_method(user, "injected_method", new_method)
}
```

## VTable Manipulation

### set_vtable(obj, vtable)

Replaces an object's vtable with a different one. **EXTREMELY DANGEROUS**—can cause immediate crashes or worse!

```razorforge
mayhem! {
    let evil_vtable = create_malicious_vtable()
    metamorph.set_vtable(victim_obj, evil_vtable)
    # Any method call on victim_obj now executes malicious code!
}
```

## Code Execution

### eval(code: Text) -> Any

Executes arbitrary RazorForge/Cake code at runtime. **ULTIMATE DANGER**—never use with user input!

```razorforge
mayhem! {
    let code = "let x = 42; x * 2"
    let result = metamorph.eval(code)
    display("Result: {result}")  # Prints: Result: 84
}
```

### inject(code: Text)

Injects raw LLVM IR or assembly code into the running program. Reserved for experts only!

```razorforge
mayhem! {
    # Inject optimized assembly for critical hot path
    let asm_code = """
    mov rax, rdi
    shl rax, 1
    ret
    """
    metamorph.inject(asm_code)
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
4. **Audit everything**—Every metamorph operation needs security review
5. **Document extensively**—Explain why no other approach works

---

# Chimera

The Chimera module provides **tagged union support** that is only available in `danger!` blocks. Unlike safe
alternatives (`choice` + explicit fields), chimeras introduce runtime type checking and potential safety issues.

## ⚠️ DESIGN WARNING ⚠️

Chimeras are **philosophically inconsistent** with RazorForge's design principles:

- **Break compile-time safety** by requiring runtime type checks
- **Violate "explicit over implicit"**—single type that contains multiple behaviors

**Recommended approach**: Use `choice` enums with explicit fields instead of chimeras.

## Why Chimeras are Reality Benders

```razorforge
# The problem with chimeras:
danger! {
    import realitybender/chimera

    chimera IntFrac {
        INTEGER: s64,                    # Rust-style: positional data only
        FRACTION: (s64, s64)             # No direct field access allowed
    }

    let result = IntFrac.Integer(42)

    # This is still the problem—runtime type checking required:
    when result {                        # Runtime dispatch required
        IntFrac.Integer(value) => ...,   # Implicit type narrowing
        IntFrac.Fraction(n, d) => ...    # Different behavior based on runtime tag
    }

    # No direct field access possible:
    # let value = result[0]              # ❌ Compiler error—no direct access
    # Must always use pattern matching for safety
}
```

Chimeras still require **runtime type checking** even though field access is safe through pattern matching.

## Safe Alternative

Instead of variants, use RazorForge's safe approach:

```razorforge
# Safe, compile-time approach
record IntFrac {
    public choice: NumberKind      # Integer | Fraction
    public numerator: Integer    # Always present
    public denominator: Integer  # Always present (1 for integers)
}

choice NumberKind {
    Integer,
    Fraction
}

recipe get_denominator(num: IntFrac) -> s64 {
    when num.choice {
        Integer => 1,
        Fraction => num.denominator
    }
}
```

## Chimera API (If You Must Use Them)

**Only available in `danger!` blocks:**

### Simplified Chimera Declaration

**All chimeras use the same syntax regardless of content type**:

```razorforge
danger! {
    # All chimeras use 'chimera' keyword—no record/entity distinction needed
    chimera MixedData {
        Number(s32),              # value type
        User(UserEntity),         # reference type
        Text(Text)                # mixed content is fine
    }
}
```

Since all chimeras use identical tagged pointer layout with the same performance characteristics, the syntax has been simplified.

### Basic Operations

```razorforge
danger! {
    import realitybender/chimera

    # Define a chimera (only in danger! blocks)—Rust-style
    chimera Shape {
        Circle(f32),                     # radius
        Rectangle(f32, f32),             # width, height
        Triangle(f32, f32)               # base, height
    }

    let shape = Shape.Circle(5.0)
}
```

### get_chimera_tag(v) -> Tag

Returns the current chimera tag without extracting data.

```razorforge
danger! {
    let tag = chimera.get_chimera_tag(shape)
    display("Shape type: {tag}")  # Prints: "Circle"
}
```

### get_chimera_cases(Type) -> List<Case>

Returns all possible chimera cases for a chimera type.

```razorforge
danger! {
    let cases = chimera.get_chimera_cases<Shape>()
    for case in cases {
        display("Case: {case.name}, Fields: {case.field_types}")
    }
    # Output:
    # Case: Circle, Fields: [f32]
    # Case: Rectangle, Fields: [f32, f32]
    # Case: Triangle, Fields: [f32, f32]
}
```

### is_chimera_case(v, case_name) -> bool

Checks if a chimera is currently holding a specific case.

```razorforge
danger! {
    let is_circle = chimera.is_chimera_case(shape, "Circle")
    if is_circle {
        display("It's a circle!")
    }
}
```

## Pattern Matching (Runtime Checking Required)

Chimeras enable pattern matching, but only in `danger!` blocks and require runtime type checking:

```razorforge
danger! {
    recipe calculate_area(shape: Shape) -> f32 {
        when shape {
            Shape.Circle(radius) => 3.14159 * radius * radius,
            Shape.Rectangle(width, height) => width * height,
            Shape.Triangle(base, height) => 0.5 * base * height
        }
    }

    let area = calculate_area(Shape.Circle(5.0))
}
```

**Note**: Unlike direct field access (which is forbidden), pattern matching is memory-safe but still requires runtime
tag checking.

## Memory Layout

All chimeras use the **same tagged pointer layout**:

```
┌─────────────────┬──────────────────┐
│ Tag (4 bytes)   │ Padding (4 bytes)│
├─────────────────┼──────────────────┤
│ Data Pointer (8 bytes)             │
└────────────────────────────────────┘
Total: 16 bytes fixed size
```

- **Tag**: Identifies which variant case is active
- **Data Pointer**: Points to the actual variant data (stack or heap as appropriate)
- **Fixed size**: All chimeras are exactly 16 bytes regardless of content

**Performance Note**: All chimeras have identical performance characteristics regardless of the content types they contain.

## Type Safety vs Runtime Performance

### Memory Safety Through Pattern Matching

```razorforge
danger! {
    chimera PaymentMethod {
        CreditCard(Text, Date),          # number, expiry
        PayPal(Text),                    # email
        Cash(Currency)                   # amount
    }

    let payment = PaymentMethod.PayPal("user@example.com")

    # Direct access is forbidden by design:
    # let email = payment.0             # ❌ Compiler error—no direct access

    # Must use pattern matching (safe but runtime cost):
    when payment {
        PaymentMethod.CreditCard(number, expiry) => {
            display("Card number: {number}")  # Safe—we know it's a CreditCard
        },
        PaymentMethod.PayPal(email) => {
            display("PayPal email: {email}")  # Safe—we know it's PayPal
        },
        PaymentMethod.Cash(amount) => {
            display("Cash amount: {amount}")  # Safe—we know it's Cash
        }
    }
}
```

**Key insight**: Field access safety is achieved, but at the cost of **mandatory runtime type checking**.

### Runtime Overhead

Chimeras introduce significant runtime costs:

- **Tag checking** on every pattern match (unavoidable)
- **Heap allocation** for chimera data
- **Cache misses** due to pointer indirection
- **Branch prediction** issues in hot loops
- **No compile-time optimization**—compiler can't eliminate tag checks

## When NOT to Use Chimeras

❌ **Most use cases** can be solved better with safe alternatives:

```razorforge
# Instead of this chimera:
danger! {
    chimera UserData {
        Admin(Text, s32),           # name, permissions
        Regular(Text),              # name
        Guest()                     # no data
    }
}

# Use RazorForge's safe approach:
record UserData {
    public choice: UserKind
    public name: Text?              # Present for Admin and Regular
    public permissions: s32?        # Only for Admin
}

choice UserKind {
    Admin,
    Regular,
    Guest
}
```

## When Chimeras Might Be Justified

✅ **Rare cases** where safe alternatives are truly insufficient:

- **Complex AST nodes** with many different shapes
- **Protocol message parsing** with hundreds of message types
- **Game entity systems** with vastly different component sets
- **FFI with C unions** that must match exact memory layout

Even then, consider if the complexity is worth abandoning compile-time safety.

## Performance Comparison

| Approach            | Compile Time | Runtime Check | Memory         | Cache  |
|---------------------|--------------|---------------|----------------|--------|
| **choice + fields** | ✅ Known      | ❌ None needed | Inline         | ✅ Good |
| **chimeras**        | ❌ Unknown    | ✅ Required    | Pointer        | ❌ Poor |
| **Maybe<T> fields** | ✅ Known      | ✅ Optional    | Inline         | ✅ Good |

## Migration from Chimeras

If you have chimera code, migrate to safe alternatives:

```razorforge
# Before (chimera):
danger! {
    chimera Animal {
        Dog(Text, Text),        # name, breed
        Cat(Text, s32),         # name, age
        Bird(Text, Text)        # name, species
    }
}

# After (safe):
record Animal {
    public choice: AnimalKind
    public name: Text           # Common to all
    public breed: Text?         # Only for dogs
    public age: s32?            # Only for cats
    public species: Text?       # Only for birds
}

choice AnimalKind {
    Dog,
    Cat,
    Bird
}
```

## Conclusion

Chimeras are provided for **emergency use cases** where no safe alternative exists. However, in 99% of cases,
RazorForge's safe alternatives (`choice` + explicit fields, optional types with `?`) provide better:

- **Compile-time safety**
- **Performance**
- **Code clarity**
- **Maintainability**

The fact that chimeras require `danger!` blocks is **intentional**—they represent a philosophical compromise that
should be avoided in most RazorForge code.

**Note**: `Result<T>` and `Maybe<T>` are always safe and compile-time optimized—they are NOT chimeras and do not
require `danger!` blocks.

---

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
    import realitybender/mutant

    # Define a mutant (C-style union)
    mutant NumberUnion {
        as_int: s32,
        as_float: f32,
        as_bytes: Array<u8, 4>
    }

    let num = NumberUnion()

    # Set one member
    mutant.set_member(num, "as_int", 42)

    # Read a different member—UNDEFINED BEHAVIOR!
    let float_view = mutant.get_member<f32>(num, "as_float")
    # This reads the integer 42 as if it were a float!
}
```

## Memory Layout

Mutants use **overlay memory** where all members share the same memory location:

```
┌──────────────────────────────────┐
│ Shared Memory (largest member)   │
├──────────────────────────────────┤
│ as_int: s32    (4 bytes)         │
│ as_float: f32  (4 bytes)         │  ← All occupy same memory
│ as_bytes: Array<u8, 4> (4 bytes) │
└──────────────────────────────────┘
Total size: 4 bytes (size of largest member)
```

## API Reference

### Basic Operations

#### mutant.set_member(union, member_name, value)

Sets the value of a specific member. **Invalidates all other members**.

```razorforge
danger! {
    mutant IpAddress {
        as_ipv4: Array<u8, 4>,
        as_u32: u32
    }

    let ip = IpAddress()
    mutant.set_member(ip, "as_ipv4", Array<u8> [192, 168, 1, 1])

    # Now as_u32 contains the bit pattern of the IPv4 address
    let as_number = mutant.get_member<u32>(ip, "as_u32")
}
```

#### mutant.get_member<T>(union, member_name) -> T

Reads a member value **without any validation**. You must ensure the correct member is active.

```razorforge
danger! {
    # SAFE: Reading the member we just set
    let correct = mutant.get_member<s32>(num, "as_int")

    # UNSAFE: Reading a different member than we set
    let garbage = mutant.get_member<f32>(num, "as_float")  # Undefined behavior!
}
```

#### mutant.get_size<T>() -> Size

Returns the size of a mutant type (size of largest member).

```razorforge
danger! {
    let size = mutant.get_size<NumberUnion>()
    # Returns: Size(4)—largest member is 4 bytes
}
```

#### mutant.get_alignment<T>() -> Size

Returns the alignment requirement of a mutant type.

```razorforge
danger! {
    let align = mutant.get_alignment<NumberUnion>()
    # Returns: Size(4)—strictest alignment requirement
}
```

### Inspection Operations

#### mutant.get_members<T>() -> List<MemberInfo>

Returns information about all members in a mutant type.

```razorforge
danger! {
    let members = mutant.get_members<NumberUnion>()
    for member in members {
        display("Member: {member.name}, Type: {member.type}, Size: {member.size}")
    }
    # Output:
    # Member: as_int, Type: s32, Size: 4
    # Member: as_float, Type: f32, Size: 4
    # Member: as_bytes, Type: Array<u8, 4>, Size: 4
}
```

#### mutant.get_largest_member<T>() -> MemberInfo

Returns information about the largest member (determines union size).

```razorforge
danger! {
    let largest = mutant.get_largest_member<NumberUnion>()
    display("Largest member: {largest.name} ({largest.size} bytes)")
}
```

### Bit Manipulation

#### mutant.copy_bits(src, dest)

Copies the raw bit pattern from one mutant to another of the same type.

```razorforge
danger! {
    let source = NumberUnion()
    let target = NumberUnion()

    mutant.set_member(source, "as_int", 42)
    mutant.copy_bits(source, target)

    # target now has the same bit pattern as source
    let copied_int = mutant.get_member<s32>(target, "as_int")  # 42
}
```

#### mutant.zero_memory(union)

Fills the mutant with zero bytes.

```razorforge
danger! {
    mutant.zero_memory(num)
    let zero_int = mutant.get_member<s32>(num, "as_int")  # 0
}
```

#### mutant.get_raw_bytes(union) -> Array<u8>

Returns the raw byte representation of the mutant.

```razorforge
danger! {
    mutant.set_member(num, "as_int", 0x12345678)
    let bytes = mutant.get_raw_bytes(num)
    # Returns: Array<u8> [0x78, 0x56, 0x34, 0x12] (little-endian)
}
```

#### mutant.set_raw_bytes(union, bytes: Array<u8>)

Sets the mutant from raw bytes.

```razorforge
danger! {
    let raw_data = Array<u8> [0xFF, 0xFF, 0xFF, 0xFF]
    mutant.set_raw_bytes(num, raw_data)
    let result = mutant.get_member<s32>(num, "as_int")  # -1 (all bits set)
}
```

## Common Use Cases

### C FFI Integration

```razorforge
# Matching C union from external library
danger! {
    # C code: union value { int i; float f; char bytes[4]; };
    mutant CValue {
        i: s32,
        f: f32,
        bytes: Array<u8, 4>
    }

    recipe call_c_function(val: CValue) {
        # Pass to C function that expects exact union layout
        external.c_function_taking_union(val)
    }
}
```

### Bit Pattern Inspection

```razorforge
danger! {
    mutant FloatBits {
        as_float: f32,
        as_int: s32,
        as_bytes: Array<u8, 4>
    }

    recipe inspect_float(f: f32) {
        let bits = FloatBits()
        mutant.set_member(bits, "as_float", f)

        let int_view = mutant.get_member<s32>(bits, "as_int")
        let bytes = mutant.get_member<Array<u8, 4>>(bits, "as_bytes")

        display("Float {f} as int: {int_view}")
        display("As bytes: {bytes}")
    }
}
```

### Network Protocol Parsing

```razorforge
danger! {
    mutant PacketHeader {
        as_struct: PacketStruct,
        as_bytes: Array<u8, 20>
    }

    record PacketStruct {
        version: u8,
        type: u8,
        length: u16,
        checksum: u32,
        payload: Array<u8, 12>
    }

    recipe parse_packet(raw_bytes: Array<u8, 20>) -> PacketStruct {
        let header = PacketHeader()
        mutant.set_member(header, "as_bytes", raw_bytes)
        return mutant.get_member<PacketStruct>(header, "as_struct")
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
    private data: NumberUnion
    private active_member: Text

    recipe set_int(value: s32) {
        danger! {
            mutant.set_member(me.data, "as_int", value)
        }
        me.active_member = "as_int"
    }

    recipe get_int() -> s32? {
        if me.active_member == "as_int" {
            danger! {
                return mutant.get_member<s32>(me.data, "as_int")
            }
        } else {
            return none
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
    mutant.set_member(bad, "as_int", 42)

    # UNDEFINED BEHAVIOR—reading float representation of integer
    let garbage = mutant.get_member<f32>(bad, "as_float")

    # ALSO BAD—uninitialized access
    let uninitialized = NumberUnion()
    let random = mutant.get_member<s32>(uninitialized, "as_int")  # Random memory!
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
  as_bytes: Array<u8> [42, 0, 0, 0]
```

## Security Implications

Mutants can create serious security vulnerabilities:

### Type Confusion Attacks

```razorforge
danger! {
    mutant Exploit {
        safe_value: s32,
        function_pointer: sysuint  # Pointer to function
    }

    let attack = Exploit()
    mutant.set_member(attack, "safe_value", 42)

    # Attacker controls safe_value, reads as function pointer
    let evil_ptr = mutant.get_member<sysuint>(attack, "function_pointer")
    # Could jump to arbitrary code!
}
```

### Buffer Overflow via Size Confusion

```razorforge
danger! {
    mutant SizeConfusion {
        small_buffer: Array<u8, 4>,
        large_buffer: Array<u8, 1024>
    }

    # Set small buffer
    mutant.set_member(data, "small_buffer", Array<u8> [1, 2, 3, 4])

    # Read as large buffer—accesses memory beyond bounds!
    let overflow = mutant.get_member<Array<u8, 1024>>(data, "large_buffer")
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
# Instead of mutant for different types:
# Use chimera (if you must) or better yet:
record FlexibleData {
    public choice: DataKind
    public int_value: s32?
    public float_value: f32?
    public text_value: Text?
}

# Instead of mutant for bit manipulation:
# Use bitwise operations on integers:
let packed = (u32(r)) << 24 | (u32(g)) << 16 | (u32(b)) << 8 | (u32(a))

# Instead of mutant for serialization:
# Use proper serialization libraries
```

## When Mutants ARE Justified

✅ **Only when absolutely necessary**:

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
        as_bytes: Array<u8, 4>,
        as_u32: u32
    }
}

# After (safe record):
record IpAddress {
    public bytes: Array<u8, 4>

    recipe as_u32() -> u32 {
        return u32(me.bytes[0]) << 24 |
               u32(me.bytes[1]) << 16 |
               u32(me.bytes[2]) << 8 |
               u32(me.bytes[3])
    }

    recipe from_u32(value: u32) -> IpAddress {
        return IpAddress([
            u8(value >> 24),
            u8(value >> 16),
            u8(value >> 8),
            u8(value)
        ])
    }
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
🟡 **Chimera**—Breaks compile-time safety (performance + complexity)
🔴 **Mutant**—Breaks memory safety (corruption + undefined behavior)

**MAYHEM! Level:**
🔴 **Metamorph**—Breaks program structure (ultimate security risk + code injection)  

**99.9% of the time**, RazorForge's safe alternatives are better:

- Records with `choice` fields
- Proper access methods
- Bitwise operations
- Optional types with `?`

The Reality Bender proves RazorForge is **honest about unsafety**—we don't hide dangerous operations behind "mostly
safe" abstractions. When you enter the Reality Bender, you know exactly what rules you're breaking and why.

**Use your reality-bending powers wisely.**
