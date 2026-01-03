# Day 8 — Modules & Error Handling

## Learning Objectives
- Import and use modules
- Handle errors with try/except/finally
- Create custom modules
- Understand error types

---

## 1. Importing Modules
```python
import math
print(math.sqrt(16))
```

---

## 2. Error Handling
```python
try:
    x = int(input("Enter a number: "))
except ValueError:
    print("Invalid input!")
finally:
    print("Done.")
```

---

## 3. Custom Modules
Create a file `utils.py`:
```python
def greet(name):
    print(f"Hello, {name}!")
```
Import and use:
```python
import utils
utils.greet("Asha")
```

---

## 4. Error Types
- ValueError, TypeError, FileNotFoundError, etc.

---

## 5. Example
```python
import random
try:
    print(random.randint(1, 10))
except Exception as e:
    print(e)
```
