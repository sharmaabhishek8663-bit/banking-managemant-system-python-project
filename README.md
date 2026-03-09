import os

file_name = "bank_data.txt"

# Create Account
def create_account():
    acc_no = input("Enter Account Number: ")
    name = input("Enter Customer Name: ")
    balance = input("Enter Initial Balance: ")

    with open(file_name, "a") as f:
        f.write(acc_no + "," + name + "," + balance + "\n")

    print("Account Created Successfully")

# Display Account
def display_account():
    acc_no = input("Enter Account Number: ")
    found = False

    with open(file_name, "r") as f:
        for line in f:
            data = line.strip().split(",")
            if data[0] == acc_no:
                print("Account Number:", data[0])
                print("Name:", data[1])
                print("Balance:", data[2])
                found = True

    if not found:
        print("Account Not Found")

# Deposit Money
def deposit():
    acc_no = input("Enter Account Number: ")
    amount = int(input("Enter Amount to Deposit: "))
    lines = []
    found = False

    with open(file_name, "r") as f:
        lines = f.readlines()

    with open(file_name, "w") as f:
        for line in lines:
            data = line.strip().split(",")
            if data[0] == acc_no:
                balance = int(data[2]) + amount
                f.write(data[0] + "," + data[1] + "," + str(balance) + "\n")
                found = True
            else:
                f.write(line)

    if found:
        print("Money Deposited Successfully")
    else:
        print("Account Not Found")

# Withdraw Money
def withdraw():
    acc_no = input("Enter Account Number: ")
    amount = int(input("Enter Amount to Withdraw: "))
    lines = []
    found = False

    with open(file_name, "r") as f:
        lines = f.readlines()

    with open(file_name, "w") as f:
        for line in lines:
            data = line.strip().split(",")
            if data[0] == acc_no:
                balance = int(data[2])
                if balance >= amount:
                    balance -= amount
                    print("Withdrawal Successful")
                else:
                    print("Insufficient Balance")
                f.write(data[0] + "," + data[1] + "," + str(balance) + "\n")
                found = True
            else:
                f.write(line)

    if not found:
        print("Account Not Found")

# Check Balance
def check_balance():
    acc_no = input("Enter Account Number: ")
    found = False

    with open(file_name, "r") as f:
        for line in f:
            data = line.strip().split(",")
            if data[0] == acc_no:
                print("Current Balance:", data[2])
                found = True

    if not found:
        print("Account Not Found")

# Main Menu
while True:
    print("\n--- Bank Management System ---")
    print("1. Create Account")
    print("2. Deposit Money")
    print("3. Withdraw Money")
    print("4. Check Balance")
    print("5. Display Account Details")
    print("6. Exit")

    choice = input("Enter Your Choice: ")

    if choice == "1":
        create_account()
    elif choice == "2":
        deposit()
    elif choice == "3":
        withdraw()
    elif choice == "4":
        check_balance()
    elif choice == "5":
        display_account()
    elif choice == "6":
        print("Thank You for Using the System")
        break
    else:
        print("Invalid Choice")
