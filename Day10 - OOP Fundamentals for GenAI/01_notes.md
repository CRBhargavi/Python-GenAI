# Day 10 — OOP Fundamentals for GenAI

## Learning Objectives
- Understand classes and objects
- Use constructors and attributes
- Apply OOP concepts to GenAI
- Design simple class systems

---

## 1. Classes & Objects
```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

user = Person("Asha", 21)
print(user.name)
```

---

## 2. Methods
```python
class Calculator:
    def add(self, a, b):
        return a + b
calc = Calculator()
print(calc.add(2, 3))
```

---

## 3. OOP for GenAI
Classes help organize prompts, templates, and workflows.

---

## 4. Example: PromptTemplate
```python
class PromptTemplate:
    def __init__(self, template):
        self.template = template
    def format(self, **kwargs):
        return self.template.format(**kwargs)

pt = PromptTemplate("Hello, {name}!")
print(pt.format(name="Asha"))
```
