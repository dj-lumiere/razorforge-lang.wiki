# Pattern Matching

## Pattern Order Rule

**Important**: Always check for `None` or `Error` patterns FIRST in pattern matching (unhappy-first pattern).

## Cake Pattern Matching

### when Expression with `=>`

```cake
when value:
    is None => display("Nothing"),
    is Integer i and i > 0 => display(f"Positive: {i}"),
    is Integer i and i < 0 => display(f"Negative: {i}"),
    is Text t => display(f"Text: {t}"),
    else => display("Unknown")
```

### unless Pattern (Negative-First)

```cake
recipe process(data: Data?):
    unless data:
        display("No data")
        return
    
    # data is auto-unwrapped to Data here
    display(f"Processing {data.name}")

recipe divide(a: Integer, b: Integer) -> Fraction?:
    unless b != 0:
        display("Cannot divide by zero")
        return None
    
    return a / b
```

## RazorForge Pattern Matching

### match Expression (Unhappy First, Nullable with ?)

```razorforge
# Nullable with ? suffix
let maybe_value: s32? = try_get_value()
unless maybe_value:
    display("No value!")
    return
# maybe_value is auto-unwrapped here

# Kind matching for compatibility
whem try_something() {
    None => display("Nothing"),
    x if x > 0 => display(f"Positive: {x}"),
    x if x < 0 => display(f"Negative: {x}"),
    0 => display("Zero")
}

# Result matching - check Error first
whem check_parse("42") {
    is Error e => display(f"Error: {e}"),
    value => display(f"Parsed: {value}")
}
```

### Variant Matching

```razorforge
variant Message {
    TEXT(ValueText<letter, 256>),
    Number(s32),
    Quit
}

when msg {
    Message.TEXT(t) => process_text(t),
    Message.Number(n) => process_number(n),
    Message.Quit => exit!(0)
}
```

### unless with Auto-Unwrap

```razorforge
let result = check_s32("42")
unless result is Error e {
    # result is auto-unwrapped to direct value
    let value = result * 2  # Works directly on unwrapped value
    display(value)
}
```

## Pattern Types

Both languages support:

- **Type patterns**: `is TypeName`
- **Binding patterns**: `is TypeName variable_name`
- **Guard patterns**: `is TypeName x and condition`
- **Tuple destructuring**: `(x, y, z)`
- **Variant patterns**: Matching on choice/variant values