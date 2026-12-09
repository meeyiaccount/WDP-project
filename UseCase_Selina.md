# Use Case: Customer and Invoice Record Management

**Owner:** Selina
**Group:** IT1925-03
**Feature:** Feature 3 – Invoice & Customer Management
**Client:** OVOL Singapore (paper and print media wholesale)
**Wireframe reference:** Figma frames 03.1 to 03.7

---

## 1. Actor
**Primary actor:** Accountant (OVOL staff member who manages customer records and invoice information)

## 2. Goal
To search for a customer, view their invoice records, and keep customer and invoice information accurate by creating, viewing, updating and deleting records.

## 3. Trigger
The accountant opens the Invoice & Customer Management page.

## 4. Preconditions
- The accountant has successfully logged into the system.
- Customer and invoice records are stored in the system.

## 5. Main Flow

### A. Search and View Customer Records (Frame 03.1)
1. The accountant opens Invoice & Customer Management.
2. The system shows the page with an empty search field and a "No customer selected" message.
3. The accountant enters a Customer Code and selects Search.
4. The system finds the matching customer.
5. The system displays the customer's name and customer code.
6. The system displays the customer's invoice records: invoice number, due date, invoice amount (SGD), outstanding balance (SGD) and invoice status (Paid / Unpaid).
7. The accountant may select one invoice row. The system highlights the selected invoice and shows its invoice number.

### B. Manage Customer Records (Frames 03.2 to 03.4)
**Add customer (03.2)**
1. The accountant selects Add Customer.
2. The system shows a form with Customer Name*, Customer Code*, Contact Number, Email Address and Billing Address (* = required).
3. The accountant enters the details and selects Save Customer.
4. The system validates the information.
5. The system saves the record and shows "Customer added successfully", with a button to return to Customer & Invoice Management.

**Edit customer (03.3)**
1. The accountant selects Edit Customer.
2. The system shows the form pre-filled with the customer's existing information.
3. The accountant changes the details and selects Update Customer.
4. The system validates the information.
5. The system saves the changes and shows "Customer updated successfully", with a button to return to Customer & Invoice Management.

**Delete customer (03.4)**
1. The accountant selects Delete Customer.
2. The system shows the customer's name and code, the question "Are you sure you want to delete this customer?" and a warning that associated invoice records are affected.
3. The accountant selects Confirm Delete.
4. The system checks whether the customer has associated invoices.
5. If there are none, the system deletes the record and shows "Customer deleted successfully".

### C. Manage Invoice Records (Frames 03.5 to 03.7)
**Add invoice (03.5)**
1. The accountant selects Add Invoice.
2. The accountant selects an existing customer by Customer Code. The system fills in the Customer Name automatically. Customer details cannot be typed manually.
3. The accountant enters the Invoice Number*, Invoice Due Date* and Invoice Amount (SGD)*.
4. The system sets the Outstanding Balance equal to the invoice amount and the Invoice Status to Unpaid automatically. Both are read-only.
5. The accountant selects Add Invoice.
6. The system validates the information, saves the invoice and shows "Invoice added successfully", with a button to return to Customer & Invoice Management.

**Edit invoice (03.6)**
1. The accountant selects an invoice and selects Edit Invoice.
2. The system shows the selected customer and the invoice details. Customer Code, Customer Name, Invoice Number, Outstanding Balance and Invoice Status are read-only.
3. The accountant updates the Invoice Due Date and/or Invoice Amount and selects Update Invoice.
4. The system validates the information, saves the changes and shows "Invoice updated successfully", with a button to return to Customer & Invoice Management.

**Delete invoice (03.7)**
1. The accountant selects an invoice and selects Delete Invoice.
2. The system shows the customer and invoice details as read-only, with the question "Are you sure you want to delete this invoice?" and a warning that the invoice record will be removed.
3. The accountant selects Confirm Delete.
4. The system deletes the invoice and shows "Invoice deleted successfully", with a button to return to Customer & Invoice Management.

### D. After every successful action
The system returns the accountant to Invoice & Customer Management and shows the latest records.

## 6. Alternative and Exception Flows

| Situation | System behaviour |
|---|---|
| **Customer not found** (Frame 03.1) | Shows an error message with the code entered, and a "Clear & try again" option so the accountant can search again. |
| **No customer selected** | Shows "No customer selected". Invoice actions are unavailable until a customer is found. |
| **Missing required information** | The system does not save, and prompts the accountant to complete the required fields. |
| **Invalid information** | The system rejects the entry, explains what is wrong and keeps the original information unchanged. |
| **Customer has associated invoices** (Frame 03.4 Blocked) | The system prevents the customer from being deleted. It explains that the invoices must be handled first, and offers a way to review the invoice records or go back. |
| **Deletion cancelled** | The record remains unchanged and the accountant returns to the main page. |
| **Add / Edit cancelled** | Nothing is saved and the accountant returns to the main page. |
| **Invoice no longer exists** | The system shows an error message and refreshes the invoice list. |

## 7. Field and Validation Rules

| Field | Rule |
|---|---|
| Customer Name | Required |
| Customer Code | Required; must be unique |
| Contact Number | Optional |
| Email Address | Optional; must be a valid email format if entered |
| Billing Address | Optional |
| Invoice Number | Required; must be unique; read-only after creation |
| Invoice Due Date | Required; valid date in DD/MM/YYYY format |
| Invoice Amount (SGD) | Required; must be a number greater than 0 |
| Outstanding Balance (SGD) | Read-only; set by the system |
| Invoice Status | Read-only; set by the system (Paid / Unpaid) |

## 8. Business Rules
- A customer with associated invoices cannot be deleted until those invoices are handled.
- An invoice must belong to an existing customer.
- When an invoice is created, the system sets the outstanding balance to the invoice amount and the status to Unpaid.
- Only the due date and invoice amount of an existing invoice can be edited.
- Every deletion requires confirmation.

## 9. Postconditions
- **Success:** Customer and invoice records are created, viewed, updated or deleted, and the system shows the latest information.
- **Failure or cancellation:** The original records remain unchanged.

## 10. Traceability to Wireframes

| Use case section | Figma frame(s) |
|---|---|
| Search and view (A) | 03.1 Customer selected / No customer selected / Customer not found |
| Add customer | 03.2 Add Customer, Add Customer Success |
| Edit customer | 03.3 Edit Customer, Edit Customer Success |
| Delete customer | 03.4 Delete Customer, Success, Blocked |
| Add invoice | 03.5 Add New Invoice, Success |
| Edit invoice | 03.6 Edit Invoice, Success |
| Delete invoice | 03.7 Delete Invoice, Success |

## 11. AI Assistance
- **Tools used:** ChatGPT (to help draft and refine wireframe prompts, and to check what was expected in this file) and Figma AI (to generate the wireframes from those prompts).
- **AI-assisted sections:** The wireframes (Frames 03.1 to 03.7) were generated from prompts based on this use case.
- **My work:** I wrote this use case, wrote and refined the prompts, reviewed every generated screen against this use case, and decided what to keep, change or reject.
- **Evaluation:** Notes on what the AI produced, what was missing or wrong, and what I changed are recorded in my AI evidence document.
