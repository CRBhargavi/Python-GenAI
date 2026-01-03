# Day 1 — Mini Project

## Project Overview

Design a command-line User Profile Builder that collects and summarizes user information. This project brings together variables, data types, f-strings, user input, and basic calculations.

---

## Project Requirements

Your program should:

1. Welcome the user with a friendly greeting
2. Collect the following details:
	- First and last name
	- Age
	- Email
	- City
	- Number of programming languages known
	- Favorite language
	- Years of coding experience
	- Student status (yes/no)
3. Calculate and display:
	- Birth year (current year - age)
	- Experience level (Beginner, Intermediate, Advanced)
	- Average languages learned per year
4. Print a formatted summary with all info and a personalized message

---

## Step-by-Step Instructions

**Tips & Tricks:**
- Use `input()` for user data collection.
- Use `int()` for age and numbers.
- Use f-strings for formatted output.
- Handle edge cases (e.g., experience = 0).
- Print a summary with clear labels.

1. Create a Python file (e.g., `user_profile_builder.py`) and add a header comment
2. Print a welcoming header with separators
3. Use `input()` to collect each piece of information
4. Convert age and numbers to integers/floats as needed
5. Calculate birth year, experience level, and average languages/year
6. Use f-strings to format and display the summary
7. Add a personalized message based on experience level

---

## Example Interaction / Output

```
====================================
 Welcome to the User Profile Builder!
====================================

Please enter your details:
First Name: Priya
Last Name: Sharma
Age: 28
Email: priya.sharma@email.com
City: Bengaluru
Programming languages known: 4
Favorite language: Python
Years of coding experience: 2
Are you a student? (yes/no): no

====================================
			PROFILE SUMMARY
====================================
Name: Priya Sharma
Age: 28
Birth Year: 1998
Email: priya.sharma@email.com
City: Bengaluru
Languages Known: 4
Favorite Language: Python
Experience: 2 years (Intermediate)
Avg Languages/Year: 2.0
Student: No

Message: Great progress! Keep building your skills.
====================================
```

---

## Bonus Challenges (Optional)

- Validate input (age > 0, email contains @)
- Save summary to a file
- Add colors or emojis
- Ask for more details (country, phone, etc.)

---

## Tips & Hints

- Use comments to explain your logic
- Test with different inputs and edge cases
- Use f-strings for formatting

Good luck building your User Profile Builder!
