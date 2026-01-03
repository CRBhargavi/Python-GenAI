# Day 5 — Loops in Python

## Learning Objectives
- Use for and while loops
- Control loop flow with break and continue
- Iterate over sequences
- Write nested loops

---

## 1. For Loops
```python
for i in range(5):
    print(i)
```

---

## 2. While Loops
```python
count = 0
while count < 3:
    print(count)
    count += 1
```

---

## 3. Break & Continue
```python
for num in range(10):
    if num == 5:
        break
    if num % 2 == 0:
        continue
    print(num)
```

---

## 4. Nested Loops
```python
for i in range(2):
    for j in range(3):
        print(i, j)
```

---

## 5. Example
```python
names = ["Asha", "Ravi", "Meera"]
for name in names:
    print(f"Hello, {name}!")
```
