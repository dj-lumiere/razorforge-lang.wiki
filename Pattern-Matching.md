# Pattern Matching

## Pattern Order Rule

**Important**: Always check for `None` or `Error` patterns FIRST in pattern matching (unhappy-first pattern).

## Cake Pattern Matching

### when Expression with `=>`

```cake
when value:
    is None => write(''Nothing''),
    is Integer i and i > 0 => write(f''Positive: {i}''),
    is Integer i and i < 0 => write(f''Negative: {i}''),
    is Text t => write(f''Text: {t}''),
    else => write(''Unknown'')
```

### unless Pattern (Negative-First)

```cake
recipe process(data: Data?):
    unless data:
        write(''No data'')
        return
    
    # data is auto-unwrapped to Data here
    write(f''Processing {data.name}'')

recipe divide(a: Integer, b: Integer) -> Fraction?:
    unless b != 0:
        write(''Cannot divide by zero'')
        return None
    
    return a / b
```

## RazorForge Pattern Matching

### match Expression (Unhappy First, Nullable with ?)

```razorforge
# Nullable with ? suffix
let maybe_value: i32? = try_get_value()
unless maybe_value:
    write(''No value!'')
    return
# maybe_value is auto-unwrapped here

# Option matching for compatibility
match try_something() {
    None => write(''Nothing''),
    x if x > 0 => write(f''Positive: {x}''),
    x if x < 0 => write(f''Negative: {x}''),
    0 => write(''Zero'')
}

# Result matching - check Error first
match check_parse(''42'') {
    is Error e => write(f''Error: {e}''),
    value => write(f''Parsed: {value}'')
}
```

### Variant Matching

```razorforge
variant Message {
    Text(Text),
    Number(i32),
    Quit
}

match msg {
    Message.Text(t) => process_text(t),
    Message.Number(n) => process_number(n),
    Message.Quit => exit!(0)
}
```

### unless with Auto-Unwrap

```razorforge
let result = check_parse(''42'')
unless result is Error e {
    # result is auto-unwrapped to direct value
    let value = result * 2  # Works directly on unwrapped value
    write(value)
}
```

## Pattern Types

Both languages support:

- **Type patterns**: `is TypeName`
- **Binding patterns**: `is TypeName variable_name`
- **Guard patterns**: `is TypeName x and condition`
- **Tuple destructuring**: `(x, y, z)`
- **Variant patterns**: Matching on enum/variant values