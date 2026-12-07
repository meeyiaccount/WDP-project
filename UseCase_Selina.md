# Use Case: Customer and Invoice Record Management

## 1. Actor
Accountant

## 2. Goal
To search for customer records, view outstanding invoices, and manage customer and invoice information.

## 3. Preconditions
- The accountant has successfully logged into the system.
- Customer and invoice records are stored in the system.

## 4. Main Flow
1. The accountant opens the Invoice & Customer Management feature.
2. The accountant enters a customer code into the search bar.
3. The system searches for the matching customer.
4. The system displays the customer's details.
5. The accountant selects the customer.
6. The system displays the customer's invoice records.
7. The accountant can add, view, update or delete customer and invoice records.
8. The system validates the information before saving any changes.
9. The system saves the changes and displays a success message.

## 5. Alternative Flows
- If the customer cannot be found, the system displays an error message.
- If required information is missing, the system prompts the accountant to complete the fields.
- If the information entered is invalid, the system rejects the changes and keeps the original information.
- If the accountant cancels a deletion, the record remains unchanged.
- If a customer has existing invoices, the system prevents deletion until the invoices are handled.

## 6. Postconditions
- Customer and invoice records are successfully created, viewed, updated or deleted.
- The system displays the latest record information.
