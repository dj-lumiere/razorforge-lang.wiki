# Entity Access Modifiers

## Overview

Suflae/RazorForge uses descriptive access modifiers that clearly express intent for entity members. This document covers
all access control mechanisms available for entities.

## Property Access Control

You can specify different access levels for getters and setters using attributes:

```suflae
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

## Access Modifier Levels

### `private` (Private)

- Accessible only within the same instance
- Cannot be accessed from outside the entity or other instances

```suflae
entity BankAccount:
    private var balance: s32 = 0
    private var pin: Text = "0000"

    public routine get_balance() -> s32:
        return me.balance  # Can access own private members
```

### `public(family)` (Protected)

- Accessible within the entity and its subclasses
- Supports inheritance hierarchies

```suflae
entity Vehicle:
    public(family) var engine: Text = "V6"
    public(family) routine start_engine():
        # Protected method for subclasses
        pass

entity Car from Vehicle:
    public routine drive():
        me.start_engine()  # Can access parent's protected members
```

### `public(module)` (Internal)

- Accessible within the same module/package
- Encapsulates implementation details at module level

```suflae
entity DatabaseConnection:
    public(module) var connection_string: Text
    public(module) routine connect():
        # Internal implementation details
        pass
```

### `public` (Public)

- Accessible from anywhere
- The default visibility for entity members intended for external use

```suflae
entity Calculator:
    public routine add(a: s32, b: s32) -> s32:
        return a + b

    public var result: s32 = 0
```

## Common (Static) Members

Use `common` for entity-level members shared across all instances:

```suflae
entity Counter:
    common private var total_created: s32 = 0
    private var instance_id: s32

    public routine new() -> Counter:
        common total_created += 1
        return Counter(instance_id: common total_created)

    public routine get_total_count() -> s32:
        return total_created
```

## Self and Parent References

### `me` (Self Reference)

- Refers to the current instance (possessive form)
- Use to access instance members, especially when names might be ambiguous

```suflae
entity Person:
    public var name: Text

    public routine set_name(name: Text):
        me.name = name  # Disambiguates parameter from field
```

### `parent` (Super Reference)

- Refers to the parent entity
- Use to call parent methods or access parent members

```suflae
entity Animal:
    public routine speak():
        # Base implementation
        pass

entity Dog from Animal:
    public routine speak():
        parent.speak()  # Call parent method
        # Additional dog-specific behavior
        pass
```

## Complete Example

```suflae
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
    common var company_name: Text = "TechCorp"
    common var total_employees: Integer = 0

    public routine __create__(name: Text, email: Text, department: Text) -> Employee:
        common total_employees += 1
        me.name = name
        me.email = email
        me.department = department
        me.employee_id = generate_id()
        me.start_date = Date.today()
        return me

    public routine get_public_info() -> Text:
        return f"Name: {me.name}, Email: {me.email}"

    public(family) routine get_department_info() -> Text:
        return f"Department: {me.department}"

    private routine get_salary_info() -> Text:
        return f"Salary: ${me.salary}"

entity Manager(Employee):
    public var team_size: s32 = 0

    public routine get_team_info() -> Text:
        # Can access protected parent members
        return f"{me.get_department_info()}, Team Size: {me.team_size}"
```
