# 10. Testing & Error Handling

## 10.1 Functional Testing

Test all major application features:

1. Add Income
2. Add Expense
3. View All Transactions
4. View Current Balance
5. Search Transactions
6. Manage Categories
7. Monthly Summary
8. Edit Transaction
9. Delete Transaction
10. Budget Management
11. Savings Goals
12. Save & Exit

## 10.2 Input Testing

Test the application using:

- Valid numeric values.
- Negative amounts.
- Zero amounts.
- Alphabetic input where numbers are expected.
- Empty inputs.
- Invalid dates.
- Invalid menu selections.
- Non-existing transaction IDs.

## 10.3 File Handling Testing

- Test loading existing files.
- Test starting the application when files are missing.
- Test saving new records.
- Test updating and deleting records.
- Test restarting the application to verify data persistence.
- Test file access and writing errors.

## 10.4 Error Handling Rules

- Display clear error messages.
- Prevent invalid data from being saved.
- Avoid unexpected program termination.
- Handle file errors safely.
- Allow users to retry failed operations.
- Protect existing records from accidental data loss.
