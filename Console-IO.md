# Console I/O Operations

Console I/O operations use three distinct routines for the three standard streams:

- `input()`—Get from console input, stdin equivalent
- `show()`—Show into the console window, stdout equivalent
- `alert()`—Alert into the console window, stderr equivalent

This separation provides clear distinction between user input, program output, and debug/error information.

## Standard Input (stdin)

### Reading User Input

```razorforge
import console/input_line

routine main() {
    # Read a line from stdin
    let name = input_line()
}
```

### Input Validation

```razorforge
# Read with validation
let age = loop {
    when input_line("Enter your age: ").check_s32() {
        is Error => show_line("Please enter a valid number")
        value when value < 0 or value > 150 => show_line("Age must be between 0 and 150")
        else value => value
    }
}
```

## Standard Output (stdout)

### showing Output

```razorforge
import Console/{show, show_line}

routine main() {
    # Write with newline
    show_line("Hello, world!")
    
    # Write without newline
    show("Name: ")
    
    # Formatted output
    let name = "Alice"
    let age = 30
    show_line("User: {name}, Age: {age}")
}
```

### Formatted show

```razorforge
# show formatted data
show.print_table([
    ["Name", "Age", "City"],
    ["Alice", "30", "New York"],
    ["Bob", "25", "London"]
])

# show with colors (if terminal supports it)
show_colored("Success!", color: Green)
show_colored("Error!", color: Red)
```

## Standard Error (stderr)

### Debug and Error Output

```razorforge
import Console/alert

routine main() {
    # Debug information
    alert_line("Starting application...")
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
import Console/{input_line, show, show_line, alert}

routine main():
    # Input
    let name = input_line(prompt: "What's your name? ")

    # Output
    show_line(f"Hello, {name}!")

    # Debug
    alert("User interaction completed")
```

## Interactive Applications

### Kind Systems

```razorforge
routine show_menu() -> s32 {
    show_line("Choose an option:")
    show_line("1. Create file")
    show_line("2. Read file")
    show_line("3. Delete file")
    show_line("0. Exit")

    loop {
        let choice = input_line(prompt: "Enter choice (0-3): ")
        when choice.try_s32() {
            is None => show_line("Invalid choice, please try again")
            n when n >= 0 and n <= 3 => return n
            _ => show_line("Invalid choice, please try again")
        }
    }
}
```

### Progress Indicators

```razorforge
# Simple progress bar
routine show_progress(current: int, total: int) {
    let percent = (current * 100) / total
    let bar_length = 50
    let filled = (current * bar_length) / total
    
    let bar = "=".repeat(filled) + " ".repeat(bar_length - filled)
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
routine safe_input<T>(prompt: Text, parser: Hijacked<routine<(Hijacked<Text>), Result<T>>) -> T {
    loop {
        let input_text = input.read_line(prompt)
        when input_text.parser() {
            is Error error => {
                debug.error(f"Parse error: {error}")
                show.write_line("Invalid input, please try again")
            }
            value => return value
        }
    }
}

# Usage
let age = safe_input("Enter age: ", s => check_s32(s))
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
    - `input` for user interaction
    - `show` for program output
    - `alert` for diagnostics and errors

2. **Validate input**: Always check user input for validity

3. **Provide clear prompts**: Tell users what input is expected

4. **Handle errors gracefully**: Don't crash on bad input

5. **Respect redirection**: Your app should work with piped I/O

## Performance Considerations

| Operation      | Performance | Buffering     | Notes                |
|----------------|-------------|---------------|----------------------|
| `input_line()` | Slow        | Line buffered | Waits for user input |
| `show()`       | Fast        | Buffered      | Batched output       |
| `show_line()`  | Fast        | Line buffered | Flushes on newline   |
| `alert()`      | Fast        | Unbuffered    | Immediate output     |

For high-performance applications, batch show output and minimize alert output in release builds.
