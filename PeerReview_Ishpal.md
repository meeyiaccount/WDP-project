# Peer Review: Feature 1 Payment Proof Management

**Person reviewed:** Ishpal\
**Feature owned:** 1. Payment Proof Management\
**Reviewer:** Weslyn\
**Project:** OVOL 9a Credit Control Payment-Receipt Entry (IT1925 Web Development Project)

This review covers Ishpal's contribution across the product development process, from requirements to teamwork.

---

## 1. Requirements and use case

**What was done well:**

* The use case document breaks Feature 1 down clearly across six use cases (`UC-1.1` to `UC-1.6`) covering the full CRUD cycle for payment proofs, along with clear boundaries separating Feature 1 from Features 2 through 5 and keeping staff in control before anything touches the Pronto ERP.
* Assumptions and open questions for Ms Sun are explicitly separated and documented, which makes it easy for the team to see what is confirmed from OVOL's materials versus what is a design assumption (such as accepted formats, duplicate matching criteria, and manual upload in the POC).

---

## 2. Design and prototype (Figma)

**What was done well:**

* Ishpal's feature is intuitive and easy to follow quickly, making the workflow straightforward for credit control and finance users.
* The prototype covers a thorough set of screens (`F1-01` to `F1-13`), including empty states, upload progress and unsupported-file errors, AI extraction confidence highlights, side-by-side duplicate comparisons, edit/delete confirmation flows, and the Failed Files recovery view.

**Anything else on the screens, flow or consistency with the rest of the team's file:**

* Having dedicated states for linked vs. unlinked proof deletion and clear status indicators (`Extracted`, `Needs review`, `Possible duplicate`, `Failed`) helps keep the flow consistent and prevents accidental data loss during review.

---

## 3. Use of AI tools

**What was done well:**

* Using the module's SCUBA prompt structure across Figma AI and Claude gave the Feature 1 wireframes and use case documentation a consistent baseline.
* The AI collaboration section sets up a clear record to track raw outputs, issues spotted during review, manual refinements, and final screenshots.

---

## 4. Integration and delivery

**What was done well:**

* Ishpal shared his files on time so they could be consolidated smoothly into the combined team file.
* The handover points to adjacent features—such as linked payment records, conflict handoff to Feature 5, and manual entry routes to Feature 2—are clearly noted so integration with the rest of the 9a flow is well-mapped.

---

## 5. Teamwork and communication

**What was done well:**

* Ishpal stepped in to help the team whenever issues came up on their side.
* The use case and frame mapping are organised in a way that makes it easy for teammates to trace how Feature 1 connects to the rest of the project.

**Anything else on communication or working together:**

* Keeping open assumptions and client questions clearly flagged helps align everyone when discussing edge cases and next steps across the team.

---

## Suggestions for improvement

1. **Scope the use case strictly to Feature 1 and fill in remaining placeholders.** Double-check that any broad 9a wording is scoped cleanly to Feature 1 and fill in remaining team and AI collaboration log entries before final submission.
2. **Keep every prototype screen aligned with its use case flow.** Make sure the view, edit, delete, and failed-file screens (`F1-08` to `F1-13`) match step-for-step with the corresponding use case flows and traceability table.
3. **Expand edge-case coverage for proofs.** Add explicit handling for edge cases such as re-uploading the exact same file twice, unsupported file formats, and deleting a proof that is already linked to a payment record.

---

## Overall

Ishpal put together a well-structured and user-friendly prototype for Payment Proof Management, backed by detailed use cases and clear flow coverage from upload through error and duplicate handling. He delivered his work on time for team consolidation and actively supported teammates when issues came up. Tightening up a few remaining documentation details and edge cases will make the submission even stronger.

Signed: Weslyn