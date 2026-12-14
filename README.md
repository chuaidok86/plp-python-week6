# Week 6 Assignment – Error Handling and Safe Functions

## Files

- **safe_tools.py** – Contains three safe functions (`safe_divide`, `safe_number`, and `get_field`) that use try/except to handle errors without crashing the program.
- **README.md** – Describes the Week 6 assignment and explains how error handling works.

## Why can't an if check catch "abc" on its own?

An if statement can check whether a condition is true or false, but it cannot automatically catch errors that happen when converting text into a number. For example, `int("abc")` raises a `ValueError`. Using `try/except` allows the program to catch this error and display "Not a number" instead of crashing.