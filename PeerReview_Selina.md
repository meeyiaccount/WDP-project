# Peer Review – Exception Management & Excel Export

## 1. Reviewer Information
- **Reviewer:** Selina
- **Group:** IT1925-03
- **Reviewed Member:** Ze Xi
- **Feature:** Exception Management & Excel Export
- **Project:** OVOL Payment-Receipt Entry System

## 2. Strengths

1. **Clear organisation:** The use case is separated into six individual functions, making the feature requirements easy to understand.

2. **Good functional coverage:** It covers viewing, creating, updating and deleting exceptions, investigating payment issues and exporting records into Excel.

3. **Practical user journey:** The unmatched payment scenario involving an $850 bank transfer provides a realistic example of how Credit Control Staff may investigate payment exceptions.

4. **Alternative flows:** The use case considers situations such as invalid information, cancelled deletion and having no records available for export.

5. **Clear actor and purpose:** The Credit Control Staff actor and the purpose of the feature are clearly identified.

## 3. Areas for Improvement

1. **Field validation:** UC02 could specify which payment details and exception information are required when creating a new exception.

2. **Investigation process:** UC05 could provide more detail about how staff record investigation findings and customer clarifications.

3. **Status management:** The use case lists Pending, Investigating and Resolved, but could explain the system's response after a status is updated.

4. **Excel export details:** UC06 could identify the information included in the exported Excel file, such as payment details, exception types and statuses.

5. **Error handling:** UC03 could explain that the original exception record remains unchanged if an update contains invalid information.

## 4. Suggestions for Improvement

- Include clearer validation rules for required fields.
- Explain how investigation notes and status changes are saved.
- Specify the data fields included in the Excel export.
- Include clearer system responses for unsuccessful operations.
- Ensure the user journey reflects the complete process from identifying an unmatched payment to resolving the exception.

## 5. Overall Feedback

Overall, the use case is well organised and covers the main functions required for Exception Management and Excel Export. The user journey provides a practical example of investigating an unmatched payment.

Further improvements to the validation rules, investigation process, status management and Excel export details would make the use case more comprehensive and easier to translate into a structured wireframe prompt.

**Reviewer's conclusion:** The use case provides a good foundation, with opportunities to improve the level of detail and clarity in its system interactions.

## 6. Review Scope

This review is based on the use case and user journey provided. The wireframe and prototype were not included in the materials reviewed, so no assessment of those deliverables is made.
