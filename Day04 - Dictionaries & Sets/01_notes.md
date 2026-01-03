# Day 4 — Dictionaries & Sets

## Learning Objectives
- Create and use dictionaries and sets
- Access, add, and remove dictionary items
- Use sets for unique values
- Apply dictionary and set methods

---

## 1. Dictionaries
Dictionaries store key-value pairs.
```python
student = {"name": "Asha", "age": 21}
student["grade"] = "A"
```

---

## 2. Sets
Sets store unique, unordered items.
```python
numbers = {1, 2, 3, 2}
print(numbers)  # {1, 2, 3}
```

---

## 3. Dictionary Methods
- `keys()`, `values()`, `items()`, `get()`, `pop()`, `update()`

---

## 4. Set Methods
- `add()`, `remove()`, `union()`, `intersection()`, `difference()`

---

## 5. Example
```python
scores = {"math": 90, "science": 85}
for subject, score in scores.items():
    print(f"{subject}: {score}")
```
