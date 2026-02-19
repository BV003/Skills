# Refactoring

A skill for safely refactoring code while maintaining functionality.

## When to Use

Use this skill when:
- Improving code readability and maintainability
- Reducing technical debt
- Optimizing performance
- Modernizing legacy code
- Extracting reusable components

## Guidelines

### Before Refactoring

1. **Understand the code**: Read and understand what the code does
2. **Check for tests**: Ensure there are tests covering the functionality
3. **Version control**: Make sure changes are tracked in git
4. **Small steps**: Plan incremental changes rather than large rewrites

### Refactoring Techniques

#### Rename Variable/Function
- Use clear, descriptive names
- Follow project naming conventions
- Update all references

#### Extract Function/Method
- Identify cohesive blocks of code
- Extract into well-named functions
- Pass necessary parameters

#### Simplify Conditional Logic
- Replace nested conditionals with guard clauses
- Use early returns
- Extract complex conditions into named functions

#### Remove Duplication
- Identify repeated code patterns
- Extract into shared functions/classes
- Consider creating utility modules

#### Improve Data Structures
- Use appropriate data structures for the task
- Consider immutability
- Simplify complex object hierarchies

### Safety Practices

1. **Run tests frequently**: After each small change
2. **Use version control**: Commit working states often
3. **Keep changes focused**: One refactoring per commit
4. **Don't change behavior**: Refactoring should be invisible to users
5. **Update documentation**: Keep comments and docs in sync

### Testing During Refactoring

- Run existing tests to establish baseline
- Add tests if coverage is insufficient
- Test after each refactoring step
- Consider characterization tests for legacy code

### Code Smells to Address

- **Long methods**: Break into smaller, focused functions
- **Large classes**: Split responsibilities
- **Duplicated code**: Extract shared functionality
- **Long parameter lists**: Use parameter objects or builders
- **Feature envy**: Move methods to appropriate classes
- **Switch statements**: Consider polymorphism

## Examples

### Before:
```python
def process_order(order):
    if order.status == "pending":
        if order.items:
            total = 0
            for item in order.items:
                total += item.price * item.quantity
            if total > 100:
                discount = total * 0.1
                total -= discount
            order.total = total
            order.status = "processed"
            return True
    return False
```

### After:
```python
def process_order(order):
    if not can_process(order):
        return False
    
    order.total = calculate_total(order.items)
    order.status = "processed"
    return True

def can_process(order):
    return order.status == "pending" and order.items

def calculate_total(items):
    total = sum(item.price * item.quantity for item in items)
    return apply_discount(total) if total > 100 else total

def apply_discount(total):
    return total * 0.9
```
