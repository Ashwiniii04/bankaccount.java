# Bank Account Application

A simple command-line banking system written in Java that allows users to manage a bank account with basic operations like deposits, withdrawals, and balance checking.

## Features

- Create a bank account with account holder name and initial balance
- Deposit money into the account
- Withdraw money from the account (with insufficient balance validation)
- Check current account balance
- User-friendly menu-driven interface

## Prerequisites

- Java Development Kit (JDK) 8 or higher
- A text editor or IDE (optional)

## How to Compile

Open a terminal/command prompt in the directory containing the source file and run:

```bash
javac BankAccountApp.java
```

## How to Run

After successful compilation, execute the program with:

```bash
java BankAccountApp
```

## Usage

1. When the program starts, enter the account holder's name
2. Enter the initial balance amount
3. Choose from the following menu options:
   - **1. Deposit** - Add money to the account
   - **2. Withdraw** - Remove money from the account
   - **3. Check Balance** - View current account details
   - **4. Exit** - Close the application

### Example Session

```
Enter Account Holder Name: John Doe
Enter Initial Balance: 1000

--- Bank Menu ---
1. Deposit
2. Withdraw
3. Check Balance
4. Exit
Enter choice: 1
Enter amount to deposit: 500
Deposit successful!

--- Bank Menu ---
1. Deposit
2. Withdraw
3. Check Balance
4. Exit
Enter choice: 3
Account Holder: John Doe
Current Balance: 1500.0
```

## Class Structure

### BankAccount Class
- **Fields:**
  - `accountHolder` (String) - Name of the account holder
  - `balance` (double) - Current account balance

- **Methods:**
  - `deposit(double amount)` - Adds the specified amount to the balance
  - `withdraw(double amount)` - Deducts the amount if sufficient balance exists
  - `displayBalance()` - Shows account holder name and current balance

### BankAccountApp Class
- Contains the `main` method
- Handles user input and menu operations
- Creates and manages a `BankAccount` instance

## Error Handling

- Prevents withdrawal when the requested amount exceeds the current balance
- Displays "Invalid choice" for menu options outside 1-4

## Future Enhancements

- Multiple account support
- Transaction history
- Interest calculation
- Account types (Savings, Checking)
- Data persistence (file/database storage)
- Input validation for negative amounts

## License

This project is open source and available for educational purposes.

## Author

Created as a learning project for Java programming fundamentals.
