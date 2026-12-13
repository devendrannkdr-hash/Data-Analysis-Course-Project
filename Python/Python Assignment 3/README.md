# Python Assignment 3 – While Loop, For Loop and Functions

## 📌 Overview

This assignment covers three fundamental Python programming concepts: `while` loops, `for` loops, and functions. It demonstrates how to repeat actions, control loop execution, generate multiplication tables, and organise reusable calculations using functions.

The programs are designed for beginners and can be executed in Google Colab or any Python 3 environment.

**Google folder link : [Google Colab](https://drive.google.com/drive/folders/1hXvTGaHSJNsdjnM7IPuOXWwy337J5Oaq?usp=sharing)**

## 🎯 Objectives

- Understand and implement a `while` loop.
- Use loop control statements such as `break` and `continue`.
- Understand the `else` clause with a `while` loop.
- Generate sequences using the `range()` function.
- Use a `for` loop to perform repeated calculations.
- Define and call a Python function.
- Pass arguments to a function and return a calculated value.
- Accept and process user input.

## 🛠️ Technologies Used

- Python 3
- Google Colab
- Python built-in modules and functions

## 📚 Programs Covered

### 1. Number Guessing Game – While Loop

**Problem statement:** Create a simple number guessing game. The program generates a random integer between 1 and 10, and the user gets a maximum of three valid attempts to guess it.

**Concepts used:**

- `random` module and `randint()`
- `while` loop
- `if`, `elif`, and `else`
- `continue` to skip an invalid guess without consuming an attempt
- `break` to stop the loop when the guess is correct
- `while-else` to display a message when all attempts are used without success

**Example code:**

```python
import random

secret_number = random.randint(1, 10)
attempts = 3

print("Welcome to the Number Guessing Game!")
print("I'm thinking of a number between 1 and 10.")
print("You have", attempts, "attempts.")

while attempts > 0:
    guess = int(input("Guess the number (between 1 and 10): "))

    if guess < 1 or guess > 10:
        print("Your guess is out of range. Please guess a number between 1 and 10.")
        continue

    attempts -= 1

    if guess == secret_number:
        print("Congratulations! You guessed the correct number.")
        break
    elif guess > secret_number:
        print("Too high. Try again.")
    else:
        print("Too low. Try again.")
else:
    print("Better luck next time!")
    print("The correct number was:", secret_number)
```

**Example output – Correct guess:**

```text
Welcome to the Number Guessing Game!
I'm thinking of a number between 1 and 10.
You have 3 attempts.
Guess the number (between 1 and 10): 3
Congratulations! You guessed the correct number.
```

**Example output – Attempts exhausted:**

```text
Too high. Try again.
Too low. Try again.
Too high. Try again.
Better luck next time!
The correct number was: 6
```

*Note: The random number and sample guesses are illustrative; actual results vary each time the program runs. Invalid guesses outside 1–10 do not consume an attempt.*

### 2. Multiplication Table Generator – For Loop

**Problem statement:** Ask the user to enter a number and generate its multiplication table from 1 to 10 using a `for` loop and the `range()` function.

**Concepts used:**

- `input()` to accept a number from the user
- `int()` to convert the input into an integer
- `for` loop for repetition
- `range(1, 11)` to generate values from 1 through 10
- Multiplication and formatted output

**Example code:**

```python
number = int(input("Enter the number for which you want the multiplication table: "))

for i in range(1, 11):
    result = number * i
    print(number, "x", i, "=", result)
```

**Example output:**

```text
Enter the number for which you want the multiplication table: 5
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

### 3. BMI Calculator – Function

**Problem statement:** Create a function named `calculate_bmi(weight, height)` that calculates Body Mass Index (BMI) and returns the result.

**Formula:**

```text
BMI = weight (kg) / height (m)²
```

**Concepts used:**

- `def` to define a function
- Function parameters: `weight` and `height`
- `float()` to accept decimal input
- `return` to send the calculated BMI back
- Function call to calculate the result
- `round()` to display the BMI to two decimal places

**Example code:**

```python
def calculate_bmi(weight, height):
    bmi = weight / (height ** 2)
    return bmi

weight = float(input("Enter your weight in kg: "))
height = float(input("Enter your height in meters: "))

result = calculate_bmi(weight, height)

print("Your BMI is:", round(result, 2))
```

**Example output:**

```text
Enter your weight in kg: 58
Enter your height in meters: 1.62
Your BMI is: 22.10
```

*Note: Enter height in meters. To convert centimeters to meters, divide the height in centimeters by 100 (for example, 162 cm = 1.62 m).*

## ▶️ How to Run

### Using Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Create a new notebook.
3. Add a separate code cell for each program.
4. Copy the required Python code into its corresponding cell.
5. Run each cell using the Run (▶) button.
6. Enter the requested input when prompted.
7. Try different inputs to understand how each program behaves.

### Using a Local Python Environment

1. Install Python 3.
2. Open the code in an editor such as VS Code or IDLE.
3. Run the Python file.
4. Enter the requested values in the terminal.

## 🧠 Key Concepts Learned

- Random number generation using `random.randint()`
- `while` loops and loop conditions
- `for` loops and `range()`
- `if`, `elif`, and `else` conditional statements
- `break` and `continue`
- `while-else`
- User input using `input()`
- Type conversion using `int()` and `float()`
- Function definition, parameters, function calls, and return values
- Arithmetic operations and rounding results

## 🎓 Learning Outcomes

By completing this assignment, learners gain practical experience with Python loops, loop control statements, and functions. The exercises demonstrate how to repeat instructions, make decisions based on user input, and organise calculations into reusable functions.
