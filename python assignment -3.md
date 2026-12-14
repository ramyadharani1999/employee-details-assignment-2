# Python Fundamentals - Assignment 3

This repository contains solutions for **Python Assignment 3**, covering `while` loops with control statements (`break`, `continue`, `else`), `for` loops, and functions.

---

## 📋 Code Review & Verification

### 1. Number Guessing Game (`while` loop)
* **Status:** ⚠️ **Needs Cleanup (Contains Duplicate Drafts)**
* **Findings:** 
  * You currently have **three** versions of the Number Guessing Game pasted together in your script. 
  * The **first block** is an incomplete rough draft with typos (`"you guessed correctiy"`, `"worng guess"`) and hardcoded values (`select_number = 8`) that should be removed.
  * The **second block** increments `attempts += 1` *before* checking if the guess is out of range, meaning an invalid guess (like `15`) unfairly wastes one of the user's 3 attempts.
  * The **third block** is **100% correct**! It properly uses `continue` before incrementing `attempts`, checks high/low conditions, uses `break` upon a correct guess, and uses a `while-else` block for the `"Better luck next time!"` message.

### 2. Multiplication Table Generator (`for` loop)
* **Status:** ✅ **Correct**
* **Findings:** Accurately prompts for a number, uses `range(1, 11)` to iterate from 1 to 10, and formats the output cleanly (`number x i = result`).

### 3. BMI Calculator (Functions)
* **Status:** ✅ **Correct**
* **Findings:** Properly defines `calculate_bmi(weight, height)`, takes `float` inputs for weight and height, calculates $BMI = \frac{\text{weight}}{\text{height}^2}$, and prints the result rounded to 2 decimal places (`:.2f`).

---

## 🚀 Project Overview

### Task 1: Number Guessing Game
A CLI game where the computer picks a random integer between `1` and `10`, and the player has `3` valid attempts to guess it.
* **Concepts Used:** `random.randint()`, `while` loop, `if-elif-else`, `continue`, `break`, `while-else`.

### Task 2: Multiplication Table Generator
Takes an integer input from the user and prints its multiplication table from `1` to `10`.
* **Concepts Used:** `for` loop, `range()`, f-strings.

### Task 3: BMI Calculator
Calculates Body Mass Index based on user-provided weight (kg) and height (m).
* **Concepts Used:** User-defined functions (`def`), `return` statement, floating-point arithmetic, string formatting.

---
link:https://colab.research.google.com/drive/1ysTvHfnPOaqQCXfH35_PzHoIjXNQCSAC
