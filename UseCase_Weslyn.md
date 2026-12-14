# Use Case - Payment Matching & Allocation

## Student

Weslyn Wong

## Problem Statement

Problem Statement 9a – OVOL – Credit Control Payment Receipt Entry

## Feature

Payment Matching & Allocation

## Primary Actor

Credit Control Staff

---

## Business Need

OVOL credit control staff currently review incoming customer payment receipts and manually match them to outstanding invoices before entering the information into the Pronto ERP system.

The process can become time-consuming when handling:
- Payments without invoice references
- One payment covering multiple invoices
- Partial payments
- Payment allocation corrections

A more efficient matching and allocation workflow is required to reduce manual effort and improve payment processing accuracy. 【1-e49ada】

---

## Goal

Allow credit control staff to automatically match customer payments to open invoices and review suggested allocations before confirmation.

---

## Preconditions

- Customer payment proof has been received.
- Payment details have been extracted.
- Customer and invoice records already exist in the system.

---

## Main Flow

1. Staff opens the Payment Matching Dashboard.
2. System displays unmatched payment records.
3. The Auto-Matching Engine compares:
   - Invoice Number
   - Customer Code
   - Payment Amount
4. Matching suggestions are displayed.
5. Staff reviews the suggested match.
6. Staff selects a payment.
7. Staff confirms the allocation.
8. The system updates invoice records.
9. Allocation history is recorded. 【1-e49ada】

---

## Key Business Rules

### FIFO Allocation

If no invoice reference is provided, the system allocates the payment to the oldest outstanding invoices first using FIFO logic. 【1-e49ada】

### Multi-Invoice Allocation

One customer payment may be allocated across multiple invoices when necessary. 【1-e49ada】

### Partial Payment Handling

If a payment amount is insufficient to fully settle an invoice, the invoice is marked as partially paid and the remaining outstanding balance is tracked. 【1-e49ada】

### Allocation Reversal

Staff can reverse incorrect allocations using the Void Match function. The reversal reason is recorded and the allocation history is updated. 【1-e49ada】

---

## Postconditions

- Invoice statuses are updated.
- Allocation records are saved.
- Audit history is generated.
- Staff can review past allocations.

---

## User Journey

Payment Received
↓
Auto Matching
↓
Staff Review
↓
FIFO Allocation Review
↓
Multi-Invoice Allocation
↓
Partial Payment Handling
↓
Save Allocation
↓
Allocation History
↓
Void Match (if required)

---

## AI Prompt Used

Design a web dashboard for OVOL Singapore Credit Control Payment Matching & Allocation. Include a payment matching dashboard, FIFO allocation review, multi-invoice allocation workflow, partial payment handling and allocation history management.

---

## AI-Assisted Design Process

### Initial AI Output

The initial AI-generated wireframe produced a generic payment allocation dashboard.

### Refinements Made

The following changes were made after reviewing the AI-generated output:

- Updated the colour scheme to match the team design system.
- Updated the navigation and branding to match OVOL.
- Added FIFO allocation workflow.
- Added multi-invoice allocation support.
- Added partial payment handling.
- Added allocation history tracking.
- Added Void Match functionality.
- Linked screens in Figma to create a complete user journey.

### Final Prototype Screens

1. Payment Matching Dashboard
2. FIFO Allocation Review
3. Multi-Invoice & Partial Payment Allocation
4. Allocation History
5. Void Match
