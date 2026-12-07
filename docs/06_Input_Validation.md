# 6. Input Validation

The application must validate all user inputs to prevent invalid data.

## 6.1 Amount Validation

- Amounts must be numeric.
- Amounts must be greater than zero.

## 6.2 Date Validation

- Dates must follow the DD-MM-YYYY format.
- Dates must represent valid calendar dates.

## 6.3 Menu Validation

- Menu selections must be valid numbers.
- Invalid selections must display an error message.

## 6.4 Category Validation

- Selected categories must exist.
- Category types must match the transaction types.
- Category names cannot be empty or duplicated within the same type.

## 6.5 Transaction Validation

- Transaction IDs must exist when editing or deleting.
- Required transaction fields cannot be empty.

## 6.6 Budget Validation

- Budget amounts must be greater than zero.
- Month and year must be valid.

## 6.6 Savings Goal Validation

- Goal names cannot be empty.
- Target amounts must be greater than zero.
- Saved amounts cannot be negative or exceed target amounts.
