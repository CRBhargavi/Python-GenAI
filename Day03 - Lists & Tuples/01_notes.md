# Day 3 — Lists & Tuples

## Learning Objectives
- Create and use lists and tuples
- Access, modify, and slice sequences
- Use common list methods
- Understand immutability of tuples

---

## 1. Lists
Lists are ordered, mutable collections.
```python
fruits = ["apple", "banana", "cherry"]
fruits.append("orange")
fruits[1] = "mango"
```

---

## 2. Tuples
Tuples are ordered, immutable collections.
```python
point = (3, 4)
```

---

## 3. Slicing
```python
numbers = [1, 2, 3, 4, 5]
print(numbers[1:4])  # [2, 3, 4]
```

---

## 4. Common List Methods
- `append()`, `remove()`, `pop()`, `sort()`, `reverse()`, `count()`, `index()`

---

## 5. Example
```python
colors = ["red", "green", "blue"]
for color in colors:
    print(color)
```
