def addition(a, b):
    return a + b


def subtraction(a, b):
    return a - b


def multiplication(a, b):
    return a * b

def division(a, b):
    if b == 0:
        return "Cannot divide by zero!"
    return a / b


def km_to_miles(km):
    return km * 0.621371

def celsius_to_fahrenheit(c):
    return (c * 9/5) + 32


def currency_converter(amount, choice):
    rate = 85 

    if choice == "7":
        return amount * rate
    else:
        return amount / rate


def get_number(message):
    while True:
        try:
            return float(input(message))
        except ValueError:
            print("Invalid input! Enter numbers only.")


while True:
    print("\n===== INTERACTIVE CALCULATOR =====")
    print("1. Addition")
    print("2. Subtraction")
    print("3. Multiplication")
    print("4. Division")
    print("5. KM to Miles")
    print("6. Celsius to Fahrenheit")
    print("7. USD to INR")
    print("8. INR to USD")
    print("9. Exit")

    choice = input("Enter your choice (1-9): ")

    if choice == "9":
        print("Thank you for using Calculator!")
        break

    elif choice in ["1", "2", "3", "4"]:
        a = get_number("Enter first number: ")
        b = get_number("Enter second number: ")

        if choice == "1":
            print("Result:", addition(a, b))
        elif choice == "2":
            print("Result:", subtraction(a, b))
        elif choice == "3":
            print("Result:", multiplication(a, b))
        elif choice == "4":
            print("Result:", division(a, b))

    elif choice == "5":
        km = get_number("Enter distance in KM: ")
        print("Miles:", km_to_miles(km))

    elif choice == "6":
        c = get_number("Enter temperature in Celsius: ")
        print("Fahrenheit:", celsius_to_fahrenheit(c))

    elif choice in ["7", "8"]:
        amount = get_number("Enter amount: ")
        print("Converted amount:", currency_converter(amount, choice))

    else:
        print("Invalid choice! Please select 1-9.")




Output

PS C:\Users\dhank\OneDrive\Desktop\internship_project.py> python -u "c:\Users\dhank\OneDrive\Desktop\internship_project.py\Calculator.py"

===== INTERACTIVE CALCULATOR =====
1. Addition
2. Subtraction
3. Multiplication
4. Division
5. KM to Miles
6. Celsius to Fahrenheit
7. USD to INR
8. INR to USD
9. Exit
Enter your choice (1-9): 1
Enter first number: 10
Enter second number: 20
Result: 30.0

===== INTERACTIVE CALCULATOR =====
1. Addition
2. Subtraction
3. Multiplication
4. Division
5. KM to Miles
6. Celsius to Fahrenheit
7. USD to INR
8. INR to USD
9. Exit
Enter your choice (1-9): 2 
Enter first number: 10-5
Invalid input! Enter numbers only.
Enter first number: 10
Enter second number: 5
Result: 5.0

===== INTERACTIVE CALCULATOR =====
1. Addition
2. Subtraction
3. Multiplication
4. Division
5. KM to Miles
6. Celsius to Fahrenheit
7. USD to INR
8. INR to USD
9. Exit
Enter your choice (1-9): 3
Enter first number: 20
Enter second number: 5
Result: 100.0

===== INTERACTIVE CALCULATOR =====
1. Addition
2. Subtraction
3. Multiplication
4. Division
5. KM to Miles
6. Celsius to Fahrenheit
7. USD to INR
8. INR to USD
9. Exit
Enter your choice (1-9): 4
Enter first number: 20
Enter second number: 4
Result: 5.0

===== INTERACTIVE CALCULATOR =====
1. Addition
2. Subtraction
3. Multiplication
4. Division
5. KM to Miles
6. Celsius to Fahrenheit
7. USD to INR
8. INR to USD
9. Exit
Enter your choice (1-9): 5
Enter distance in KM: 10
Miles: 6.21371

===== INTERACTIVE CALCULATOR =====
1. Addition
2. Subtraction
3. Multiplication
4. Division
5. KM to Miles
6. Celsius to Fahrenheit
7. USD to INR
8. INR to USD
9. Exit
Enter your choice (1-9): 6
Enter temperature in Celsius: 10 
Fahrenheit: 50.0

===== INTERACTIVE CALCULATOR =====
1. Addition
2. Subtraction
3. Multiplication
4. Division
5. KM to Miles
6. Celsius to Fahrenheit
7. USD to INR
8. INR to USD
9. Exit
Enter your choice (1-9): 7
Enter amount: 850
Converted amount: 72250.0

===== INTERACTIVE CALCULATOR =====
1. Addition
2. Subtraction
3. Multiplication
4. Division
5. KM to Miles
6. Celsius to Fahrenheit
7. USD to INR
8. INR to USD
9. Exit
Enter your choice (1-9): 8
Enter amount: 850
Converted amount: 10.0

===== INTERACTIVE CALCULATOR =====
1. Addition
2. Subtraction
3. Multiplication
4. Division
5. KM to Miles
6. Celsius to Fahrenheit
7. USD to INR
8. INR to USD
9. Exit
Enter your choice (1-9): 9
Thank you for using Calculator!
PS C:\Users\dhank\OneDrive\Desktop\internship_project.py> python -u "c:\Users\dhank\OneDrive\Desktop\internship_project.py\Calculator.py"