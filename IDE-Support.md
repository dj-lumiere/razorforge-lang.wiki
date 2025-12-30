# A First-Class Tooling Experience

## Philosophy: The IDE as a Partner

We believe that a modern programming language is incomplete without a first-class tooling experience. A great
language should not just have a powerful compiler; it should feel intuitive and empowering within an Integrated
Development Environment (IDE).

Suflae and RazorForge were designed from the ground up with the IDE in mind. Our core philosophies—"Developer
Happiness" in Suflae and "Explicit over Implicit" in RazorForge—extend directly to how your editor understands,
helps, and guides you. The goal is to make the IDE an active partner in the development process, helping you write
correct, maintainable, and efficient code.

This is achieved through several key principles:

- Intelligent Code Completion: Leveraging the strong, static type system to provide accurate and context-aware
  suggestions.
- Interactive Diagnostics: The compiler's helpful errors are rendered directly in the editor, with one-click suggestions
  to fix common mistakes
- Deep Understanding of the Memory Model: The IDE doesn't just see text; it understands RazorForge's unique memory
  tokens and visually represents their state.
- Seamless Refactoring: Tools that allow you to restructure your code with confidence.
- Integrated Debugging: A debugger that understands the nuances of both Suflae's async model and RazorForge's low-level
  control.

## Feature Showcase

Imagine an IDE that doesn't just check your syntax but visualizes your language's core principles.

### 1. Live Memory Token Tracking (RazorForge)

RazorForge's safety is built on the Invalidation Principle: creating a memory token invalidates the source variable.
Our tooling makes this fundamental rule impossible to ignore.

**Instantly Visualize the "Story of Memory"**

When you create a token like `share()`, the IDE visually marks the original variable as "invalidated."
It's greyed out with a strikethrough, and hovering over it explains exactly where its link was transferred. This
provides an immediate, visual feedback loop that turns a complex memory model into an intuitive experience. You
don't just learn the rules; you see them in action.

### 2. Context-Aware Assists (Suflae)

Suflae's compiler is designed to provide helpful, actionable error messages. The IDE turns these suggestions into
interactive fixes.

**One-Click Correctness**

Imagine you've forgotten to mark a shared entity for a concurrent task. Instead of a cryptic error message, the IDE
highlights the exact line and presents the compiler's suggestion as a refactoring option. You see the problem, you
see the solution, and you fix it with a single click. This is "Developer Happiness" in action.

```
# Before: Compiler Error
let doc = Document("Report", [])
spawn_task(worker, doc)  # <- Error: Document is not thread-safe.
```

IDE Suggestion: `Change to 'let doc = Document("Report", []).share()'` [Click to Apply]

```
# After: Correct Code
let doc = Document("Report", []).share()
spawn_task(worker, doc)
```

### 3. The "Danger Zone" Visualizer (RazorForge)

Our philosophy is to be honest about unsafety. When you need absolute control, you enter a `danger!`block. The IDE
ensures you—and your entire team—understand the gravity of that choice.

**Visual Demarcation for Unsafe Code**

Any code inside a `danger!` block is rendered with a distinct, subtle background color. This serves as a constant,
ambient reminder that the normal safety rails are off. Hovering over the `danger!` keyword provides a stern tooltip
explaining what checks have been disabled, encouraging developers to keep these blocks as small and well-documented
as possible.

### 4. Rich Documentation on Hover

The IDE parses the `###` documentation syntax to provide rich, formatted tooltips for any `routine`, `entity`, or
`record`.

**Your Documentation, Integrated**

Hover over any routine call, and the IDE will instantly display its purpose, arguments, return values, and usage
examples—exactly as you wrote them. This makes libraries easier to explore and reduces the need to constantly switch
between your code and its documentation.

## The Vision: A Language-Aware IDE

Our goal is to create an IDE experience that is deeply aware of the unique features and philosophies of Suflae and
RazorForge. By providing visual feedback for memory management, interactive compiler assists, and clear warnings for
unsafe code, we reduce the cognitive load on the developer and help prevent bugs before they are ever compiled.

A great language deserves great tooling. We consider it part of the core project.

## Current Status

We are actively developing a Language Server Protocol (LSP) implementation. This will allow us to provide a
consistent, high-quality experience across a wide range of popular editors, including Visual Studio Code, JetBrains
Platform, and
many others.
