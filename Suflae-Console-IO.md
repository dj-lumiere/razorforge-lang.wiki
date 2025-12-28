# Console I/O in Suflae

Console I/O operations use three distinct routines for the three standard streams:

- `get_*()`—Get from console input, stdin equivalent
- `show()`—Show into the console window, stdout equivalent
- `alert()`—Alert into the console window, stderr equivalent

This separation provides clear distinction between user input, program output, and debug/error information.

## Standard Input (stdin)

### Text Input (default)

All text input functions return `Text` by default:

```suflae
let line = get_line()           # Read line as Text
let word = get_word()           # Read whitespace-delimited word as Text
let all = get_all()             # Read all remaining input as Text
let chars = get_letters(5)      # Read exactly 5 codepoints as Text

let lines = get_lines()         # Read all lines as List<Text>
let words = get_words()         # Read all words as List<Text>
```

### Input Validation

```suflae
# Read with validation
let age = loop:
    show("Enter age: ")
    when get_line().check_Integer():
        is Crashable => show("Please enter a valid number", end: "\n")
        value if value < 0 or value > 150 => show("Age must be 0-150", end: "\n")
        else value => break value
```

## Standard Output (stdout)

### Output Signature

```suflae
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

```suflae
routine start():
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
```

## Standard Error (stderr)

### Alert Signature

```suflae
# Single value - static dispatch
routine alert(value: Representable, sep: Text = " ", end: Text = "\n")

# Multiple values - dynamic dispatch
routine alert(values...: @erased Representable, sep: Text = " ", end: Text = "\n")
```

Same signature pattern as `show()`, but writes to stderr.

### Debug and Error Output

```suflae
routine start():
    # Debug information
    alert("Starting application...")

    # Error with custom ending
    alert("Error:", error_message, sep: " ", end: "!\n")

# Conditional debug output
if mode == DEBUG:
    alert("Debug mode active")
    alert("Memory usage:", get_memory_usage())
```

## Interactive Applications

### Menu Systems

```suflae
routine show_menu() -> Integer:
    show("Choose an option:")
    show("1. Create file")
    show("2. Read file")
    show("3. Delete file")
    show("0. Exit")

    loop:
        show("Enter choice (0-3): ", end: "")
        when get_line().check_Integer():
            is Crashable => show("Invalid choice, please try again")
            n if 0 <= n <= 3 => return n
            else => show("Invalid choice, please try again")
```

### Progress Indicators

```suflae
# Simple progress bar
routine show_progress(current: Integer, total: Integer):
    let percent = (current * 100) // total
    let bar_length = 50
    let filled = (current * bar_length) // total

    let bar = "=" * filled + " " * (bar_length - filled)
    show(f"\r[{bar}] {percent}%", end: "")

    if current == total:
        show("")  # Newline when complete

# Usage
for i in 0 to 100:
    process_item(i)
    show_progress(i + 1, 100)
```

## Error Handling

### Graceful Input Handling

```suflae
routine get!<T>(prompt: Text, parser: Routine<Text, Result<T>>) -> T:
    loop:
        show(prompt, end: "")
        let text = get_line()
        when parser(text):
            is Crashable c:
                alert("Parse error:", c)
                show("Invalid input, please try again")
            else value => return value

# Usage
let age = try_get("Enter age: ", s => s.check_Integer())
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

### Input Functions

| Function         | Returns      | Description                    |
|------------------|--------------|--------------------------------|
| `get_line()`     | `Text`       | Read until newline             |
| `get_word()`     | `Text`       | Read whitespace-delimited word |
| `get_all()`      | `Text`       | Read all remaining input       |
| `get_letters(n)` | `Text`       | Read exactly n codepoints      |
| `get_lines()`    | `List<Text>` | Read all lines                 |
| `get_words()`    | `List<Text>` | Read all words                 |

### Output Functions

| Function                     | Stream | Dispatch | Description             |
|------------------------------|--------|----------|-------------------------|
| `show(value, sep, end)`      | stdout | Static   | Display single value    |
| `show(values..., sep, end)`  | stdout | Dynamic  | Display multiple values |
| `alert(value, sep, end)`     | stderr | Static   | Alert single value      |
| `alert(values..., sep, end)` | stderr | Dynamic  | Alert multiple values   |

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

## See Also

- [Suflae Text](Suflae-Text.md) - Text types and processing
- [RazorForge Console I/O](RazorForge-Console-IO.md) - RazorForge version
