# Day 7 — File Handling Essentials

## Learning Objectives
- Read and write text files
- Work with .json and .csv files
- Handle file errors safely
- Use context managers (`with` statement)

---

## 1. Reading Text Files
```python
with open("sample.txt", "r") as f:
    content = f.read()
    print(content)
```

---

## 2. Writing Text Files
```python
with open("output.txt", "w") as f:
    f.write("Hello, world!")
```

---

## 3. Working with JSON
```python
import json
data = {"name": "Asha", "age": 21}
with open("data.json", "w") as f:
    json.dump(data, f)
```

---

## 4. Working with CSV
```python
import csv
with open("data.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["name", "age"])
    writer.writerow(["Asha", 21])
```

---

## 5. Error Handling
```python
try:
    with open("missing.txt", "r") as f:
        print(f.read())
except FileNotFoundError:
    print("File not found.")
```
