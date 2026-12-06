# CIMB Savings Accounts – Decorator Pattern

## Problem Statement
CIMB is a digital bank that offers GSave and UpSave savings accounts. As with a typical Savings Account, it contains accountNumber, accountName, and a balance for that account.

The typical savings account offers an interest rate of 1%. Its benefits are the "Standard Savings Account" benefits, as compared to other banks.

The GSave account offers an interest rate of 2.5%. Benefits include the "Standard Savings Account" plus access to "GCash transfer".

The UpSave account offers the highest interest rate of 4.0%. Benefits include the "Standard Savings Account" plus "with Insurance".

Develop a decorator pattern approach that implements the given UML diagram. Cimb.java must contain only the provided code (plus your own package name). BankAccountDecorator must be an interface. No methods other than those in the diagram may be added (setters and getters are allowed).

Methods:
1. showAccountType() – "Savings Account", "GSave" or "UpSave"
2. getInterestRate() – 1% Savings Account; 2.5% GSave; 4.0% UpSave
3. getBalance() – the balance of the account set
4. showBenefits() – "Standard Savings Account"; or the savings account benefits + "GCash Transfer" / "With Insurance"
5. computeBalanceWithInterest() – balance plus interest at the account's rate
6. showInfo() – account number, account name and balance

## UML Class Diagram
```mermaid
classDiagram
    class BankAccount {
        <<interface>>
        +showAccountType() String
        +getInterestRate() Double
        +getBalance() Double
        +showBenefits() String
        +computeBalanceWithInterest() Double
        +showInfo() String
    }
    class BankAccountDecorator {
        <<interface>>
        +setBankAccount(BankAccount) void
    }
    class SavingsAccount {
        -accountNumber String
        -accountName String
        -balance Double
    }
    class GSave { -bankAccount BankAccount }
    class UpSave { -bankAccount BankAccount }
    class Cimb { +main(String[]) void }
    BankAccount <|.. SavingsAccount
    BankAccount <|-- BankAccountDecorator
    BankAccountDecorator o-- BankAccount
    BankAccountDecorator <|.. GSave
    BankAccountDecorator <|.. UpSave
    Cimb ..> BankAccount
```
