# Day 1 — Python Building Blocks

## Learning Objectives

By the end of Day 1, you will be able to:
1. Store and reuse data using variables
2. Identify and work with core Python data types
3. Format output cleanly using f-strings
4. Accept and process user input
5. Understand how Python evaluates truthy and falsy values
6. Apply arithmetic, comparison, and logical operators

---

## 1. Why Python Building Blocks Matter

Every Python program — from simple scripts to GenAI-powered apps — relies on a few core ideas. Today’s concepts form the base layer for everything you’ll build later.

---

## 2. Core Concepts Explained

### Variables — Storing Information
A variable is a named reference to a value stored in memory.

```python
username = "Anita"
score = 92
```

#### Naming Guidelines
- Start with a letter or underscore
- Can contain letters, numbers, underscores
- Case-sensitive (`Score` ≠ `score`)
- Use meaningful names

Bad:
```python
x = 25
```
Good:
```python
user_age = 25
```

---

### Data Types — What Kind of Data Are You Storing?
Python automatically assigns a data type based on the value.

#### Common Built-in Types
- String (`str`): text
- Integer (`int`): whole numbers
- Float (`float`): decimal numbers
- Boolean (`bool`): True or False
- NoneType (`None`): no value assigned

Check a value’s type:
```python
print(type(language))
```

---

### f-strings — Clean Output Formatting
f-strings allow you to embed variables directly inside text.

```python
name = "Ravi"
age = 30
print(f"{name} is {age} years old")
```

Formatting example:
```python
price = 249.987
print(f"Final price: ₹{price:.2f}")
```

---

### Taking User Input
Python uses `input()` to read data from users.

```python
city = input("Enter your city: ")
```

`input()` always returns a string. Convert when needed:
```python
age = int(input("Enter age: "))
height = float(input("Enter height: "))
```

---

### Truthy and Falsy Values
Python treats some values as False when evaluated in conditions.

Falsy: `False`, `None`, `0`, `0.0`, `""`, `[]`, `{}`
Everything else is Truthy.

Example:
```python
if "":
    print("Won't run")
if "AI":
    print("This runs")
```

---

### Operators — Working With Values

#### Arithmetic Operators
```python
a = 12
b = 5
a + b   # Addition
a - b   # Subtraction
a * b   # Multiplication
a / b   # Division
a // b  # Floor division
a % b   # Remainder
a ** b  # Power
```

#### Comparison Operators
```python
x = 10
y = 20
x == y
x != y
x > y
x < y
x >= y
x <= y
```

#### Logical Operators
```python
age = 22
has_id = True
age >= 18 and has_id
age < 18 or has_id
not has_id
```

---

## 3. Instructor Demonstrations

### Example 1 — Variables & Types
```python
employee = "Meera"
experience = 3
salary = 75000.50
is_remote = True
print(f"Employee: {employee}")
print(f"Experience: {experience} years")
print(f"Salary: ₹{salary}")
print(f"Remote: {is_remote}")
```

### Example 2 — f-strings with Formatting
```python
item = "Headphones"
unit_price = 1999
quantity = 2
total = unit_price * quantity
print(f"""
Item: {item}
Unit Price: ₹{unit_price}
Quantity: {quantity}
Total: ₹{total}
""")
```

### Example 3 — User Input Flow
```python
first = input("First name: ")
last = input("Last name: ")
year = int(input("Birth year: "))
current_year = 2024
age = current_year - year
print(f"Hello {first} {last}, you are {age} years old.")
```

### Example 4 — Truthy / Falsy Check
```python
items = [0, "", [], "Python", [1], None]
for item in items:
    print(f"{repr(item):10} -> {'Truthy' if item else 'Falsy'}")
```

---

## 4. Key Takeaways
- Variables store reusable data
- Python infers data types automatically
- f-strings are the recommended formatting method
- `input()` returns strings — convert when required
- Some values behave as False in conditions
- Operators help calculate, compare, and decide
