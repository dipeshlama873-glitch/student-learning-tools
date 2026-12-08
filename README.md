# student-learning-tools
<img width="866" height="2268" alt="image" src="https://github.com/user-attachments/assets/d39b3e6a-4ce5-4e6e-be5f-a662bf361256" />
python calculator.py
python quiz.py
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        return "Cannot divide by zero"
    return a / b

print("Student Calculator")

a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

print("1. Add")
print("2. Subtract")
print("3. Multiply")
print("4. Divide")

choice = input("Choose operation: ")

if choice == "1":
    print(add(a, b))
elif choice == "2":
    print(subtract(a, b))
elif choice == "3":
    print(multiply(a, b))
elif choice == "4":
    print(divide(a, b))
else:
    print("Invalid choice")
    questions = {
    "What does CPU stand for?": "central processing unit",
    "What language is this program written in?": "python",
    "What keyword defines a function in Python?": "def"
}

score = 0

for question, answer in questions.items():
    user_answer = input(question + " ").lower()

    if user_answer == answer:
        print("Correct!")
        score += 1
    else:
        print("Wrong!")

print(f"Final Score: {score}/{len(questions)}")
