# Day 9 — Practice Exercises

## How to Use These Exercises

Work through each exercise in a separate Python file. Read the instructions, follow the hints, and use comments to explain your logic. Experiment and tweak your code for deeper understanding.


### Exercise 1 — API Status Checker
### Extension — API Authentication
**Goal:** Access protected APIs.
1. Use an API key or token in your request headers.

---
### Extension — Pagination
**Goal:** Handle paginated API responses.
1. Fetch multiple pages of data from an API and combine results.

---
### Extension — Error Retries
**Goal:** Make your API calls robust.
1. Retry failed requests with a loop and delay.
**Tips & Tricks:**
- Use `import requests` for HTTP requests.
- Print the status code to check success.
- Try with different API URLs.

**Goal:** Practice making HTTP requests.
1. Make a GET request to a public API and print the status code.
2. Try with different APIs.

---

### Exercise 2 — JSON Data Printer

**Tips & Tricks:**
- Use `.json()` to parse API responses.
- Print specific fields for clarity.
- Try with different APIs.

**Goal:** Practice parsing JSON responses.
1. Fetch and print JSON data from an API.
2. Print specific fields from the response.

---

### Exercise 3 — Error Handler

**Tips & Tricks:**
- Check `response.status_code` for errors.
- Print user-friendly error messages.
- Test with valid and invalid requests.

**Goal:** Practice handling API errors.
1. Handle non-200 responses gracefully and print error messages.

---

### Exercise 4 — API Data Extractor

**Tips & Tricks:**
- Use dictionary access to get fields from JSON.
- Print extracted data with labels.
- Try extracting multiple fields.

**Goal:** Practice extracting data from API responses.
1. Extract and print specific fields (e.g., temperature, city name) from the API response.

---

### Exercise 5 — User Input API Request

**Tips & Tricks:**
- Use `input()` for user queries.
- Use the query in your API request.
- Print the result clearly.

**Goal:** Practice using user input in API requests.
1. Ask the user for input (e.g., city name) and use it in an API request.
2. Print the result.

---

**Extra Challenge:**
For each exercise, add your own twist—change API endpoints, add more fields, or try new error handling. The more you experiment, the better you’ll understand Python APIs!
