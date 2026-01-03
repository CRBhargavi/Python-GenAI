# Day 2 — Inputs, Operators & Conditions

## Learning Objectives
- Accept and process user input
- Use arithmetic, comparison, and logical operators
- Write conditional statements (if, elif, else)
- Understand truthy and falsy values in decisions

---

## 1. User Input
Use `input()` to get data from users. Always convert to the needed type.
```python
age = int(input("Enter your age: "))
```

---

## 2. Operators
- Arithmetic: `+`, `-`, `*`, `/`, `//`, `%`, `**`
- Comparison: `==`, `!=`, `>`, `<`, `>=`, `<=`
- Logical: `and`, `or`, `not`

---

## 3. Conditional Statements
```python
if age >= 18:
    print("Adult")
elif age >= 13:
    print("Teenager")
else:
    print("Child")
```

---

## 4. Truthy & Falsy
Falsy: `False`, `None`, `0`, `""`, `[]`, `{}`
Truthy: everything else.

---

## 5. Example
```python
score = int(input("Score: "))
if score >= 50:
    print("Pass")
else:
    print("Fail")
```
