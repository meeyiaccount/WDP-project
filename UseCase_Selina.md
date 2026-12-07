# Use Case: Customer and Invoice Record Management

## 1. Actor
Accountant

## 2. Goal
To search for customer records, view their invoice details, and manage customer and invoice information.

## 3. Preconditions
- The accountant has successfully logged into the system.
- Customer and invoice records are stored in the system.

## 4. Main Flow

### A. Search and View Customer Records
1. The accountant opens the Invoice & Customer Management feature.
2. The accountant enters a customer code into the search bar.
3. The system searches for the matching customer record.
4. The system displays the customer's name, customer code, contact number, email address and billing address.
5. The accountant selects the customer to view their associated invoices.
6. The system displays the invoice number, due date, invoice amount, outstanding balance and invoice status.

### B. Manage Customer Records
1. The accountant selects the option to add, edit or delete a customer record.
2. To add a customer, the accountant enters the required customer information.
3. To edit a customer, the accountant updates the selected customer's information.
4. To delete a customer, the accountant reviews the record and confirms the deletion.
5. The system checks the information before saving any changes.
6. The system displays a success message and refreshes the customer records after a successful action.

### C. Manage Invoice Records
1. The accountant selects the option to add, edit or delete an invoice.
2. To add an invoice, the accountant selects an existing customer and enters the invoice number, due date and amount.
3. To edit an invoice, the accountant updates the due date or invoice amount.
4. To delete an invoice, the accountant reviews the selected invoice and confirms the deletion.
5. The system validates the information before saving any changes.
6. The system displays a success message and refreshes the invoice records after a successful action.

## 5. Alternative and Exception Flows
- **Customer not found:** The system displays an error message and allows the accountant to search again using another customer code.
- **Invoice not found:** The system displays an error message.
- **Missing required information:** The system prompts the accountant to complete the required fields.
- **Invalid information:** The system rejects the changes and keeps the original information.
- **Customer has associated invoices:** The system prevents the customer from being deleted until the associated invoices are handled.
- **Deletion cancelled:** If the accountant cancels the deletion, the record remains unchanged.
- **Successful action:** The system saves the changes, displays a success message and refreshes the updated records.

## 6. Postconditions
- Customer and invoice records are successfully created, viewed, updated or deleted.
- The system displays the latest record information.
- Unsuccessful or cancelled actions do not change the original records.
