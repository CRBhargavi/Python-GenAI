# Day 9 — APIs & Data Fetching

## Learning Objectives
- Make HTTP requests with Python
- Parse JSON responses
- Work with public APIs
- Handle API errors

---

## 1. Making HTTP Requests
```python
import requests
response = requests.get("https://api.github.com")
print(response.status_code)
```

---

## 2. Parsing JSON
```python
data = response.json()
print(data)
```

---

## 3. Handling Errors
```python
if response.status_code != 200:
    print("Error fetching data!")
```

---

## 4. Example API Workflow
```python
import requests
city = "London"
url = f"https://api.weatherapi.com/v1/current.json?key=YOUR_KEY&q={city}"
response = requests.get(url)
if response.ok:
    weather = response.json()
    print(weather["current"]["temp_c"])
else:
    print("API error!")
```
