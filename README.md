# CIMB Decorator Pattern Implementation
## Problem Statement
CIMB is a digital bank that offers GSave and UpSave savings accounts.   As with a typical Savings Account, it contains accountNumber, accountName, and a balance for that account.

The typical savings account offers an interest rate of 1%.
The benefits of the typical savings account is the same with the "Standard Savings Account" as compared to other banks.

The GSave account offers an interest rate of 2.5%.
Benefits include the "Standard Savings Account" plus access to "GCash transfer".

The UpSave account offers the highest interest rate of 4.0%.
Benefits include the "Standard Savings Account" plus "with Insurance".

## Objective
Develop a decorator pattern approach that will implement the given UML diagram.
<img width="781" height="507" alt="image" src="https://github.com/user-attachments/assets/6249c0f4-738f-4bde-b700-f5567320cb6d" />

The `BankAccountDecorator` must be an interface.

## Expected Output
The program should display the account number, account name, balance, account type, interest rate, new balance, and benefits for:
1. Savings Account
2. GSave
3. UpSave

## Technologies Used
- Java
- Object-Oriented Programming
- Decorator Design Pattern
