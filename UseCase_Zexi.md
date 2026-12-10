# Use Case — Exception Management & Excel Export

**Project:** OVOL Payment-Receipt Entry System

**Feature:** Exception Management & Excel Export

**Actor:** Credit Control Staff

**Purpose:** To allow me to manage payment exceptions, investigate unmatched payments, update their statuses and export payment records into Excel.

---

## UC01: View Exceptions

**Description:** Allows me to view all payment exceptions recorded in the system.

**Preconditions:**
- I have accessed the system.
- Payment exception records are available.

**Main Flow:**
1. I open the Exception Management dashboard.
2. The system displays all recorded payment exceptions.
3. I view the payment details, exception types and statuses.
4. I can search or filter the exceptions.
5. I select an exception to view its details.

**Postcondition:**
- I can successfully view the selected exception.

---

## UC02: Create Exception

**Description:** Allows me to create a new exception record when a payment cannot be matched to an invoice.

**Preconditions:**
- I have accessed the Exception Management dashboard.

**Main Flow:**
1. I click the Add Exception button.
2. The system displays a form.
3. I enter the payment details and exception information.
4. I click Save.
5. The system checks that the information is valid.
6. The system saves the new exception record.
7. A confirmation message is displayed.

**Alternative Flow:**
- If I leave required fields empty or enter invalid information, the system displays an error message.

**Postcondition:**
- A new exception record is saved.

---

## UC03: Update Exception

**Description:** Allows me to edit existing exception records.

**Preconditions:**
- The selected exception record exists.

**Main Flow:**
1. I select an existing exception.
2. The system displays its details.
3. I click Edit.
4. I make the necessary changes.
5. I click Save.
6. The system checks and saves the updated information.
7. A confirmation message is displayed.

**Alternative Flow:**
- If I enter invalid information, the system displays an error message.

**Postcondition:**
- The exception record is updated successfully.

---

## UC04: Delete Exception

**Description:** Allows me to delete an incorrectly created exception record.

**Preconditions:**
- The selected exception record exists.

**Main Flow:**
1. I select the exception record.
2. I click Delete.
3. The system displays a confirmation message.
4. I confirm the deletion.
5. The system deletes the exception record.
6. A confirmation message is displayed.

**Alternative Flow:**
- If I cancel the deletion, the record remains in the system.

**Postcondition:**
- The selected exception record is deleted.

---

## UC05: Investigate Exception

**Description:** Allows me to investigate payment issues and update their progress.

**Preconditions:**
- An exception record exists in the system.

**Main Flow:**
1. I open an existing payment exception.
2. I review the payment and exception details.
3. I investigate the payment issue.
4. I add investigation notes or customer clarifications.
5. I update the exception status to Pending, Investigating or Resolved.
6. I save the changes.
7. The system updates the exception record.

**Alternative Flow:**
- If I cannot resolve the issue, I keep the status as Pending or Investigating for further action.

**Postcondition:**
- The investigation notes and latest status are saved.

---

## UC06: Export to Excel

**Description:** Allows me to export payment and exception records into an Excel file.

**Preconditions:**
- Payment or exception records are available in the system.

**Main Flow:**
1. I open the Excel Export function.
2. The system displays the export options.
3. I choose to export all records or filtered records.
4. I confirm the export.
5. The system generates an Excel file.
6. A confirmation message is displayed.

**Alternative Flow:**
- If there are no records to export, the system displays a message informing me.

**Postcondition:**
- The selected records are exported into an Excel file.

---

# User Journey — Investigating an Unmatched Payment

**Scenario:** A customer makes a bank transfer of $850 but does not provide an invoice number. The system cannot match the payment to an invoice, so it is flagged as an exception.

1. I open the Exception Management dashboard.
2. I view the list of payment exceptions.
3. I select the unmatched $850 payment.
4. I review the payment and customer details.
5. I investigate the issue and contact the customer for clarification if necessary.
6. I record the investigation notes and update the exception status.
7. Once the payment is identified and handled, I mark the exception as Resolved.
8. I export the payment and exception records into Excel for further processing.

---

## Acknowledgement

- **ChatGPT (OpenAI):** Referred to for guidance, ideas and assistance in organising and refining parts of the use case.
- **Figma AI:** Used to generate wireframe suggestions and explore possible interface designs.

The final use case and design decisions were reviewed and refined by me to suit the project requirements.
