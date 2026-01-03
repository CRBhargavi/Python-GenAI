# Day 1 — Practice Exercises

## Instructions
- Complete each exercise in a Python file
- Use comments to explain your logic
- Use f-strings for all outputs


## Exercise 1 — Personal Profile
### Extension — Real-World Data Scenario
**Goal:** Practice using variables and types in a real context.
1. Create variables for a product (name, price, quantity, in_stock).
2. Print a summary and calculate total value if in stock.

---
### Extension — Code Refactoring Challenge
**Goal:** Improve messy code for readability.
1. Take a block of code with poor variable names and formatting.
2. Refactor it to use clear names, comments, and f-strings.
- Name

## How to Use These Exercises

Work through each exercise in a separate Python file. Read the instructions, follow the hints, and use comments to explain your logic. Try to experiment and tweak your code for deeper understanding.

---

### Exercise 1 — Build Your Profile

**Tips & Tricks:**
- Use descriptive variable names for clarity.
- Use `type()` to check data types.
- Try changing values and see how output changes.

**Goal:** Practice variables, data types, and output formatting.

1. Create variables for your name, age, height (in cm), favorite technology, years of experience, and whether you are learning Python (True/False).
2. Print each value and its data type using `type()`.
3. Use f-strings to format your output.
**Hint:** Try changing the values and see how the output changes.

---

### Exercise 2 — Simple Billing Calculator

**Tips & Tricks:**
- Use `float()` for prices and percentages.
- Use f-strings for neat output.
- Test with different values to see how calculations change.

**Goal:** Practice arithmetic operations and input conversion.

1. Ask the user for item name, unit price, quantity, and discount percentage.
2. Calculate subtotal, discount amount, and final total.
3. Print a formatted receipt using f-strings.
**Hint:** Use `float()` for prices and percentages. Test with different values.

---

### Exercise 3 — Interactive User Info

**Tips & Tricks:**
- Use `int()` for birth year and favorite number.
- Use f-strings for summary output.
- Try edge cases (e.g., birth year = 2024).

**Goal:** Practice user input, type conversion, and calculations.

1. Ask for first name, last name, birth year, and favorite number.
2. Calculate age (assume current year is 2024) and double the favorite number.
3. Print a summary with all details.
**Hint:** Use `int()` for birth year and favorite number. Try edge cases (e.g., birth year = 2024).

---

### Exercise 4 — Truthy/Falsy Explorer

**Tips & Tricks:**
- Use `if value:` and `else:` to check truthiness.
- Add more values to the list to experiment.
- Print explanations for each value.

**Goal:** Understand how Python evaluates truthy and falsy values.

1. Create a list with these values: `0, 1, "", "AI", [], [10], None, True, False, "False"`
2. Loop through the list and print each value, whether it is truthy or falsy, and a short explanation.
**Hint:** Use `if value:` and `else:` to check. Try adding more values to the list.

---

### Exercise 5 — Math Operations Practice

**Tips & Tricks:**
- Use `int()` or `float()` for input.
- Try negative and zero values.
- Format output for clarity using f-strings.

**Goal:** Practice arithmetic operators and output formatting.

1. Ask the user for two numbers.
2. Calculate and print the results of addition, subtraction, multiplication, division, floor division, modulus, and exponentiation.
3. Format the output for clarity.
**Hint:** Use `int()` or `float()` for input. Try negative and zero values.

---

### Exercise 6 — Eligibility Checker

**Tips & Tricks:**
- Convert yes/no to boolean using `.lower() == "yes"`.
- Use logical operators for multiple conditions.
- Print a summary for easy review.

**Goal:** Practice logical operators and conditionals.

1. Ask the user for age and if they have a driving license (yes/no).
2. Determine and print:
	- Can drive (age >= 18 and has license)
	- Teenager (13 <= age < 18)
	- Senior citizen (age >= 60)
	- Eligible to vote (age >= 18)
3. Print a summary of eligibility.
**Hint:** Convert yes/no to boolean using `.lower() == "yes"`.

---

**Extra Challenge:**
For each exercise, add your own twist—change variable names, add more fields, or try new calculations. The more you experiment, the better you’ll understand Python!
