Python
import random

print("🎯 Welcome to the Guess the Number Game!")
print("I'm thinking of a number between 1 and 100.")

number = random.randint(1, 100)
attempts = 0

while True:
    guess = input("Enter your guess (or type 'quit' to exit): ")

    if guess.lower() == "quit":
        print("Game over! The number was:", number)
        break

    if not guess.isdigit():
        print("Please enter a valid number.")
        continue

    guess = int(guess)
    attempts += 1

    if guess < number:
        print("Too low 📉")
    elif guess > number:
        print("Too high 📈")
    else:
        print(f"🎉 Correct! You guessed it in {attempts} attempts.")
        break
