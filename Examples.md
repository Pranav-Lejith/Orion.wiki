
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