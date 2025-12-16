# Console I/O Operations

Console I/O operations use three distinct routines for the three standard streams:

- `get_*()`—Get from console input, stdin equivalent
- `show()`—Show into the console window, stdout equivalent
- `alert()`—Alert into the console window, stderr equivalent

This separation provides clear distinction between user input, program output, and debug/error information.

## Standard Input (stdin)

### Reading User Input

```razorforge
routine start() {
    # Read a line from stdin
    let name = get_line()  # @prelude - no import needed
}
```

### Input Validation

```razorforge
# Read with validation
let age = loop {
    when get_line().check_s32() {  # @prelude - no qualification needed
        is Crashable => show_line("Please enter a valid number")
        value when value < 0 or value > 150 => show_line("Age must be between 0 and 150")
        else value => value
    }
}
```

## Standard Output (stdout)

### showing Output

```razorforge
routine start() {
    # Write with newline
    show_line("Hello, world!")  # @prelude - no import needed

    # Write without newline
    show("Name: ")  # @prelude - no import needed

    # Formatted output
    let name = "Alice"
    let age = 30
    show_line("User: {name}, Age: {age}")
}
```

### Formatted show

```razorforge
# show with colors (if terminal supports it)
show_colored("Success!", color: Green)
show_colored("Error!", color: Red)
```

## Standard Error (stderr)

### Debug and Error Output

```razorforge
routine start() {
    # Debug information
    alert_line("Starting application...")  # @prelude - no import needed
}
```

### Conditional Debug Output

```razorforge
# Debug only in debug builds
when DEBUG {
    alert_line("Debug mode active")
    alert_line("Memory usage: {get_memory_usage()}")
}
```

## Suflae Simplifications

In Suflae, console I/O uses the same three routines:

```suflae
routine start():
    # Input
    show("What's your name? ")  # @prelude - no import needed
    let name = get_line()  # @prelude - no qualification needed

    # Output
    show_line(f"Hello, {name}!")  # @prelude - no import needed

    # Debug
    alert("User interaction completed")
```

## Interactive Applications

### Menu Systems

```razorforge
routine show_menu() -> s32 {
    show_line("Choose an option:")
    show_line("1. Create file")
    show_line("2. Read file")
    show_line("3. Delete file")
    show_line("0. Exit")

    loop {
        show("Enter choice (0-3): ")
        let choice = get_line()  # @prelude - no Console. prefix
        when choice.check_s32() {
            is Crashable => show_line("Invalid choice, please try again")
            n when 0 <= n <= 3 => return n
            _ => show_line("Invalid choice, please try again")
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
    show(f"\r[{bar}] {percent}%")
    
    if current == total {
        show_line("")  # New line when complete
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
routine get!<T>(prompt: Text, parser: Hijacked<Routine<(Hijacked<Text>), Result<T>>) -> T {
    loop {
        show(prompt)
        let text = get_line()  # @prelude - no Console. prefix
        when parser(text) {
            is Crashable c => {
                alert_line("Parse error: {c}")  # @prelude - no Console. prefix
                show_line("Invalid input, please try again")
            }
            value => return value
        }
    }
}

# Usage
let age = try_get("Enter age: ", s => check_s32(s))
```

## Stream Redirection

Console I/O respects standard Unix stream redirection:

```bash
# Redirect stdout to file (show goes to file)
./app > output.txt

# Redirect stderr to file (debug goes to file) 
./app 2> errors.txt

# Redirect stdin from file (input reads from file)
./app < input.txt

# Redirect all streams
./app < input.txt > output.txt 2> errors.txt
```

## Best Practices

1. **Use appropriate streams**:
    - `get` for user interaction
    - `show` for program output
    - `alert` for diagnostics and errors

2. **Validate input**: Always check user input for validity

3. **Provide clear prompts**: Tell users what input is expected

4. **Handle errors gracefully**: Don't crash on bad input

5. **Respect redirection**: Your app should work with piped I/O

## Performance Considerations

| Operation     | Performance | Buffering     | Notes                |
|---------------|-------------|---------------|----------------------|
| `get_line()`  | Slow        | Line buffered | Waits for user input |
| `show()`      | Fast        | Buffered      | Batched output       |
| `show_line()` | Fast        | Line buffered | Flushes on newline   |
| `alert()`     | Fast        | Unbuffered    | Immediate output     |

For high-performance applications, batch show output and minimize alert output in release builds.
