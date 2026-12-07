# 5. Data Requirements

## 5.1 Transaction Information

Each transaction must contain the following information:

1. Transaction ID – A unique identification number.
2. Transaction Type – Income or Expense.
3. Amount – The transaction amount in Bangladeshi Taka.
4. Category – The category assigned to the transaction.
5. Date – The transaction date (DD-MM-YYYY).
6. Description – A short explanation of the transaction.

**Data Rules:**

- Every transaction must have a unique ID.
- Transaction amounts must be greater than zero.
- Transaction type must be either Income or Expense.
- Every transaction must belong to a valid category.
- Transaction dates must be valid.

## 5.2 Category Information

Each category must contain the following information:

1. Category ID – A unique identification number.
2. Category Name – The name of the category.
3. Category Type – Income or Expense.

**Data Rules:**

- Every category must have a unique ID.
- Category type must be either Income or Expense.
- Duplicate category names are not allowed within the same category type.
- Categories associated with existing transactions cannot be deleted unless the transactions are reassigned.
- Users can add, rename, and delete unused categories.

## 5.3 Budget Information

Each budget must contain the following information:

1. Budget ID – A unique budget identification number.
2. Budget Type – Overall or Category-Based.
3. Category – The assigned expense category (if applicable).
4. Budget Amount – The maximum spending limit.
5. Month – The budget month.
6. Year – The budget year.

**Data Rules:**

- Every budget must have a unique ID.
- Budget amounts must be greater than zero.
- Each budget must belong to a specific month and year.
- Category-based budgets must use a valid expense category.
- Only one overall monthly budget is allowed per month.
- Only one budget per category is allowed for the same month.
- Spending information must be calculated from recorded expense transactions.

## 5.4 Savings Goal Information

Each savings goal must contain the following information:

1. Goal ID – A unique goal identification number.
2. Goal Name – The name of the savings goal.
3. Target Amount – The amount the user wants to save.
4. Saved Amount – The amount currently saved.
5. Target Date – The expected completion date (optional).

**Data Rules:**

- Every savings goal must have a unique ID.
- Goal names cannot be empty.
- Target amount must be greater than zero.
- Saved amount cannot be negative.
- Saved amount cannot exceed the target amount.
- Users can create, update, and delete savings goals.
