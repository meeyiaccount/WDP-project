# Use Case: Feature 1 Payment Proof Management

| | |
|---|---|
| **Owner** | Ishpal |
| **Feature** | 1. Payment Proof Management |
| **Team** | [Team name] |
| **Project** | OVOL Payment Desk, Problem statement 9a Credit Control Payment-Receipt Entry |
| **Company** | OVOL Singapore, paper and print media wholesale |
| **Module** | IT1925 Web Development Project |
| **Date** | [DD/MM/YYYY] |
| **Sources** | SCCCI problem brief (Oct 2026), OVOL client meeting summary (6 Nov 2026), client Q&A, meeting transcript |

> **Assumption markers.** Anything marked **(Assumption)** is not stated in OVOL's documents. It is our design decision and is listed in section 9 to confirm with the client.

---

## 1. Feature summary

**Payment Proof Management** brings customer payment proofs into the tool and keeps them organised. Credit control staff can **upload, view, edit and delete** proofs from WhatsApp, email, PDFs and bank slips. The tool reads each proof with **AI/OCR extraction**, flags **duplicate proofs**, and sends unreadable files to **Failed Files** so nothing is silently dropped.

**Why it matters.** OVOL's brief states that customers send proof of payment as WhatsApp images, emails, bank slips and PDFs, and credit control staff consolidate them by hand. This feature replaces that gathering and re-typing step.

**Staff stay in control.** The tool extracts and suggests. Staff confirm. It never writes to the Pronto ERP.

---

## 2. Actors

| Actor | Role |
|---|---|
| **Credit Control Executive** (primary) | Uploads, reviews, edits and deletes proofs; confirms extracted details |
| **Finance Employee** (secondary) | Views proofs and checks extracted details |
| **AI/OCR extraction** (system) | Reads each proof and returns the payment fields with a confidence level |
| **Customer** (external) | Sends the payment proof; is not a user of the tool |

---

## 3. Scope

### In scope for Feature 1
- Uploading proofs, tagging the source channel, and reading them with AI/OCR
- Viewing, searching, filtering, editing and deleting proofs
- Duplicate proof detection
- Failed Files list and recovery actions

### Handled by other features
| Topic | Feature |
|---|---|
| Payment records (amount, date, bank reference) as records to manage | 2. Payment Transaction Management |
| Customer and invoice records, outstanding balances | 3. Invoice & Customer Management |
| Matching payments to invoices, partial payments | 4. Payment Matching & Allocation |
| Conflicts, investigation notes, Excel export | 5. Exception Management & Excel Export |

### Out of scope (client-confirmed or deferred)
- Writing to the Pronto ERP
- An analytics dashboard
- Automatic pulling of files from WhatsApp or email (files are uploaded manually in the POC) **(Assumption)**

---

## 4. Business rules

| # | Rule | Source |
|---|---|---|
| BR1 | All payment proofs are digital | Transcript |
| BR2 | Proofs come from WhatsApp images, emails, bank slips and PDFs | Problem brief |
| BR3 | Each proof is one payment transaction, and its bank reference is kept as a separate field | Meeting summary, transcript |
| BR4 | Identical duplicate proofs are ignored (one is kept, the rest are logged) | Meeting summary, transcript |
| BR5 | Staff confirm extracted details before they are used; the tool never posts to the ERP | Problem brief, meeting summary |
| BR6 | Files that cannot be read are listed for staff to investigate, never silently discarded | Client request for 9D and 9F, applied here **(Assumption)** |
| BR7 | Accepted file types are JPG, PNG and PDF **(Assumption)** | Inferred from BR2 |
| BR8 | Two proofs are "identical" when payer, payment date, amount and bank reference all match **(Assumption)** | Inferred from BR4 |

---

## 5. Preconditions and postconditions (apply to all use cases)

**Preconditions**
- The Credit Control Executive is logged in.
- Proof files are available digitally (image or PDF).

**Postconditions: success**
- The proof is stored with its source channel and status.
- Extracted fields are available for staff to review.
- The proof appears in the library with a clear status and duplicate check.

**Postconditions: failure**
- No file is lost. Unsupported files are rejected with a message, and unreadable files appear in Failed Files.

---

## 6. Use case list

| ID | Use case | CRUD | Figma frames |
|---|---|---|---|
| **UC-1.1** | Upload proofs and extract details | Create | F1-02, F1-03, F1-04, F1-05 |
| **UC-1.2** | Browse the proof library and view a proof | Read | F1-01, F1-08 |
| **UC-1.3** | Review the AI extraction result and handle duplicates | Read, Update | F1-06, F1-07 |
| **UC-1.4** | Edit a proof | Update | F1-09, F1-10 |
| **UC-1.5** | Delete a proof | Delete | F1-11, F1-12 |
| **UC-1.6** | Manage failed files | Read, Update | F1-13 |

---

## 7. Use case details

### UC-1.1 Upload proofs and extract details (Create)

**Goal:** Get one or more payment proofs into the tool and have their details read automatically.
**Actor:** Credit Control Executive
**Trigger:** The executive selects "Upload proofs".

**Main flow**
1. **Open** the upload screen (F1-02).
2. **Select** one or more files by dragging them into the upload zone or choosing them.
3. **Choose** the source channel (WhatsApp, Email, Bank slip or PDF).
4. **Click** "Upload and extract".
5. **System** shows progress for each file: "Uploading", then "Reading with AI/OCR" (F1-03).
6. **System** extracts payer, payment date, amount, bank reference, invoice reference and customer code, and gives each field a confidence level (High, Medium or Low) **(Assumption)**.
7. **System** runs the duplicate check and sets the extraction status (Extracted, Needs review or Failed).
8. **System** adds the proofs to the library and shows "1 proof uploaded and extracted" (F1-05).

**Alternate flows**
- **A1. Several files at once.** Each file is processed separately and appears as its own row.
- **A2. Mixed results.** Readable files are extracted while unreadable files go to Failed Files (UC-1.6).

**Exception flows**
- **E1. Unsupported file type.** The system rejects the file and shows "Unsupported file type: .docx. Upload images (JPG, PNG) or PDFs." The executive can remove the file and continue with the others (F1-04).
- **E2. Extraction failed.** The file moves to Failed Files with a reason (UC-1.6).
- **E3. Duplicate detected.** The system marks the proof "Possible duplicate" and opens the duplicate review (UC-1.3).

**Postcondition:** The proofs are saved and listed with a status.

---

### UC-1.2 Browse the proof library and view a proof (Read)

**Goal:** Find a proof and see it in full.
**Actor:** Credit Control Executive, Finance Employee
**Trigger:** The user opens Payment Proof Management.

**Main flow**
1. **Open** the library (F1-01), which shows summary cards (Total proofs, Extracted, Needs review, Possible duplicates, Failed files).
2. **Search or filter** by file name, source channel or date range, or switch tabs (All proofs, Needs review, Duplicates, Failed files).
3. **Select** a row to see the preview panel.
4. **Click** "View" to open the full proof (F1-08), with zoom, rotate and page navigation for PDFs, and the details panel (file name, source channel, uploaded date, uploaded by, file size, linked payment, note) **(Assumption)**.

**Alternate flows**
- **A1. Empty library.** The screen shows "No payment proofs yet. Upload your first proofs."
- **A2. No search results.** The screen shows a "No matching proofs" message.

**Postcondition:** The user has seen the proof; nothing is changed.

---

### UC-1.3 Review the AI extraction result and handle duplicates (Read, Update)

**Goal:** Check what the tool read from a proof and decide what to do with a possible duplicate.
**Actor:** Credit Control Executive
**Trigger:** The executive selects a proof marked "Needs review" or "Possible duplicate".

**Main flow**
1. **Open** the "AI extraction result" panel (F1-06) next to the proof preview.
2. **Check** each extracted field. Low-confidence fields are outlined in amber.
3. **Correct** any wrong value in its input.
4. **Click** "Confirm details" (primary), or "Re-run extraction" to read the file again.

**Duplicate flow**
5. **System** shows the "Duplicate proof detected" dialog with the new proof and the existing one side by side, and highlights the matching fields (F1-07).
6. **Choose** "Ignore duplicate" (the new proof is logged and left out of totals), "Keep both" (staff decide it is a different payment), or "Cancel".

**Exception flows**
- **E1. Invalid value.** An invalid amount or date shows an inline error, for example "Enter a valid amount, for example 1,250.00".
- **E2. Same amount, different reference.** This is not a duplicate. It is passed to Feature 5 as a conflict for investigation.

**Postcondition:** The proof's extracted fields are confirmed, and its duplicate status is "Unique", "Duplicate ignored" or kept as a separate proof.

---

### UC-1.4 Edit a proof (Update)

**Goal:** Correct the details recorded about a proof.
**Actor:** Credit Control Executive
**Trigger:** The executive selects "Edit" on a proof.

**Main flow**
1. **Open** the Edit Proof panel (F1-09). The file itself is shown as a thumbnail and cannot be changed.
2. **Change** the source channel, customer code, linked payment or note **(Assumption: these four fields)**. Required fields are marked with a red asterisk.
3. **Click** "Save changes".
4. **System** updates the record and shows "Proof updated" (F1-10).

**Alternate flow**
- **A1. Cancel.** The panel closes and nothing changes.

**Exception flow**
- **E1. Customer code not found.** The system shows "Customer code not found" under the field and keeps the panel open.

**Postcondition:** The proof's record shows the new values. The original file is unchanged.

---

### UC-1.5 Delete a proof (Delete)

**Goal:** Remove a proof that is no longer needed.
**Actor:** Credit Control Executive
**Trigger:** The executive selects "Delete" on a proof.

**Main flow**
1. **Open** the confirmation dialog "Delete this proof?" with the file name (F1-11).
2. **Click** "Delete proof".
3. **System** removes the proof and shows "Proof deleted" (F1-12).

**Alternate flows**
- **A1. Linked proof.** If the proof is linked to a payment, the dialog adds the warning "This proof is linked to PAY-0012. The payment record stays, but its proof is removed." and a checkbox "I understand". "Delete proof" stays disabled until the box is ticked **(Assumption)**.
- **A2. Cancel.** The dialog closes and nothing is deleted.

**Postcondition:** The proof no longer appears in the library. A linked payment record stays.

---

### UC-1.6 Manage failed files (Read, Update)

**Goal:** Deal with files the tool could not read, so none is lost.
**Actor:** Credit Control Executive
**Trigger:** The executive opens the "Failed files" tab.

**Main flow**
1. **Open** the Failed files list (F1-13), which shows file name, source channel, failure reason (Unreadable image, No payment details found or Corrupted PDF), and uploaded time.
2. **Choose** an action for a file:
   - **Open original** to look at the file.
   - **Re-upload** to try a better copy.
   - **Enter manually** to key the payment details by hand.

**Alternate flow**
- **A1. No failed files.** The screen shows "No failed files".

**Exception flow**
- **E1. Re-upload fails again.** The file stays in the list with its new reason.

**Postcondition:** Each failed file is either re-processed, entered manually, or still listed for follow-up.
**Handover:** "Enter manually" creates a payment record in Feature 2 **(Assumption)**.

---

## 8. Traceability: use cases to Figma frames

All frames are in the Figma section **"Feature 1: Payment Proof Management"**.

| Frame | Name | Use case | CRUD |
|---|---|---|---|
| F1-01 | Proof library (with empty state) | UC-1.2 | Read |
| F1-02 | Upload proofs | UC-1.1 | Create |
| F1-03 | Upload in progress | UC-1.1 | Create |
| F1-04 | Upload error (unsupported file type) | UC-1.1 | Create |
| F1-05 | Library after upload | UC-1.1 | Create (result) |
| F1-06 | AI extraction result | UC-1.3 | Read, Update |
| F1-07 | Duplicate detected | UC-1.3 | Update |
| F1-08 | View proof | UC-1.2 | Read |
| F1-09 | Edit proof | UC-1.4 | Update |
| F1-10 | Library after edit | UC-1.4 | Update (result) |
| F1-11 | Delete proof (linked and unlinked versions) | UC-1.5 | Delete |
| F1-12 | Library after delete | UC-1.5 | Delete (result) |
| F1-13 | Failed files | UC-1.6 | Read |

---

## 9. Assumptions to confirm with the client

None of these appear in OVOL's documents.

| # | Assumption | Why we chose it |
|---|---|---|
| 1 | Accepted file types are JPG, PNG and PDF | These are the usual formats for photos, screenshots and bank advices |
| 2 | Files are uploaded manually; the tool does not pull from WhatsApp or email | The client has not asked for automatic ingestion in 9a |
| 3 | Two proofs are identical when payer, date, amount and bank reference all match | The client says to ignore "identical" proofs but does not define the term |
| 4 | AI/OCR gives a confidence level (High, Medium or Low) per field | It helps staff find fields to check first |
| 5 | A proof record has source channel, customer code, linked payment, note, and uploaded by | These fields support organising and matching proofs |
| 6 | Deleting a linked proof keeps the payment record | It protects payment data |
| 7 | "Enter manually" in Failed Files creates a payment record in Feature 2 | It avoids a second entry route |
| 8 | Failed files are never silently dropped | The client asked for this for 9D and 9F |

**Open questions for Ms Sun**
- Which file types do customers actually send (for example, HEIC from iPhones)?
- Should the tool pull proofs from email or WhatsApp, or is manual upload fine?
- How should an "identical" duplicate be defined?
- Is it acceptable to send proof images to an external AI/OCR service, given they contain bank details?

---

## 10. AI collaboration record

| Field | Entry |
|---|---|
| **AI tools used** | Figma AI (wireframes), Claude (drafting this use case and the prompts) |
| **AI-assisted sections** | Use case draft, SCUBA prompt for the Feature 1 frames |
| **Prompt structure** | SCUBA (Screen, Constraints, User, Business, Aesthetic) from the module slides |
| **Raw AI output** | [Screenshots saved as `F1_raw_v1.png` and so on] |
| **Problems found in the output** | [To fill in after reviewing the Figma result] |
| **Changes made by hand, and why** | [To fill in] |
| **Refined output** | [Screenshots saved as `F1_refined_v1.png` and so on] |
| **Peer review** | Weslyn, see `PeerReview_Ishpal.md` |
