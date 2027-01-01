# BudgetApp | Personal Finance Console Application

A Java object-oriented budgeting prototype that brings account management, income and expense records, savings goals, reminders and budget analysis together in a terminal interface.

## What it implements

- Register and sign in through a local account workflow.
- Add, edit, view or delete income, expenses and savings goals.
- Persist records using Java object serialization and file helpers.
- Schedule reminders through Timer/TimerTask and create, load or analyze a budget.

## Source layout

- [`Code_implement.java`](Code_implement.java) — Entry point, domain objects, file persistence, console menus, reminders and budget analysis.

## Getting started

With a JDK installed, run from the repository root:

```bash
javac Code_implement.java
java Code_implement
```

## Scope and limitations

This is an educational offline application. Account passwords are handled locally without a production-grade password hashing/authentication system; use dummy credentials only. It is not a banking or financial advice product.
