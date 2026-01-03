# Day 9 — Mini Project

## Project Overview

Create a command-line API Explorer that fetches and displays data from a public API based on user input. This project helps you practice making HTTP requests, parsing JSON, and handling errors.

---

## Project Requirements

Your program should:

1. Welcome the user with an API explorer header
2. Ask the user for a query (e.g., city name)
3. Fetch data from a public API using requests
4. Parse and display relevant information
5. Handle errors and invalid input gracefully

---

## Step-by-Step Instructions

**Tips & Tricks:**
- Use `requests.get()` for API calls.
- Use `.json()` to parse responses.
- Handle errors with status code checks.
- Print results with clear labels.

1. Create a Python file (e.g., `api_explorer.py`) and add a header comment
2. Print an API explorer header with separators
3. Use `input()` to get the query
4. Make an HTTP request and parse the JSON response
5. Display relevant info and handle errors

---

## Example Interaction / Output

```
============================
 Welcome to API Explorer!
============================

Enter city name: London
Fetching weather data...
Temperature: 15°C
Condition: Partly cloudy

Enter city name: Atlantis
Fetching weather data...
Error: City not found.

Thank you for using API Explorer!
```

---

## Bonus Challenges (Optional)

- Support more APIs
- Save results to a file
- Add colors or emojis
- Validate input

---

## Tips & Hints

- Use comments to explain your logic
- Test with different queries and edge cases
- Use requests and error handling for robust code

Good luck building your API Explorer!
