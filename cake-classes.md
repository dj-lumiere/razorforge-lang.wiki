# Entities in Cake

## Overview

Entities in Cake provide object-oriented programming capabilities with intuitive, expressive syntax that prioritizes
readability and clarity.

## Basic Entity Declaration

```cake
entity User:
    # Entity body here
    pass
```

## Access Modifiers

Cake uses descriptive access modifiers that clearly express intent.

### Property Access Control

You can specify different access levels for getters and setters using attributes:

```cake
entity Account:
    @[public get, private set]
    var balance: Decimal = 0.0  # Public read, private write
    
    @[public(family) get, private set]  
    var credit_limit: Decimal = 1000.0  # Protected read, private write
    
    @[public get, public(module) set]
    var account_number: Text  # Public read, internal write
    
    @[private get, private set]
    var pin: Text  # Fully private (equivalent to just 'private var')
```

This allows fine-grained control over field access without writing explicit getter/setter methods.

### `private` (Private)

- Accessible only within the same instance
- Cannot be accessed from outside the entity or other instances

```cake
entity BankAccount:
    private var balance: s32 = 0
    private var pin: Text = "0000"
    
    public recipe get_balance() -> s32:
        return my.balance  # Can access own private members
```

### `public(family)` (Protected)

- Accessible within the entity and its subclasses
- Supports inheritance hierarchies

```cake
entity Vehicle:
    public(family) var engine: Text = "V6"
    public(family) recipe start_engine():
        # Protected method for subclasses
        pass

entity Car from Vehicle:
    public recipe drive():
        my.start_engine()  # Can access parent's protected members
```

### `public(module)` (Internal)

- Accessible within the same module/package
- Encapsulates implementation details at module level

```cake
entity DatabaseConnection:
    public(module) var connection_string: Text
    public(module) recipe connect():
        # Internal implementation details
        pass
```

### `public` (Public)

- Accessible from anywhere
- The default visibility for entity members intended for external use

```cake
entity Calculator:
    public recipe add(a: s32, b: s32) -> s32:
        return a + b
    
    public var result: s32 = 0
```

## Type-wise (Static) Members

Use `typewise` for entity-level members shared across all instances:

```cake
entity Counter:
    typewise private var total_created: s32 = 0
    private var instance_id: s32
    
    public recipe new() -> Counter:
        typewise total_created += 1
        return Counter(instance_id: typewise total_created)
    
    public recipe get_total_count() -> s32:
        return total_created
```

## Self and Parent References

### `my` (Self Reference)

- Refers to the current instance (possessive form)
- Use to access instance members, especially when names might be ambiguous

```cake
entity Person:
    public var name: Text
    
    public recipe set_name(name: Text):
        my.name = name  # Disambiguates parameter from field
```

### `parent` (Super Reference)

- Refers to the parent entity
- Use to call parent methods or access parent members

```cake
entity Animal:
    public recipe speak():
        # Base implementation
        pass

entity Dog from Animal:
    public recipe speak():
        parent.speak()  # Call parent method
        # Additional dog-specific behavior
        pass
```

## Complete Example

```cake
entity Employee:
    # Private data
    private var salary: Decimal
    private var employee_id: Text
    
    # Protected for subclasses
    public(family) var department: Text
    
    # Internal to module
    public(module) var start_date: Date
    
    # Public interface
    public var name: Text
    public var email: Text
    
    # Shared across all employees
    typewise var company_name: Text = "TechCorp"
    typewise var total_employees: Integer = 0
    
    public recipe __init__(name: Text, email: Text, department: Text) -> Employee:
        typewise total_employees += 1
        my.name = name
        my.email = email
        my.department = department
        my.employee_id = generate_id()
        my.start_date = Date.today()
        return my
    
    public recipe get_public_info() -> Text:
        return f"Name: {my.name}, Email: {my.email}"
    
    public(family) recipe get_department_info() -> Text:
        return f"Department: {my.department}"
    
    private recipe get_salary_info() -> Text:
        return f"Salary: ${my.salary}"

entity Manager(Employee):
    public var team_size: s32 = 0
    
    public recipe get_team_info() -> Text:
        # Can access protected parent members
        return f"{my.get_department_info()}, Team Size: {my.team_size}"
```