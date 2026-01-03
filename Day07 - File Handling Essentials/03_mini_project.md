# Day 7 — Mini Project

## Project Overview

Create a command-line Notes Organizer that lets users manage notes using file operations. This project helps you practice reading, writing, and handling files in Python.

---

## Project Requirements

Your program should:

1. Welcome the user with a notes header
2. Allow the user to:
	- Add new notes
	- View all notes
	- Delete notes
	- Save notes to a text file
	- Load notes from a file on startup
3. Handle file errors gracefully
4. Print a formatted summary of notes

---

## Step-by-Step Instructions

**Tips & Tricks:**
- Use `with open()` for file operations.
- Use a loop for repeated actions (add, view, delete).
- Handle file errors with try/except.
- Print notes with clear numbering.

1. Create a Python file (e.g., `notes_organizer.py`) and add a header comment
2. Print a notes header with separators
3. Use a loop to allow repeated actions (add, view, delete, quit)
4. Store notes in a list and save/load from a file
5. Handle file errors using try/except

---

## Example Interaction / Output

```
============================
 Welcome to Notes Organizer!
============================

Choose an action:
1. Add note
2. View notes
3. Delete note
4. Quit

> 1
Enter your note: Buy groceries
Note added.

> 2
Your Notes:
1. Buy groceries

> 3
Enter note number to delete: 1
Note deleted.

> 4
Thank you for using Notes Organizer!
```

---

## Bonus Challenges (Optional)

- Validate input (no empty notes)
- Save/load notes to a file
- Add colors or emojis
- Allow user to edit notes

---

## Tips & Hints

- Use comments to explain your logic
- Test with different actions and edge cases
- Use file operations for persistence

Good luck building your Notes Organizer!
