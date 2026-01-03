
# Day 5 — Mini Project

## Project Overview

Create a command-line Number Guessing Game that uses loops, user input, and random numbers. This project helps you practice loop control, conditionals, and interactive feedback.

---

## Project Requirements

Your program should:

1. Welcome the user with a game header
2. Randomly select a number within a range (e.g., 1–100)
3. Let the user guess the number, giving hints (higher/lower)
4. Track the number of attempts
5. Allow the user to play again if they wish

---

## Step-by-Step Instructions

**Tips & Tricks:**
- Use `random.randint()` for number selection.
- Use a loop for repeated guessing.
- Track attempts with a counter.
- Print hints (higher/lower) for user feedback.

1. Create a Python file (e.g., `number_guessing_game.py`) and add a header comment
2. Print a game header with separators
3. Use a loop to allow repeated guessing
4. Use `input()` to get guesses and give feedback
5. Track attempts and display them at the end
6. Ask if the user wants to play again

---

## Example Interaction / Output

```
============================
 Welcome to Number Guessing Game!
============================

I'm thinking of a number between 1 and 100.
Take a guess: 50
Too low!
Take a guess: 75
Too high!
Take a guess: 62
Correct! You guessed it in 3 attempts.

Do you want to play again? (yes/no): no
Thanks for playing!
```

---

## Bonus Challenges (Optional)

- Validate input (must be a number in range)
- Save best scores to a file
- Add colors or emojis
- Allow user to set the range

---

## Tips & Hints

- Use comments to explain your logic
- Test with different ranges and edge cases
- Use loops and conditionals for game flow

Good luck building your Number Guessing Game!
