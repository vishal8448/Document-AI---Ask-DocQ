# Ask DocQ AI: Version 1 Requirements

## Problem
Finance and accounts teams check invoices by hand. They open each file, type the details into Excel, find the matching purchase order (PO) and compare the two. This is slow and boring, and mistakes slip through: the same invoice gets paid twice, or a vendor bills more than was agreed.

## Users
| Role | What they do |
|---|---|
| Accounts executive (uploader) | Uploads files, fixes wrongly read values, sends results for approval |
| Finance manager (approver) | Reviews flagged invoices, approves or rejects them |

Nobody can approve their own upload.

## Version 1 scope
**In**
- Login with the two roles above
- Invoices and POs as PDF (typed or scanned), in English, in INR
- Up to 100 invoices and 100 POs per batch, 10 MB per file
- Reading key fields, duplicate checks, invoice-to-PO matching
- Excel report, approval step, history of who did what and when
- Simple web screens for upload, results and approval

**Out**
- AI agents, chat and document question answering
- Excel inputs, bank statements, contracts, handwriting
- Line-by-line item matching, part billing, goods receipts
- Payments, email, accounting software connections
- Multiple companies, multiple currencies

## Workflow
1. Uploader adds invoices and POs.
2. System reads each file, using OCR for scans.
3. It pulls out vendor name, GSTIN (if present), invoice number, PO number, dates, subtotal, tax and total.
4. Uploader corrects anything unreadable or doubtful.
5. System runs the rules below.
6. Uploader sends the results for approval.
7. Approver approves or rejects each flagged invoice, with a reason.
8. System creates the final Excel report.

## Rules
Vendors are matched by GSTIN, or by cleaned-up name if GSTIN is missing.

| Result | When |
|---|---|
| Same file | The exact file was uploaded before. It is skipped and noted. |
| Duplicate | Same vendor, invoice number and financial year (April to March) |
| Possible duplicate | Same vendor, date and total, but a different invoice number |
| Amount mismatch | Invoice total and PO total differ by more than ₹1 |
| PO problem | PO number is missing or not found, or the vendor differs |
| Repeat PO | More than one invoice points to the same PO |
| Bad data | A required field is missing, subtotal + tax differs from total by more than ₹1, the invoice date is in the future, or the due date is before the invoice date |

- The ₹1 allowance covers rounding only.
- The system never guesses a value. Unclear fields go to a person.
- The system never deletes or rejects an invoice on its own.

## Success measures
We will make a set of fake invoices and POs, plant known errors in them and write down the correct answers. Then we will measure:

- **Reading:** how many fields are correct, for typed and scanned files separately
- **Duplicates:** how many real ones are caught, and how many alerts are false
- **Mismatches:** how many planted errors are found or missed
- **Manual work:** how many invoices need a person to correct them
- **Speed:** processing time per file
- **Reliability:** whether one bad file leaves the rest of the batch working

Targets will be set after the first test run. No accuracy is claimed yet.
