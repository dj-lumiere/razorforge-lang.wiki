# Hello World Examples

## Suflae Version

```suflae
# hello.sf
show("Hello from Suflae! 🍰")
```

### Running:

```bash
suflae hello.sf
```

## RazorForge Version

```razorforge
# hello.rf
import Console/{show}

routine start() {
    show("Hello from RazorForge! ⚔️")
}
```

### Running:

```bash
razorforge build hello.rf
./hello
```

## Interactive Versions

### Suflae—With User Input

```suflae
import Console/{show, input_line}

routine start():
    show("What's your name?")
    let name = input_line()
    
    unless name:
        show("No name provided!")
        return
    
    show(f"Hello, {name}! Welcome to Suflae!")
```

### RazorForge—With Error Handling

```razorforge
import Console/{show, input_line}

routine start() {
    show("What's your name?")
    
    # Unhappy path first
    when check_input_line() {
        is Error e => show(f"Error reading input: {e}"),
        name => show(f"Hello, {name}! Welcome to RazorForge!")
    }
}
```
