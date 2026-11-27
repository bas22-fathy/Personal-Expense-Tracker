# Personal Expense Tracker

## Project track
Option A — Personal Expense Tracker (Python, OOP, SQLite).

## Description
A command-line application that records income and expenses, displays and filters transactions, edits or deletes records, and calculates a financial summary.

## Requirements
- Python 3
- SQLite (included with Python through the `sqlite3` module)
- Jupyter Notebook, Google Colab, or another notebook environment

## How to run
1. Open `Personal_Expense_Tracker.ipynb` in Jupyter Notebook or upload it to Google Colab.
2. Run the code cell.
3. Follow the command-line menu.
4. Select `0` to exit.

The application creates `expenses.db` automatically in the current working folder. Records remain saved between runs as long as this database file is kept.

## Main features
- Add income and expense records.
- View all records.
- Filter records by category or type.
- Edit a record by its ID.
- Delete a record by its ID.
- Display total income, total expenses, net balance, and spending per category.

## OOP design
- `Expense`: represents one transaction.
- `ExpenseTracker`: creates the database table and performs CRUD operations and financial calculations.

## Database
The SQLite table is named `transactions` and stores:
`id`, `title`, `amount`, `category`, `type`, and `date`.

The program uses parameterized SQL queries to safely pass user-entered values.
