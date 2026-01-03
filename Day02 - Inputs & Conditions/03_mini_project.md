
# Day 2 — Mini Project

## Project Overview

Create a command-line Smart Calculator that lets users perform basic arithmetic operations interactively. This project combines user input, operators, and conditional logic.

---

## Project Requirements

Your program should:

1. Greet the user with a calculator header
2. Ask for two numbers and an operation (+, -, *, /)
3. Perform the calculation and display the result
4. Handle division by zero gracefully
5. Allow the user to perform multiple calculations until they choose to exit

---

## Step-by-Step Instructions

**Tips & Tricks:**
- Use a loop for repeated calculations.
- Use `float()` for numbers.
- Handle division by zero with an `if` check.
- Print results using f-strings.

1. Create a Python file (e.g., `smart_calculator.py`) and add a header comment
2. Print a calculator header with separators
3. Use a loop to allow repeated calculations
4. Use `input()` to get numbers and operation
5. Use conditional statements to perform the correct operation
6. Handle errors (e.g., division by zero, invalid input)
7. Format the output using f-strings

---

## Example Interaction / Output

```
============================
	Welcome to Smart Calculator
============================

Enter first number: 10
Enter second number: 0
Choose operation (+, -, *, /): /
Result: Cannot divide by zero!

Enter first number: 15
Enter second number: 5
Choose operation (+, -, *, /): *
Result: 15 * 5 = 75

Do you want to calculate again? (yes/no): no
Thank you for using Smart Calculator!
```

---

## Bonus Challenges (Optional)

- Support more operations (//, %, **)
- Validate input (numbers, valid operation)
- Save calculation history to a file
- Add colors or emojis

---

## Tips & Hints

- Use comments to explain your logic
- Test with different operations and edge cases
- Use f-strings for formatting

Good luck building your Smart Calculator!
