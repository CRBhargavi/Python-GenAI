
# Day 3 — Mini Project

## Project Overview

Create a command-line Grocery List Organizer that helps users manage their shopping items efficiently. This project brings together your knowledge of lists, tuples, user input, and basic operations.

---

## Project Requirements

Your program should:

1. Greet the user with a friendly welcome message
2. Allow the user to:
	- Add items to their grocery list
	- Remove items from the list
	- View all current items
	- See the total number of items
	- Optionally, save/load the list from a file
3. Use a tuple to display a summary of the first and last items added
4. Print a neatly formatted summary of the grocery list

---

## Step-by-Step Instructions

**Tips & Tricks:**
- Use a loop for user actions (add, remove, view).
- Use `append()` and `remove()` for list management.
- Use a tuple for first/last item summary.
- Print the list after each change.

1. Set up your Python file (e.g., `grocery_list_manager.py`) and add a header comment
2. Display a welcoming header using print statements
3. Use a loop to repeatedly ask the user for actions (add, remove, view, quit)
4. Store items in a list, and use list methods for adding/removing
5. When viewing the list, show:
	- All items (one per line)
	- Total count
	- First and last items as a tuple
6. Format the output using f-strings for clarity
7. Optionally, implement file saving/loading for persistence

---

## Example Interaction / Output

```
==============================
 Welcome to Grocery List Organizer!
==============================

Choose an action:
1. Add item
2. Remove item
3. View list
4. Quit

> 1
Enter item to add: Apples
> 1
Enter item to add: Bread
> 3

Your Grocery List:
- Apples
- Bread
Total items: 2
First & Last items: ('Apples', 'Bread')

> 2
Enter item to remove: Apples
Item removed.

> 3
Your Grocery List:
- Bread
Total items: 1
First & Last items: ('Bread', 'Bread')

> 4
Thank you for using Grocery List Organizer!
```

---

## Bonus Challenges (Optional)

- Validate input (no empty items, no duplicates)
- Save/load the grocery list to a text file
- Allow the user to clear the entire list
- Add categories for items (e.g., Fruits, Dairy)

---

## Tips & Hints

- Use comments to explain your logic
- Test with different actions and edge cases
- Use list and tuple operations for summary features

Good luck building your Grocery List Organizer!
