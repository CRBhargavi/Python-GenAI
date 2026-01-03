# Day 6 — Functions & Code Reuse

## Learning Objectives
- Define and call functions
- Use parameters and return values
- Write lambda functions
- Understand scope and code reuse

---

## 1. Defining Functions
```python
def greet(name):
    print(f"Hello, {name}!")
```

---

## 2. Parameters & Return Values
```python
def add(a, b):
    return a + b
result = add(3, 5)
```

---

## 3. Lambda Functions
```python
square = lambda x: x * x
print(square(4))
```

---

## 4. Scope
Variables inside functions are local by default.

---

## 5. Example
```python
def is_even(n):
    return n % 2 == 0
print(is_even(10))
```
