# First Bank Account Application

A Java Swing-based bank account management system for coursework submission.

## Project Overview

This application provides a comprehensive banking system with multiple account types and a user-friendly GUI interface.

## Features

- Multiple Account Types:
  - Savings Account
  - Current Account
  - Student Account
  - Joint Account
  - Fixed Deposit Account

- Database Integration:
  - Uses UCanAccess for Microsoft Access database connectivity
  - Stores customer information and account details

- GUI Interface:
  - User-friendly Swing-based interface
  - Account creation and management forms

## Project Structure

```
FirstBankAccountApp/
├── src/
│   ├── Main.java                 # Application entry point
│   ├── gui/
│   │   └── AccountForm.java      # Main GUI interface
│   ├── model/
│   │   ├── Account.java          # Abstract account base class
│   │   ├── SavingsAccount.java   # Savings account implementation
│   │   ├── CurrentAccount.java   # Current account implementation
│   │   ├── StudentAccount.java   # Student account implementation
│   │   ├── JointAccount.java     # Joint account implementation
│   │   └── FixedDepositAccount.java # Fixed deposit implementation
│   └── database/
│       └── [database classes]
├── lib/
│   └── UCanAccess-5.0.1-src/     # Database connectivity library
└── bank.accdb.accdb              # Microsoft Access database
```

## Technologies Used

- **Java** - Core programming language
- **Java Swing** - GUI framework
- **UCanAccess** - Microsoft Access database connectivity
- **Microsoft Access** - Database backend

## How to Run

1. Ensure you have Java JDK 8 or higher installed
2. Add the UCanAccess library to your classpath
3. Compile and run the Main.java file

```bash
javac -cp "lib/UCanAccess-5.0.1-src/*" src/*.java
java -cp ".:lib/UCanAccess-5.0.1-src/*" Main
```

## Account Types

### Savings Account
- Standard savings account with basic features
- Minimum deposit requirements apply

### Current Account
- Day-to-day banking account
- Lower minimum deposit requirements

### Student Account
- Special account for students
- Reduced fees and requirements

### Joint Account
- Account shared between multiple holders
- Additional validation for joint ownership

### Fixed Deposit Account
- Term-based investment account
- Fixed interest rate for specified period

## Database Schema

The application uses a Microsoft Access database (`bank.accdb.accdb`) to store:
- Customer personal information
- Account details and types
- Transaction records
- Branch information

## Development Team

This is a group coursework project developed for academic purposes.

## Requirements

- Java Runtime Environment (JRE) 8 or higher
- Microsoft Access Database Engine
- UCanAccess library (included in lib/ folder)
