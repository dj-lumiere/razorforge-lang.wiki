# Classes in Cake

## Overview

Classes in Cake provide object-oriented programming capabilities with intuitive, expressive syntax that prioritizes
readability and clarity.

## Basic Class Declaration

```cake
class User:
    # Class body here
    pass
```

## Access Modifiers

Cake uses descriptive access modifiers that clearly express intent.

### Property Access Control

You can specify different access levels for getters and setters using attributes:

```cake
class Account:
    @[everywhere get, onlyme set]
    var balance: Decimal = 0.0  # Public read, private write
    
    @[onlyfamily get, onlyme set]  
    var credit_limit: Decimal = 1000.0  # Protected read, private write
    
    @[everywhere get, onlyhere set]
    var account_number: Text  # Public read, internal write
    
    @[onlyme get, onlyme set]
    var pin: Text  # Fully private (equivalent to just 'onlyme var')
```

This allows fine-grained control over field access without writing explicit getter/setter methods.

### `onlyme` (Private)

- Accessible only within the same instance
- Cannot be accessed from outside the class or other instances

```cake
class BankAccount:
    onlyme var balance: i32 = 0
    onlyme var pin: Text = "0000"
    
    everywhere func get_balance() -> i32:
        return my.balance  # Can access own private members
```

### `onlyfamily` (Protected)

- Accessible within the class and its subclasses
- Supports inheritance hierarchies

```cake
class Vehicle:
    onlyfamily var engine: Text = "V6"
    onlyfamily func start_engine():
        # Protected method for subclasses
        pass

class Car from Vehicle:
    everywhere func drive():
        my.start_engine()  # Can access parent's protected members
```

### `onlyhere` (Internal)

- Accessible within the same module/package
- Encapsulates implementation details at module level

```cake
class DatabaseConnection:
    onlyhere var connection_string: Text
    onlyhere func connect():
        # Internal implementation details
        pass
```

### `everywhere` (Public)

- Accessible from anywhere
- The default visibility for class members intended for external use

```cake
class Calculator:
    everywhere func add(a: i32, b: i32) -> i32:
        return a + b
    
    everywhere var result: i32 = 0
```

## Type-wise (Static) Members

Use `typewise` for class-level members shared across all instances:

```cake
class Counter:
    typewise var total_created: i32 = 0
    onlyme var instance_id: i32
    
    everywhere func new() -> Counter:
        typewise total_created += 1
        return Counter(instance_id: typewise total_created)
    
    everywhere func get_total_count() -> i32:
        return total_created
```

## Self and Parent References

### `my` (Self Reference)

- Refers to the current instance (possessive form)
- Use to access instance members, especially when names might be ambiguous

```cake
class Person:
    everywhere var name: Text
    
    everywhere func set_name(name: Text):
        my.name = name  # Disambiguates parameter from field
```

### `parent` (Super Reference)

- Refers to the parent class
- Use to call parent methods or access parent members

```cake
class Animal:
    everywhere func speak():
        # Base implementation
        pass

class Dog(Animal):
    everywhere func speak():
        parent.speak()  # Call parent method
        # Additional dog-specific behavior
        pass
```

## Complete Example

```cake
class Employee:
    # Private data
    onlyme var salary: Decimal
    onlyme var employee_id: Text
    
    # Protected for subclasses
    onlyfamily var department: Text
    
    # Internal to module
    onlyhere var start_date: Date
    
    # Public interface
    everywhere var name: Text
    everywhere var email: Text
    
    # Shared across all employees
    typewise var company_name: Text = "TechCorp"
    typewise var total_employees: Integer = 0
    
    everywhere func __init__(name: Text, email: Text, department: Text) -> Employee:
        typewise total_employees += 1
        my.name = name
        my.email = email
        my.department = department
        my.employee_id = generate_id()
        my.start_date = Date.today()
        return my
    
    everywhere func get_public_info() -> Text:
        return f"Name: {my.name}, Email: {my.email}"
    
    onlyfamily func get_department_info() -> Text:
        return f"Department: {my.department}"
    
    onlyme func get_salary_info() -> Text:
        return f"Salary: ${my.salary}"

class Manager(Employee):
    everywhere var team_size: i32 = 0
    
    everywhere func get_team_info() -> Text:
        # Can access protected parent members
        return f"{my.get_department_info()}, Team Size: {my.team_size}"
```