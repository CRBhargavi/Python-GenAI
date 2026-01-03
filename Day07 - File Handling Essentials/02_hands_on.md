# Day 7 — Practice Exercises

## How to Use These Exercises

Work through each exercise in a separate Python file. Read the instructions, follow the hints, and use comments to explain your logic. Experiment and tweak your code for deeper understanding.


### Exercise 1 — Text File Reader
### Extension — File Context Managers
**Goal:** Use context managers for safe file handling.
1. Use `with open()` for reading and writing files.

---
### Extension — Reading Large Files
**Goal:** Efficiently process big files.
1. Read a file line by line and count lines.

---
### Extension — Working with Encodings
**Goal:** Handle different text encodings.
1. Open and read a file with UTF-8 and other encodings.
**Goal:** Practice reading files.
1. Read and print the contents of a text file (e.g., sample.txt).
2. Handle file not found errors.

**Tips & Tricks:**
- Use `with open(filename, "r") as f:` for safe file handling.
- Catch errors with `try/except FileNotFoundError:`.
- Always close files (the `with` statement does this for you).

---

### Exercise 2 — Text File Writer

**Goal:** Practice writing to files.
1. Ask the user for a note and write it to a file.
2. Confirm that the note was saved.

**Tips & Tricks:**
- Use `with open(filename, "w") as f:` to write safely.
- Writing overwrites the file; use "a" mode to append.
- Print a message after saving to confirm success.

---

### Exercise 3 — JSON Saver

**Goal:** Practice saving data in JSON format.
1. Create a dictionary and save it to a JSON file.
2. Read the file back and print the data.

**Tips & Tricks:**
- Use `import json` and `json.dump()` to save, `json.load()` to read.
- Always open JSON files in text mode ("w" or "r").
- Print the loaded data to check correctness.

---

### Exercise 4 — CSV Creator

**Goal:** Practice saving lists to CSV files.
1. Create a list of records (e.g., students).
2. Save the list to a CSV file and print confirmation.

**Tips & Tricks:**
- Use `import csv` and `csv.writer()` for writing.
- Open CSV files with `newline=""` to avoid blank lines.
- Print a message after saving to confirm success.

---

### Exercise 5 — Error Handler

**Goal:** Practice error handling with files.
1. Try to open a missing file and handle the error gracefully.

**Tips & Tricks:**
- Use `try/except FileNotFoundError:` to catch missing files.
- Print a user-friendly error message.
- Test with both existing and missing files to see behavior.

---

**Extra Challenge:**
For each exercise, add your own twist—change file names, add more fields, or try new file formats. The more you experiment, the better you’ll understand Python file handling!
