# naina.python-practice
import random

print("Welcome to the Number Guessing Game!")
print("I am thinking of a number between 1 and 100.")

secret_number = random.randint(1, 100)
attempts = 0

while True:
    try:
        # User se input lene ke liye
        guess = int(input("Enter your guess: "))
    except ValueError:
        print("Please enter a valid NUMBER!")
        continue
        
    attempts += 1
    
    if guess < secret_number:
        print("Too low! Think of a larger number.")
    elif guess > secret_number:
        print("Too high! Think of a smaller number.")
    else:
        print("Correct answer!")
        print(f"You guessed it in {attempts} attempts.")
        break
