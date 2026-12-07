# Use Case: Customer and Invoice Record Management

## 1. Actor
Accountant

## 2. Goal
To search for customer records, view outstanding invoices, and manage customer and invoice information efficiently.

## 3. Preconditions
- The accountant has successfully logged into the system.
- Customer and invoice records are stored in the system.

## 4. Main Flow
1. The accountant opens the Invoice & Customer Management feature.
2. The accountant enters a customer code into the search bar.
3. The system searches for the matching customer.
4. The system displays the customer's details.
5. The accountant selects the customer.
6. The system displays the customer's associated invoice records, including invoice number, due date, invoice amount, outstanding balance and invoice status.
7. The accountant can perform the following actions:
   - Add, view, update or delete customer records.
   - Add, view, update or delete invoice records.
8. The system validates the required information before saving any changes.
9. The system saves the changes, displays a success message and refreshes the relevant records.

## 5. Alternative Flows
- If the customer cannot be found, the system displays an error message and allows the accountant to search again.
- If an invoice cannot be found, the system displays an error message.
- If required information is missing, the system prompts the accountant to complete the required fields.
- If the information entered is invalid, the system rejects the changes and keeps the original information.
- If the accountant cancels a deletion, the record remains unchanged.
- If a customer has associated invoice records, the system prevents deletion until those invoices have been handled.

## 6. Postconditions
- Customer and invoice records are successfully created, viewed, updated or deleted.
- The system displays the latest record information after successful changes.
