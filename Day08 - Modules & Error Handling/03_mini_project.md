# Day 8 — Mini Project

## Project Overview

Create a command-line Utility Helper that performs a useful task (e.g., calculator, file reader) and handles errors using modules and try/except. This project helps you practice importing modules, writing custom modules, and error handling.

---

## Project Requirements

Your program should:

1. Welcome the user with a utility header
2. Perform a useful task (choose one: calculator, file reader, etc.)
3. Use at least one custom module
4. Handle all user errors gracefully with try/except
5. Print clear error messages

---

## Step-by-Step Instructions

**Tips & Tricks:**
- Use `import` for built-in and custom modules.
- Use try/except for error handling.
- Print clear error messages for users.
- Test with different tasks and edge cases.

1. Create a Python file (e.g., `utility_helper.py`) and add a header comment
2. Print a utility header with separators
3. Import and use at least one custom module
4. Use try/except to handle errors
5. Format output and error messages clearly

---

## Example Interaction / Output

```
============================
 Welcome to Utility Helper!
============================

Choose a task:
1. Calculator
2. File Reader
3. Quit

> 1
Enter first number: 10
Enter second number: 0
Choose operation (+, -, *, /): /
Result: Cannot divide by zero!

> 2
Enter filename: missing.txt
Error: File not found.

> 3
Thank you for using Utility Helper!
```

---

## Bonus Challenges (Optional)

- Add more tasks
- Save results to a file
- Add colors or emojis
- Validate input

---

## Tips & Hints

- Use comments to explain your logic
- Test with different tasks and edge cases
- Use modules and error handling for robust code

Good luck building your Utility Helper!
