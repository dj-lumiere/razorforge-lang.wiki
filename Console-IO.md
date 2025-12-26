# Console I/O Operations

Console I/O operations use three distinct routines for the three standard streams:

- `get_*()`—Get from console input, stdin equivalent
- `show()`—Show into the console window, stdout equivalent
- `alert()`—Alert into the console window, stderr equivalent

This separation provides clear distinction between user input, program output, and debug/error information.

## Standard Input (stdin)

### Text Input (default)

All text input functions return `Text` (UTF-32) by default:

```razorforge
let line = get_line()           # Read line as Text
let word = get_word()           # Read whitespace-delimited word as Text
let all = get_all()             # Read all remaining input as Text
let chars = get_letters(5)      # Read exactly 5 codepoints as Text

let lines = get_lines()         # Read all lines as List<Text>
let words = get_words()         # Read all words as List<Text>
```

### Bytes Input (opt-in)

For raw binary input, use the explicit bytes variants:

```razorforge
let raw = get_raw()             # Read all remaining input as Bytes
let chunk = get_bytes(1024)     # Read up to 1024 bytes as Bytes
```

### Input Validation

```razorforge
# Read with validation
let age = loop {
    show("Enter age: ")
    when get_line().check_s32() {
        is Crashable => show("Please enter a valid number", end: "\n")
        value if value < 0 or value > 150 => show("Age must be 0-150", end: "\n")
        else value => break value
    }
}
```

## Standard Output (stdout)

### Output Signature

```razorforge
# Single value - static dispatch (optimized)
routine show(value: Representable, sep: Text = " ", end: Text = "\n")

# Multiple values - dynamic dispatch via @erased
routine show(values...: @erased Representable, sep: Text = " ", end: Text = "\n")
```

- `value` / `values...` — argument(s) that implement `Representable`
- `sep` — separator between values (default: space)
- `end` — string appended after all values (default: newline)

**Note:** Single-argument calls use static dispatch (no `@erased`), enabling inlining and optimization.
Multiple-argument calls use dynamic dispatch.

### Basic Output

```razorforge
routine start() {
    # With newline (default)
    show("Hello, world!")                    # "Hello, world!\n"

    # Without newline
    show("Name: ", end: "")                  # "Name: "

    # Multiple values with separator
    show("a", "b", "c")                      # "a b c\n"
    show("a", "b", "c", sep: ", ")           # "a, b, c\n"
    show("a", "b", "c", sep: "-", end: "!")  # "a-b-c!"

    # Formatted output with f-strings
    let name = "Alice"
    let age = 30
    show(f"User: {name}, Age: {age}")        # "User: Alice, Age: 30\n"
}
```

### Accepts Text or Bytes

Output functions accept both `Text` and `Bytes`:

```razorforge
let text: Text = "Hello"
let bytes: Bytes = b"World"

show(text)   # Works - Text displayed
show(bytes)  # Works - Bytes displayed (UTF-8 decoded)
```

## Standard Error (stderr)

### Alert Signature

```razorforge
# Single value - static dispatch
routine alert(value: Representable, sep: Text = " ", end: Text = "\n")

# Multiple values - dynamic dispatch
routine alert(values...: @erased Representable, sep: Text = " ", end: Text = "\n")
```

Same signature pattern as `show()`, but writes to stderr.

### Debug and Error Output

```razorforge
routine start() {
    # Debug information
    alert("Starting application...")

    # Error with custom ending
    alert("Error:", error_message, sep: " ", end: "!\n")
}

# Conditional debug output
when DEBUG {
    alert("Debug mode active")
    alert("Memory usage:", get_memory_usage())
}
```

## Suflae Usage

Suflae uses the same API:

```suflae
routine start():
    # Input (returns Text)
    show("What's your name? ", end: "")
    let name = get_line()

    # Output with parameters
    show(f"Hello, {name}!")                  # Default newline
    show("a", "b", "c", sep: ", ")           # Custom separator

    # Debug
    alert("User interaction completed")
```

## Interactive Applications

### Menu Systems

```razorforge
routine show_menu() -> s32 {
    show("Choose an option:")
    show("1. Create file")
    show("2. Read file")
    show("3. Delete file")
    show("0. Exit")

    loop {
        show("Enter choice (0-3): ", end: "")
        when get_line().check_s32() {
            is Crashable => show("Invalid choice, please try again")
            n if 0 <= n <= 3 => return n
            _ => show("Invalid choice, please try again")
        }
    }
}
```

### Progress Indicators

```razorforge
# Simple progress bar
routine show_progress(current: s32, total: s32) {
    let percent = (current * 100) // total
    let bar_length = 50
    let filled = (current * bar_length) // total

    let bar = "=" * filled + " " * (bar_length - filled)
    show(f"\r[{bar}] {percent}%", end: "")

    if current == total {
        show("")  # Newline when complete
    }
}

# Usage
for i in 0 to 100 {
    process_item(i)
    show_progress(i + 1, 100)
}
```

## Error Handling

### Graceful Input Handling

```razorforge
routine get!<T>(prompt: Text, parser: Routine<Text, Result<T>>) -> T {
    loop {
        show(prompt, end: "")
        let text = get_line()
        when parser(text) {
            is Crashable c => {
                alert("Parse error:", c)
                show("Invalid input, please try again")
            }
            else value => return value
        }
    }
}

# Usage
let age = try_get("Enter age: ", s => s.check_s32())
```

## Stream Redirection

Console I/O respects standard Unix stream redirection:

```bash
# Redirect stdout to file (show goes to file)
./app > output.txt

# Redirect stderr to file (alert goes to file)
./app 2> errors.txt

# Redirect stdin from file (get_* reads from file)
./app < input.txt

# Redirect all streams
./app < input.txt > output.txt 2> errors.txt
```

## API Summary

### Input Functions (Text by default)

| Function         | Returns      | Description                    |
|------------------|--------------|--------------------------------|
| `get_line()`     | `Text`       | Read until newline             |
| `get_word()`     | `Text`       | Read whitespace-delimited word |
| `get_all()`      | `Text`       | Read all remaining input       |
| `get_letters(n)` | `Text`       | Read exactly n codepoints      |
| `get_lines()`    | `List<Text>` | Read all lines                 |
| `get_words()`    | `List<Text>` | Read all words                 |

### Input Functions (Bytes opt-in)

| Function       | Returns | Description                           |
|----------------|---------|---------------------------------------|
| `get_raw()`    | `Bytes` | Read all remaining input as raw bytes |
| `get_bytes(n)` | `Bytes` | Read up to n bytes                    |

### Output Functions

| Function                              | Stream | Dispatch | Description             |
|---------------------------------------|--------|----------|-------------------------|
| `show(value, sep, end)`               | stdout | Static   | Display single value    |
| `show(values..., sep, end)`           | stdout | Dynamic  | Display multiple values |
| `alert(value, sep, end)`              | stderr | Static   | Alert single value      |
| `alert(values..., sep, end)`          | stderr | Dynamic  | Alert multiple values   |

## Best Practices

1. **Use appropriate streams**:
    - `get_*` for user interaction
    - `show` for program output
    - `alert` for diagnostics and errors

2. **Validate input**: Always check user input for validity

3. **Provide clear prompts**: Use `end: ""` for inline prompts

4. **Handle errors gracefully**: Don't crash on bad input

5. **Respect redirection**: Your app should work with piped I/O

## Performance Considerations

| Operation              | Performance | Buffering     | Notes                |
|------------------------|-------------|---------------|----------------------|
| `get_line()`           | Slow        | Line buffered | Waits for user input |
| `show()`               | Fast        | Buffered      | Batched output       |
| `show(..., end: "\n")` | Fast        | Line buffered | Flushes on newline   |
| `alert()`              | Fast        | Unbuffered    | Immediate output     |

For high-performance applications, batch show output and minimize alert output in release builds.
