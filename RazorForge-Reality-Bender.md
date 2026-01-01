# Reality Bender

Welcome to the **Reality Bender**—where the normal rules of RazorForge cease to apply.

## ⚠️ ABANDON ALL SAFETY, YE WHO ENTER HERE ⚠️

The Reality Bender contains operations that **fundamentally alter how RazorForge works** across two danger levels:

**DANGER! Level (for system programming and FFI):**

- **ObjectHacker**—Breaks encapsulation and object integrity
- **Metamorph**—Breaks program structure and enables arbitrary code execution

These are not merely "dangerous operations"—they are **reality-bending powers** that violate RazorForge's core design
principles.

## Philosophy: Honest Violation

RazorForge believes in **honest unsafety**. Rather than hiding dangerous operations behind "mostly safe" abstractions,
we:

1. **Name them dramatically**—ObjectHacker, Metamorph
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

- Use `variant`s instead of `mutant`s
- Use public APIs instead of ObjectHacker

## The Two Reality Benders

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
- Manipulate witness tables and function pointers
- Generate classes and code at runtime
- Execute arbitrary code via eval()
- Inject raw assembly/LLVM IR

**Dangers**:

- Complete program structure corruption
- Code injection vulnerabilities
- Witness table poisoning leading to arbitrary code execution
- Memory layout corruption
- Runtime security compromise

## Entering the Reality Bender

Reality-bending operations require appropriate danger incantations:

```razorforge
# Normal reality—safe, predictable
let data = Node(42)
let value = data.value

# Reality bending—here be dragons
danger! {
    import RealityBender/ObjectHacker  # Field access, basic introspection

    # Break encapsulation
    data.set_private_field_value!("secret", "hacked")
}

# Ultimate chaos—modify program structure at runtime
danger! {
    import RealityBender/Metamorph     # Method manipulation, code execution

    # Replace methods, execute arbitrary code
    obj.replace_method!("authenticate", evil_impl)
    Metamorph.eval("arbitrary_code_here")
}
```

## Navigation

### DANGER! Level

- [Object Hacker](#Object-Hacker)—Break encapsulation and basic introspection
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
- **Crash the program** with invalid witness table manipulation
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
    let private_value = obj.get_private_field_value!<Text>("secret")
    obj.set_private_field_value!("internal_state", 42)
}
```

## Relationship to Reflection

ObjectHacker extends beyond the safe Reflection module:

| Module           | Access Level                           | Requires                 |
|------------------|----------------------------------------|--------------------------|
| **Reflection**   | Public fields/methods only             | `@reflectable` attribute |
| **ObjectHacker** | ALL fields/methods (including private) | `danger!` block          |

Reflection returns `TypeInfo` with public-only data. ObjectHacker returns the same `FieldInfo`/`MethodInfo` types but
includes private members.

```razorforge
# Safe reflection - public only
let info = obj.type_info()
let public_fields = info.fields  # Only public fields

# ObjectHacker - everything exposed
danger! {
    let all_fields = obj.get_all_fields()       # Public AND private
    let private_only = obj.get_private_fields()
}
```

## Field Access

### obj.get_private_fields() -> List<FieldInfo>

Returns information about all private fields in an object, including their names, types, and offsets.

```razorforge
danger! {
    let private_fields = user.get_private_fields()
    for field in private_fields {
        show("Private field: {field.name} of type {field.type}")
    }
}
```

### obj.get_all_fields() -> List<FieldInfo>

Returns information about ALL fields (public and private) in an object.

```razorforge
danger! {
    let all_fields = user.get_all_fields()
    show("Total fields: {all_fields.count()}")
}
```

### obj.get_private_field_value!<T>(field_name) -> T

Reads the value of a private field by name, completely bypassing access controls.

```razorforge
entity BankAccount {
    public var account_number: Text
    private var balance: S64  # Should be protected!
}

danger! {
    let account = BankAccount("12345", 1000)
    # Illegally access private balance
    let secret_balance = account.get_private_field_value!<S64>("balance")
    show("Secret balance: {secret_balance}")
}
```

### obj.set_private_field_value!(field_name, value)

Sets the value of a private field, potentially breaking object invariants.

```razorforge
danger! {
    # Illegally modify private field—breaks encapsulation!
    account.set_private_field_value!("balance", -999999)
    # Object is now in invalid state!
}
```

### obj.add_field!(field_name, value)

Dynamically adds a new field to an object at runtime. This can corrupt memory layout!

```razorforge
danger! {
    # Add field that wasn't in original definition
    user.add_field!("hacked_field", "evil_data")
    # Object layout is now corrupted!
}
```

### obj.remove_field!(field_name)

Removes an existing field from an object. Extremely dangerous!

```razorforge
danger! {
    # Remove a field that other code expects to exist
    user.remove_field!("name")
    # Any code accessing user.name will now crash!
}
```

## Method Access

### obj.get_private_methods() -> List<MethodInfo>

Returns information about all private methods in an object.

```razorforge
danger! {
    let private_methods = user.get_private_methods()
    for method in private_methods {
        show("Private method: {method.name}")
    }
}
```

## Object Creation/Manipulation

### Type.create_instance(args) -> obj

Creates a new instance of a type using dynamic arguments, bypassing constructor validation.

```razorforge
danger! {
    # Create instance without proper constructor validation
    let user = User.create_instance(["", ""])  # Invalid empty values
    # Object may be in invalid state!
}
```

### obj.get_witness_table() -> WitnessTable

Returns the protocol witness table for an object. Modifying this can cause crashes!

```razorforge
danger! {
    let wtable = entity_obj.get_witness_table()
    show("Witness table entries: {wtable.entries}")
}
```

**Note:** RazorForge uses witness tables for protocol dispatch (no inheritance = no vtables).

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
- **Witness table manipulation**—can cause immediate crashes or security exploits
- **No safety nets**—absolutely no validation or protection

**Only use Metamorph for**:

- **Emergency debugging** of production systems
- **Dynamic loading** of plugins/modules
- **Runtime optimization** based on profiling data
- **Research/experimentation** with program behavior

## Usage

```razorforge
import RealityBender/Metamorph

danger! {
    # All Metamorph operations must be in danger! blocks
    obj.replace_method!("authenticate", new_impl)
    let result = Metamorph.eval!<S32>("dynamic_code_here")
}
```

## Method Manipulation

### obj.invoke_method!<T>(method_name, args) -> T

Calls a public method by name with dynamic arguments.

```razorforge
danger! {
    let result = user.invoke_method!<Text>("get_name", [])
    show("Name: {result}")
}
```

### obj.invoke_private_method!<T>(method_name, args) -> T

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
    let secret = service.invoke_private_method!<Text>("classified_operation", [])
    show("Stolen secret: {secret}")
}
```

### obj.replace_method!(method_name, new_impl)

Replaces the implementation of an existing method at runtime. Extremely dangerous!

```razorforge
danger! {
    # Replace a security method with malicious implementation
    let evil_impl = routine(args) { return "HACKED" }
    security_obj.replace_method!("authenticate", evil_impl)
    # All security checks are now compromised!
}
```

### obj.add_method!(method_name, impl)

Dynamically adds a new method to an object at runtime.

```razorforge
routine something (args) {
    show("Injected method called!")
}
danger! {
    let new_method = something
    user.add_method!("injected_method", new_method)
}
```

## Witness Table Manipulation

### obj.set_witness_table!(wtable)

Replaces an object's witness table with a different one. **EXTREMELY DANGEROUS**—can cause immediate crashes or worse!

```razorforge
danger! {
    let evil_wtable = create_malicious_witness_table()
    victim_obj.set_witness_table!(evil_wtable)
    # Any protocol method call on victim_obj now executes malicious code!
}
```

## Code Execution

### Metamorph.eval!<T>(code: Text) -> T

Executes arbitrary RazorForge/Suflae code at runtime. **ULTIMATE DANGER**—never use with user input!

```razorforge
danger! {
    let code = "let x = 42\nx * 2"
    let result = Metamorph.eval!<S32>(code)
    show("Result: {result}")  # Prints: Result: 84
}
```

### Metamorph.inject_ir!(code: Text), Metamorph.inject_asm!(code: Text)

Injects raw LLVM IR or assembly code into the running program. Reserved for experts only!

```razorforge
danger! {
    # Inject optimized assembly for critical hot path
    let asm_code = "
    mov rax, rdi
    shl rax, 1
    ret
    "
    Metamorph.inject_asm!(asm_code)
}
```

## Security Implications

Metamorph enables the most dangerous attacks:

### ❌ Extreme Malicious Uses

- **Runtime code injection**—execute arbitrary malicious code
- **Method hijacking**—replace security functions with backdoors
- **Witness table poisoning**—redirect all protocol calls to malicious code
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

---

## Conclusion: Bending Reality Responsibly

The Reality Bender exists because **sometimes you need to break the rules**. But remember:

**DANGER! Level:**
🔴 **ObjectHacker**—Breaks encapsulation (security risk)
🔴 **Metamorph**—Breaks program structure (ultimate security risk + code injection)

**99.9% of the time**, RazorForge's safe alternatives are better:

- Records with `choice` fields
- Proper access methods
- Bitwise operations
- Optional types with `?`

The Reality Bender proves RazorForge is **honest about unsafety**—we don't hide dangerous operations behind "mostly
safe" abstractions. When you enter the Reality Bender, you know exactly what rules you're breaking and why.

**Use your reality-bending powers wisely.**
