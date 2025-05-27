# Welcome to the Orion Interpreter Wiki

![Orion Banner](https://img.shields.io/badge/ORION-Interpreter-cyan?style=for-the-badge&logo=star&logoColor=white)

**Orion Interpreter v7.1.9** - *The Celestial Hunter of Programming Languages*

Created by **Pranav Lejith (Amphibiar)**

## What is Orion?

Orion is a powerful, feature-rich custom programming language interpreter built in Python. It combines Python-like syntax with extensive built-in functionality, perfect for both beginners and advanced users.

## Quick Start

```bash
# Clone and install
git clone https://github.com/Pranav-Lejith/Orion.git
cd Orion
install.bat

# Run interactive shell
orion shell

# Run a program
orion run program.or
```

## Example Program

```orion
display "Welcome to Orion Calculator"
get op "Enter operation (+, -, *, /): "
get a "Enter first number: "
get b "Enter second number: "
a = int(a)
b = int(b)

if op == "+":
    display a + b
elif op == "-":
    display a - b
elif op == "*":
    display a * b
elif op == "/":
    if b != 0:
        display a / b
    else:
        display "Cannot divide by zero"
else:
    display "Unknown operation"

display "Thank you!"
displayColoredText("CODE EXECUTED SUCCESSFULLY", "green")
```

## Key Features

- ✅ **Python-like Syntax** - Familiar and intuitive
- ✅ **Interactive Shell** - REPL environment
- ✅ **100+ Built-in Functions** - Math, strings, lists, and more
- ✅ **Object-Oriented Programming** - Classes and inheritance
- ✅ **Colored Output** - Beautiful terminal display
- ✅ **Cross-Platform** - Windows, Linux, macOS

## Wiki Pages

- [Installation Guide](Installation-Guide) - Setup instructions
- [Language Reference](Language-Reference) - Syntax and features
- [Built-in Functions](Built-in-Functions) - Complete function list
- [Examples](Examples) - Sample programs
- [Troubleshooting](Troubleshooting) - Common issues

## Community

- 🐛 [Report Issues](https://github.com/Pranav-Lejith/Orion/issues)
- 💡 [Discussions](https://github.com/Pranav-Lejith/Orion/discussions)
- 🌟 [Star the Project](https://github.com/Pranav-Lejith/Orion)

---

*"The celestial hunter of the night sky"* - A programming language that guides you through the vast universe of code.
```

## Installation Guide

```md project="Orion Wiki" file="Installation-Guide.md" type="markdown"
# Installation Guide

## System Requirements

- **Python**: 3.8 or higher
- **OS**: Windows, Linux, macOS
- **RAM**: 512MB minimum
- **Storage**: 50MB free space

## Quick Installation

### Windows
```cmd
git clone https://github.com/Pranav-Lejith/Orion.git
cd Orion
install.bat
orion shell
```

### Linux/macOS
```bash
git clone https://github.com/Pranav-Lejith/Orion.git
cd Orion
chmod +x install.sh
./install.sh
orion shell
```

## Manual Installation

1. **Install Dependencies**
   ```bash
   pip install termcolor
   pip install tensorflow  # Optional
   pip install numpy       # Optional
   ```

2. **Add to PATH**
   
   **Windows:** Add Orion directory to PATH environment variable
   
   **Linux/macOS:**
   ```bash
   echo 'alias orion="python /path/to/orion/interpreter.py"' >> ~/.bashrc
   source ~/.bashrc
   ```

## Verification

```bash
orion shell
```

You should see the Orion welcome screen with ASCII art.

## Troubleshooting

**"orion command not found"**
- Ensure Orion is in your PATH
- Use full path: `python interpreter.py shell`

**"Python not found"**
- Install Python from python.org
- Use `python3` instead of `python`

**Permission denied**
- Run as administrator (Windows)
- Use `chmod +x` (Linux/macOS)
```

## Language Reference

```md project="Orion Wiki" file="Language-Reference.md" type="markdown"
# Orion Language Reference

## Basic Syntax

### Variables
```orion
# Numbers
age = 25
pi = 3.14159

# Strings
name = "Orion"
message = 'Hello World'

# Booleans
is_active = True
is_complete = False

# Lists
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", True]

# Dictionaries
person = {"name": "John", "age": 30}
```

### Input/Output
```orion
# Display output
display "Hello, World!"
display variable_name
display 5 + 3

# Colored output
displayColoredText("Success!", "green")
displayColoredText("Error!", "red")

# Get user input
get name "What's your name? "
get age_str "Enter age: "
age = int(age_str)
```

### Control Structures
```orion
# If statements
if age >= 18:
    display "Adult"
elif age >= 13:
    display "Teenager"
else:
    display "Child"

# For loops
for i in range(5):
    display i

for item in my_list:
    display item

# While loops
count = 0
while count < 5:
    display count
    count = count + 1
```

### Functions
```orion
# Simple function
def greet():
    display "Hello!"

# Function with parameters
def greet_person(name):
    display "Hello, " + name + "!"

# Function with return value
def add(a, b):
    return a + b

# Call functions
greet()
greet_person("Alice")
result = add(5, 3)
```

### Classes
```orion
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def greet(self):
        display "Hi, I'm " + self.name

# Create and use objects
person = Person("Alice", 25)
person.greet()
display person.name
```

## Operators

### Arithmetic
```orion
a + b    # Addition
a - b    # Subtraction
a * b    # Multiplication
a / b    # Division
a % b    # Modulo
a ** b   # Exponentiation
```

### Comparison
```orion
a == b   # Equal
a != b   # Not equal
a < b    # Less than
a > b    # Greater than
a <= b   # Less than or equal
a >= b   # Greater than or equal
```

### Logical
```orion
a and b  # Logical AND
a or b   # Logical OR
not a    # Logical NOT
```

## Comments
```orion
# Single line comment

"""
Multi-line comment
Can span multiple lines
"""
```
```

## Built-in Functions

```md project="Orion Wiki" file="Built-in-Functions.md" type="markdown"
# Built-in Functions Reference

## Math Functions
```orion
abs(-5)          # Absolute value → 5
round(3.7)       # Round → 4
sqrt(16)         # Square root → 4.0
sin(1.57)        # Sine → ~1.0
cos(0)           # Cosine → 1.0
tan(0.785)       # Tangent → ~1.0
log(10)          # Natural logarithm
exp(1)           # e^x → ~2.718
floor(3.7)       # Round down → 3
ceil(3.2)        # Round up → 4
min([1,2,3])     # Minimum → 1
max([1,2,3])     # Maximum → 3
sum([1,2,3])     # Sum → 6
```

## Type Conversion
```orion
int("42")        # Convert to integer → 42
float("3.14")    # Convert to float → 3.14
str(42)          # Convert to string → "42"
bool(1)          # Convert to boolean → True
type(42)         # Get type → "int"
```

## String Functions
```orion
upper("hello")           # Uppercase → "HELLO"
lower("HELLO")           # Lowercase → "hello"
capitalize("hello")      # Capitalize → "Hello"
strip("  hello  ")       # Remove whitespace → "hello"
split("a,b,c", ",")      # Split string → ["a", "b", "c"]
join(",", ["a","b"])     # Join strings → "a,b"
replace("hello", "l", "x") # Replace → "hexxo"
find("hello", "ll")      # Find substring → 2
len("hello")             # Length → 5
```

## List Functions
```orion
len([1,2,3])             # Length → 3
append(my_list, item)    # Add item to end
extend(list1, list2)     # Add all items from list2
insert(my_list, 0, item) # Insert at position
remove(my_list, item)    # Remove first occurrence
pop(my_list)             # Remove and return last item
clear(my_list)           # Remove all items
index(my_list, item)     # Find index of item
reverse(my_list)         # Reverse in place
sorted(my_list)          # Return sorted copy
```

## Dictionary Functions
```orion
keys(my_dict)            # Get all keys
values(my_dict)          # Get all values
items(my_dict)           # Get key-value pairs
get(my_dict, "key")      # Get value safely
update(dict1, dict2)     # Merge dictionaries
```

## Random Functions
```orion
randint(1, 10)           # Random integer 1-10
choice(["a","b","c"])    # Random choice from list
shuffle(my_list)         # Shuffle list in place
```

## Utility Functions
```orion
range(5)                 # Generate numbers 0-4
range(1, 6)              # Generate numbers 1-5
enumerate(my_list)       # Add indices to list
zip(list1, list2)        # Combine lists
```

## Custom Orion Functions
```orion
add(5, 3)                # Simple addition → 8
calculator(10, 5, "add") # Calculator function → 15
hypotenuse(3, 4)         # Pythagorean theorem → 5.0
pickRandom(my_list)      # Pick random item
coloredText("Hi", "red") # Create colored text
```

## Date/Time Functions
```orion
now()                    # Current date/time
date(2023, 12, 25)       # Create date
time(14, 30, 0)          # Create time
```

## JSON Functions
```orion
json_dumps(data)         # Convert to JSON string
json_loads(json_string)  # Parse JSON string
```
```

## Examples

```md project="Orion Wiki" file="Examples.md" type="markdown"
# Orion Examples

## Basic Calculator
```orion
display "Welcome to Orion Calculator"
get op "Enter operation (+, -, *, /): "
get a "Enter first number: "
get b "Enter second number: "
a = int(a)
b = int(b)

if op == "+":
    display a + b
elif op == "-":
    display a - b
elif op == "*":
    display a * b
elif op == "/":
    if b != 0:
        display a / b
    else:
        display "Cannot divide by zero"
else:
    display "Unknown operation"

display "Thank you!"
displayColoredText("CODE EXECUTED SUCCESSFULLY", "green")
```

## Number Guessing Game
```orion
secret = randint(1, 100)
attempts = 0
max_attempts = 7

displayColoredText("=== Number Guessing Game ===", "cyan")
display "I'm thinking of a number between 1 and 100"
display "You have " + str(max_attempts) + " attempts"

while attempts < max_attempts:
    get guess_str "Enter your guess: "
    guess = int(guess_str)
    attempts = attempts + 1
    
    if guess == secret:
        displayColoredText("Congratulations! You won!", "green")
        display "You guessed it in " + str(attempts) + " attempts"
        break
    elif guess < secret:
        displayColoredText("Too low! Try higher", "yellow")
    else:
        displayColoredText("Too high! Try lower", "yellow")
    
    remaining = max_attempts - attempts
    if remaining > 0:
        display "Attempts remaining: " + str(remaining)

if attempts >= max_attempts and guess != secret:
    displayColoredText("Game Over! The number was " + str(secret), "red")
```

## Simple To-Do List
```orion
todo_list = []

def show_menu():
    display "\n=== To-Do List ==="
    display "1. Add task"
    display "2. View tasks"
    display "3. Remove task"
    display "4. Exit"

def add_task():
    get task "Enter new task: "
    append(todo_list, task)
    displayColoredText("Task added!", "green")

def view_tasks():
    if len(todo_list) == 0:
        displayColoredText("No tasks found!", "yellow")
    else:
        display "\nYour tasks:"
        for i in range(len(todo_list)):
            task = todo_list[i]
            display str(i + 1) + ". " + task

def remove_task():
    if len(todo_list) == 0:
        displayColoredText("No tasks to remove!", "yellow")
        return
    
    view_tasks()
    get index_str "Enter task number to remove: "
    index = int(index_str) - 1
    
    if index >= 0 and index < len(todo_list):
        removed = pop(todo_list, index)
        displayColoredText("Removed: " + removed, "green")
    else:
        displayColoredText("Invalid task number!", "red")

# Main program
while True:
    show_menu()
    get choice "Choose option: "
    
    if choice == "1":
        add_task()
    elif choice == "2":
        view_tasks()
    elif choice == "3":
        remove_task()
    elif choice == "4":
        displayColoredText("Goodbye!", "green")
        break
    else:
        displayColoredText("Invalid choice!", "red")
```

## Grade Calculator
```orion
def calculate_grade(scores):
    if len(scores) == 0:
        return 0
    
    total = sum(scores)
    average = total / len(scores)
    return average

def get_letter_grade(average):
    if average >= 90:
        return "A"
    elif average >= 80:
        return "B"
    elif average >= 70:
        return "C"
    elif average >= 60:
        return "D"
    else:
        return "F"

# Main program
displayColoredText("=== Grade Calculator ===", "cyan")
scores = []

while True:
    get score_str "Enter a score (or 'done' to finish): "
    
    if lower(score_str) == "done":
        break
    
    score = float(score_str)
    if score >= 0 and score <= 100:
        append(scores, score)
        displayColoredText("Score added: " + str(score), "green")
    else:
        displayColoredText("Invalid score! Enter 0-100", "red")

if len(scores) > 0:
    average = calculate_grade(scores)
    letter = get_letter_grade(average)
    
    display "\n=== Results ==="
    display "Scores: " + str(scores)
    display "Average: " + str(round(average, 2))
    
    if letter == "A":
        displayColoredText("Grade: " + letter + " (Excellent!)", "green")
    elif letter == "B":
        displayColoredText("Grade: " + letter + " (Good!)", "blue")
    elif letter == "C":
        displayColoredText("Grade: " + letter + " (Average)", "yellow")
    else:
        displayColoredText("Grade: " + letter + " (Needs Improvement)", "red")
else:
    displayColoredText("No scores entered!", "yellow")
```

## Simple Class Example
```orion
class BankAccount:
    def __init__(self, owner, initial_balance):
        self.owner = owner
        self.balance = initial_balance
    
    def deposit(self, amount):
        if amount > 0:
            self.balance = self.balance + amount
            displayColoredText("Deposited $" + str(amount), "green")
        else:
            displayColoredText("Invalid deposit amount!", "red")
    
    def withdraw(self, amount):
        if amount > 0 and amount <= self.balance:
            self.balance = self.balance - amount
            displayColoredText("Withdrew $" + str(amount), "yellow")
        else:
            displayColoredText("Invalid withdrawal!", "red")
    
    def show_balance(self):
        display "Account Owner: " + self.owner
        display "Current Balance: $" + str(self.balance)

# Create account
account = BankAccount("Alice", 1000)

# Use account
account.show_balance()
account.deposit(250)
account.withdraw(100)
account.show_balance()
```
```

## Troubleshooting

```md project="Orion Wiki" file="Troubleshooting.md" type="markdown"
# Troubleshooting Guide

## Common Installation Issues

### "orion command not found"
**Solution:**
```bash
# Check if Orion is in PATH
echo $PATH

# Use full path instead
python /path/to/orion/interpreter.py shell

# Or add to PATH manually
export PATH=$PATH:/path/to/orion
```

### "Python not found"
**Solution:**
- Install Python 3.8+ from [python.org](https://python.org)
- Use `python3` instead of `python`
- Ensure Python is added to PATH

### Permission denied
**Solution:**
```bash
# Linux/macOS
chmod +x interpreter.py
chmod +x install.sh

# Windows: Run as Administrator
```

## Runtime Errors

### "Invalid expression"
**Common causes:**
- Missing quotes: `message = Hello` → `message = "Hello"`
- Wrong operators: `result = 5 3` → `result = 5 + 3`
- Unmatched parentheses: `result = (5 + 3` → `result = (5 + 3)`

### "Function not found"
**Solutions:**
- Check spelling: `lenght()` → `len()`
- Define functions before using them
- Verify function is available in current scope

### Type conversion errors
**Solution:**
```orion
# Validate input before converting
get age_str "Enter age: "
if isdigit(age_str):
    age = int(age_str)
else:
    display "Please enter a valid number"
```

## Performance Issues

### Slow execution
**Solutions:**
- Avoid nested loops when possible
- Use built-in functions: `sum(numbers)` instead of manual loops
- Clear large variables when done: `clear(large_list)`

### Memory usage
**Solutions:**
- Avoid infinite loops
- Clear unused variables
- Use smaller data structures when possible

## Platform-Specific Issues

### Windows
- Add Orion to antivirus exclusions
- Use Command Prompt or PowerShell
- Avoid spaces in installation path

### Linux/macOS
- Use `python3` instead of `python`
- Install pip: `sudo apt install python3-pip`
- Check file permissions: `ls -la interpreter.py`

## Getting Help

### Built-in Commands
```orion
help     # Show help in interactive shell
about    # Display version information
```

### Community Support
- [GitHub Issues](https://github.com/Pranav-Lejith/Orion/issues) - Report bugs
- [Discussions](https://github.com/Pranav-Lejith/Orion/discussions) - Ask questions
- [Wiki](https://github.com/Pranav-Lejith/Orion/wiki) - Documentation

### Error Reference
| Error | Meaning | Solution |
|-------|---------|----------|
| "Invalid expression" | Syntax error | Check operators and quotes |
| "Unknown function" | Function not found | Check spelling and definition |
| "Cannot divide by zero" | Division by zero | Check denominator |
| "Index out of range" | List index too large | Check list length |

When reporting bugs, include:
- Orion version (`about` command)
- Operating system
- Complete error message
- Code that reproduces the issue
```

