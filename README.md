# Day-2-Python-If-Else-Conditions

This repository contains my Day 2 Python practice**, where I focused on understanding **conditional statements using `if`, `elif`, and `else`.

Conditional logic is a core concept in programming and is used to make decisions based on user input and conditions.

---

Topics Covered

* `if`, `elif`, `else` statements
* Comparison operators (`>=`, `<=`, `==`, `<`, `>`)
* Logical operators (`and`)
* User input handling
* Real-world condition-based examples

---

Practice Examples

1. Age Eligibility Check

Checks whether the user is eligible based on age.

```python
age = int(input("Enter your age"))

if age >= 18:
    print("your ready")
elif age < 0:
    print("born first")
else:
    print("your dumb")
```

---

2. GPA Check (Simple If-Else)

Basic condition to check performance.

```python
gpa = int(input("whats your gpa"))

if gpa > 80:
    print("cool")
else:
    print("u gotta study")
```

---

3. GPA Check Using elif

Demonstrates multiple conditions.

```python
gpa = int(input("whats your gpa"))

if gpa > 80:
    print("cool")
elif gpa > 0:
    print("meow")
else:
    print("u gotta study")
```

---

4. Pass or Fail System

Checks whether the student passed or failed.

```python
marks = int(input("Enter your marks"))

if marks >= 40:
    print("Pass")
else:
    print("Fail")
```

---

5. Temperature Condition

Classifies weather conditions.

```python
temperture = int(input("Enter the temperture"))

if temperture >= 30:
    print("HOT")
elif temperture <= 15:
    print("Cold")
else:
    print("Moderate")
```

---

6. Username Validation

Simple authentication logic.

```python
username = input("What's your username: ")

if username == "admin":
    print("Login successful")
else:
    print("Invalid credentials")
```

---

7. Password Validation

Checks password input.

```python
password = input("Enter your password: ")

if password == "1234":
    print("Login successful")
else:
    print("Invalid credentials")
```

---

8. Username & Password Authentication

Uses logical operators for validation.

```python
username = input("Enter username: ")
password = input("Enter password: ")

if username == "admin" and password == "1234":
    print("Login successful")
else:
    print("Invalid credentials")
```

---

Key Learnings

* Conditional statements control program flow
* `elif` helps handle multiple conditions
* Logical operators allow combining conditions
* User input must be validated carefully



Just tell me.
