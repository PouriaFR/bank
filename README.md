# Bit Bank — Bank Management System

A desktop banking management system built with **Java** and **JavaFX**, with a Persian user interface. Developed as an Advanced Programming course project.

## Features

**Customers**
- Manage accounts and check balances
- Transfer money, with a daily limit of 10 million Tomans
- Request loans (normal and *Tashilat*) and pay installments
- Request opening or closing an account

**Bank staff (role-based menus)**
- **Teller:** deposits, withdrawals and handling customer requests
- **Assistant manager:** reviews loan requests and forwards them to the branch manager
- **Branch manager:** reviews loan requests and views branch information
- **Bank manager:** creates branches and assigns staff

**Account types:** Current, Short-term (with profit) and Qarz-al-Hasaneh

## Concepts Used
- Object-oriented design: inheritance, abstraction and polymorphism
- Interfaces
- Custom exceptions
- Java Collections
- JavaFX scene management and CSS styling

## Project Structure
```
src/
├── account/      Account types
├── bank/         Core bank logic
├── branch/       Branch and staff roles
├── exceptions/   Custom exceptions
├── interfaces/   Shared interfaces
├── loan/         Loan types
├── output/       JavaFX pages and resources
├── person/       Customers and employees
└── request/      Customer requests
```

## How to Run
1. Install JDK 23 and the [JavaFX SDK](https://openjfx.io).
2. Clone the repository:
   ```bash
   git clone https://github.com/PouriaFR/bank.git
   ```
3. Open the project in IntelliJ IDEA and add the JavaFX SDK `lib` folder as a library.
4. Add these VM options:
   ```
   --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls,javafx.fxml
   ```
5. Run `Main.java`.

> Data is kept in memory and resets when the application closes.

## Authors
- Amirmohammad Mohammadi — [@Amirsts](https://github.com/Amirsts)
- Pouria Farahmand — [@PouriaFR](https://github.com/PouriaFR)
