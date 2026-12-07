# 4. Feature Specifications

## 4.1 Add Income

**Purpose:**
Allow users to record money received from different sources.

**Required Inputs:**

1. Amount
2. Income Category
3. Date
4. Description

**Available Income Categories:**

1. Salary
2. Business
3. Tuition
4. Freelancing
5. Gift
6. Other

**Expected Behavior:**

1. Accept income information from the user.
2. Validate all required inputs.
3. Automatically generate a unique transaction ID.
4. Save the income record.
5. Update the total income.
6. Make the transaction available in transaction history.

## 4.2 Add Expense

**Purpose:**
Allow users to record money spent on different activities and purchases.

**Required Inputs:**

1. Amount
2. Expense Category
3. Date
4. Description

**Available Expense Categories:**

1. Food
2. Transportation
3. Education
4. Shopping
5. Bills
6. Entertainment
7. Healthcare
8. Personal
9. Other

**Expected Behavior:**

1. Accept expense information from the user.
2. Validate all required inputs.
3. Automatically generate a unique transaction ID.
4. Save the expense record.
5. Update the total expenses.
6. Make the transaction available in transaction history.

## 4.3 View All Transactions

**Purpose:**
Allow users to view all recorded income and expense transactions.

**Information Displayed:**

1. Transaction ID
2. Transaction Type
3. Category
4. Amount
5. Date
6. Description

**Available Options:**

1. View All Transactions
2. View Income Only
3. View Expenses Only
4. View Transactions by Date

**Expected Behavior:**

1. Retrieve all saved transaction records.
2. Display transaction details in an organized format.
3. Separate income and expense records when requested.
4. Display transactions in chronological order when requested.
5. Show an appropriate message if no transactions exist.

## 4.4 View Current Balance

**Purpose:**
Allow users to view their current financial position.

**Information Displayed:**

1. Total Income
2. Total Expenses
3. Available Balance

**Calculation:**
Available Balance = Total Income - Total Expenses

**Expected Behavior:**

1. Calculate total income from all income transactions.
2. Calculate total expenses from all expense transactions.
3. Calculate the available balance.
4. Display all three values.
5. Recalculate the values automatically after adding, editing, or deleting transactions.

## 4.5 Search Transactions

**Purpose:**
Allow users to find specific income or expense records using different search criteria.

**Available Search Options:**

1. Search by Transaction ID
2. Search by Transaction Type
3. Search by Category
4. Search by Date
5. Search by Amount

**Expected Behavior:**

1. Allow users to select a search method.
2. Accept the required search value.
3. Search through saved transaction records.
4. Display all matching results.
5. Display an appropriate message if no matching transaction is found.

## 4.6 Manage Categories

**Purpose:**
Allow users to organize income and expenses by managing their transaction categories.

**Available Options:**

1. View All Categories
2. Add New Category
3. Rename Existing Category
4. Delete Category
5. Return to Main Menu

**Category Types:**

1. Income Categories
2. Expense Categories

**Expected Behavior:**

1. Display existing income and expense categories.
2. Allow users to create new categories.
3. Allow users to rename existing categories.
4. Allow users to delete unused categories.
5. Prevent deletion of categories currently associated with transactions unless those transactions are reassigned.
6. Prevent duplicate category names within the same category type.

## 4.7 Monthly Summary

**Purpose:**
Provide a financial overview of a selected month.

**Required Input:**

- Month
- Year

**Information to Display:**

1. Total Income
2. Total Expenses
3. Net Balance (Income - Expenses)
4. Highest Expense Category
5. Total Number of Transactions

**Expected Behavior:**

- Allow the user to select a month and year.
- Retrieve all transactions recorded during that month.
- Calculate and display the monthly financial summary.
- Identify the category with the highest total expenses.
- Display an appropriate message if no transactions exist for the selected month.
- Update the summary whenever transactions are added, edited, or deleted.

## 4.8 Edit Transaction

**Purpose:**
Allow users to modify previously recorded income or expense transactions.

**Required Input:**

- Transaction ID

**Editable Information:**

1. Amount
2. Category
3. Date
4. Description

**Expected Behavior:**

- Ask the user to enter a transaction ID.
- Search for the specified transaction.
- Display the existing transaction details.
- Allow the user to modify the required information.
- Validate all updated inputs.
- Preserve the original transaction ID.
- Save the updated transaction.
- Recalculate the current balance and update relevant summaries and budgets.
- Display an error message if the transaction ID is not found.

## 4.9 Delete Transaction

**Purpose:**
Allow users to permanently remove existing income or expense transactions.

**Required Input:**

- Transaction ID

**Expected Behavior:**

- Ask the user to enter a transaction ID.
- Search for the specified transaction.
- Display the transaction details before deletion.
- Ask the user to confirm the deletion.
- Delete the transaction only after confirmation.
- Update the current balance, monthly summaries, and relevant budgets.
- Display an error message if the transaction ID is not found.
- Cancel the operation if the user does not confirm deletion.

## 4.10 Budget Management

**Purpose:**
Allow users to set monthly spending limits and monitor their expenses.

**Budget Types:**

1. Overall Monthly Budget
2. Category-Based Monthly Budget

**Required Input:**

- Month
- Year
- Budget Amount
- Expense Category (for category-based budgets)

**Information to Display:**

1. Budget Limit
2. Total Amount Spent
3. Remaining Budget
4. Budget Usage Percentage
5. Budget Status

**Expected Behavior:**

- Allow users to create or update monthly budgets.
- Support overall and category-based monthly budgets.
- Calculate spending using recorded expense transactions.
- Display the remaining budget and usage percentage.
- Show a warning when spending reaches or exceeds the budget limit.
- Update budget information whenever transactions are added, edited, or deleted.

## 4.11 Savings Goals

**Purpose:**
Allow users to create financial goals and track their savings progress.

**Required Input:**

- Goal Name
- Target Amount
- Initial Saved Amount (optional)
- Target Date (optional)

**Information to Display:**

1. Goal Name
2. Target Amount
3. Current Saved Amount
4. Remaining Amount
5. Progress Percentage
6. Target Date

**Expected Behavior:**

- Allow users to create new savings goals.
- Allow users to add money to existing savings goals.
- Allow users to update or delete savings goals.
- Calculate the remaining amount and progress percentage.
- Display a completion message when the target is reached.
- Save all savings goal information permanently.

## 4.12 Save & Exit

**Purpose:**
Ensure all application data is safely saved before closing the application.

**Expected Behavior:**

- Save all transactions, categories, budgets, and savings goals to local files.
- Ensure all updated and deleted records are reflected in the saved files.
- Display a success message after successful saving.
- Close the application after saving successfully.
- Display an error message if saving fails.
- Allow the user to retry saving if an error occurs.
