
# Day 4 — Mini Project

## Project Overview

Build a command-line Student Record Keeper that helps users manage student data using dictionaries and sets. This project brings together key-value storage, user input, and basic data operations.

---

## Project Requirements

Your program should:

1. Welcome the user with a header
2. Allow the user to:
	- Add new student records (name, age, grade)
	- Update or remove records
	- Search for a student by name
	- View all student records
	- Optionally, save/load records from a file
3. Use a set to keep track of unique student names
4. Print a formatted summary of all records

---

## Step-by-Step Instructions

**Tips & Tricks:**
- Use a loop for repeated actions (add, update, remove, search, view).
- Use dictionaries for storing records.
- Use sets for unique names.
- Print summaries with clear labels.

1. Create a Python file (e.g., `student_record_keeper.py`) and add a header comment
2. Print a welcoming header with separators
3. Use a loop to allow repeated actions (add, update, remove, search, view, quit)
4. Store records in a dictionary, and use set for unique names
5. Format the output using f-strings
6. Optionally, implement file saving/loading

---

## Example Interaction / Output

```
============================
 Welcome to Student Record Keeper!
============================

Choose an action:
1. Add student
2. Update student
3. Remove student
4. Search student
5. View all records
6. Quit

> 1
Enter name: Rohan
Enter age: 17
Enter grade: A
Student added.

> 5
Student Records:
Name: Rohan | Age: 17 | Grade: A
Unique students: {'Rohan'}

> 6
Thank you for using Student Record Keeper!
```

---

## Bonus Challenges (Optional)

- Validate input (age > 0, grade format)
- Save/load records to a file
- Add more fields (email, city)
- Add colors or emojis

---

## Tips & Hints

- Use comments to explain your logic
- Test with different actions and edge cases
- Use dictionary and set operations for summary features

Good luck building your Student Record Keeper!
