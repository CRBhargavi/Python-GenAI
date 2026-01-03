# Day 2 — Practice Exercises

## How to Use These Exercises

Work through each exercise in a separate Python file. Read the instructions, follow the hints, and use comments to explain your logic. Experiment and tweak your code for deeper understanding.


### Exercise 1 — Age Group Identifier
### Extension — Input Validation & Error Handling
**Goal:** Make your programs robust.
1. Add checks for valid input (e.g., age > 0, numbers only).
2. Use try/except to handle errors gracefully.

---
### Extension — Advanced Conditionals
**Goal:** Practice nested ifs and match/case (Python 3.10+).
1. Write a program that uses nested if statements for complex decisions.
2. Try match/case for multiple options.
**Tips & Tricks:**
- Use `int()` to convert input to a number.
- Use `if/elif/else` for clear logic.
- Test with different ages to see results.

**Goal:** Practice user input, type conversion, and conditionals.
1. Ask the user for their age.
2. Print whether the user is a child (age < 13), teenager (13–17), or adult (18+).
**Hint:** Use `int()` for input and `if/elif/else` for logic.

---

### Exercise 2 — Interactive Calculator

**Tips & Tricks:**
- Use `float()` for numbers.
- Handle invalid operators with an `else` block.
- Print results using f-strings.

**Goal:** Practice arithmetic operations and input handling.
1. Ask for two numbers and an operator (+, -, *, /).
2. Perform the calculation and print the result.
**Hint:** Use `float()` for numbers and handle invalid operators.

---

### Exercise 3 — Truthy/Falsy Tester

**Tips & Tricks:**
- Use `if value:` and `else:` to check truthiness.
- Try different types of input (numbers, strings, lists).
- Print explanations for each case.

**Goal:** Understand how Python evaluates truthy and falsy values.
1. Ask the user for any value (string, number, etc.).
2. Print whether the value is truthy or falsy.
**Hint:** Use `if value:` and `else:` to check.

---

### Exercise 4 — Password Strength Checker

**Tips & Tricks:**
- Use `len()` to check password length.
- Use `any(char.isdigit() for char in password)` to check for numbers.
- Print feedback for strong/weak passwords.

**Goal:** Practice string operations and conditionals.
1. Ask the user for a password.
2. Print if the password is strong (length >= 8 and contains a number).
**Hint:** Use `len()` and `any(char.isdigit() for char in password)`.

---

### Exercise 5 — Discount Receipt Generator

**Tips & Tricks:**
- Use `float()` for amount.
- Use f-strings for output formatting.
- Test with amounts above and below 1000.

**Goal:** Practice conditionals and output formatting.
1. Ask for purchase amount.
2. Print discount (10%) if amount > 1000, else print no discount.
**Hint:** Use `float()` for amount and f-strings for output.

---

**Extra Challenge:**
For each exercise, add your own twist—change variable names, add more fields, or try new calculations. The more you experiment, the better you’ll understand Python!
