# Requirement Analysis — 1.md + 2.md + 3.md (order creation)

**Status:** Draft, waiting for tester review
**Source:** `1.md` (background, user story, REQ-1 to REQ-8), `2.md` (business rules BR1 to BR5), `3.md` (validation rules and master data). No JIRA ticket.
**Readiness verdict: NOT READY (19 blockers)**

A **blocker** is a finding that stops a tester from writing a definite expected result. The 19 blockers are 12 gaps and 7 ambiguities. Risks are not counted.

Marks: ✅ clear, ⚠️ ambiguous or incomplete, ❌ missing.

---

## 1. Readiness score

| Item | Source | Mark | Findings |
|------|--------|------|----------|
| REQ-1 Individual or company order | 1.md:13 | ✅ | Outcome after submit missing, see G-01 |
| REQ-2 Customer details per type | 1.md:14 | ⚠️ | A-08, G-04 |
| REQ-3 Product, units or packs, quantity | 1.md:15 | ⚠️ | A-01, A-06, G-04, G-17 |
| REQ-4 Delivery date and note | 1.md:16 | ⚠️ | G-04, G-05 |
| REQ-5 Excel upload | 1.md:17 | ⚠️ | G-02 |
| REQ-6 Invalid rows | 1.md:18 | ❌ | G-06 |
| REQ-7 Summary file | 1.md:19 | ⚠️ | A-02, A-03, G-12 |
| REQ-8 Discount code | 1.md:20 | ⚠️ | A-04, G-07 |
| BR1 One product, price formula | 2.md:2 | ⚠️ | G-07 |
| BR2 No pack price for individuals | 2.md:3 | ✅ | |
| BR3 Automatic pack price for companies | 2.md:4-5 | ⚠️ | A-05, A-06, G-17 |
| BR4 Every order has a delivery date | 2.md:6 | ✅ | Date rules missing, see G-05 |
| BR5 Summary file on success | 2.md:7 | ⚠️ | A-02 |
| File-level validation | 3.md:1-6 | ⚠️ | G-15 |
| Column-level validation | 3.md:9-23 | ⚠️ | G-08, G-09, A-07 |
| Customer types | 3.md:26-30 | ⚠️ | A-08 |
| Product list | 3.md:33-41 | ⚠️ | G-10, G-16, G-17, A-09 |
| Discount codes | 3.md:45-49 | ⚠️ | G-07, G-11 |
| Roles and permissions | 1.md:5 | ❌ | G-13 |
| Performance | none | ❌ | G-14 |
| Security | none | ❌ | G-14 |
| Accessibility | none | ❌ | G-14 |
| Localisation (i18n) | none | ❌ | G-14 |
| Data and dependencies | 1.md:6 | ❌ | G-02 |

### Ticket fields

| Field | Mark | Note |
|-------|------|------|
| Summary / title | ❌ | None of the three files has a title |
| Description | ✅ | Background and user story (1.md:1-6) |
| Acceptance criteria | ❌ | See G-03 |
| Components | ❌ | Not stated |
| Linked issues | ❌ | Not stated |
| Attachments | ❌ | Sample Excel file is mentioned but was not provided |
| Fix version | ❌ | Not stated |

---

## 2. Gaps (missing information)

### High impact (blockers)

| ID | Gap | Evidence |
|----|-----|----------|
| G-01 | Nothing says what happens after a form order is submitted: whether it is saved, and whether a total is shown. A summary is defined only for Excel upload. | 1.md:2 "record customer orders"; 1.md:5 "see the total price for each customer" |
| G-02 | The sample Excel file was not provided. Header names, column order, sheet rules, blank rows, extra columns and maximum rows or size are not defined. | 1.md:6; 1.md:17 "see the sample file" |
| G-03 | There are no acceptance criteria. The files hold requirements, rules and data only. | 1.md:10-20 |
| G-04 | No validation rules or error behaviour for the order form. The validation tables are written as column rules for a file. | 1.md:13-16; 3.md:9 "Column-level validation" |
| G-05 | Delivery date rules are missing: past date, same day, earliest and latest date, non-working days, and the format on the form. Note length is also missing. | 1.md:16; 2.md:6; 3.md:22-23 |
| G-06 | Invalid row handling is undefined: reject the whole file or only the bad rows, and how errors are reported. | 1.md:18 "handled properly" |
| G-07 | Discount calculation is undefined. For a fixed 100 THB it is not stated whether it applies per unit, per pack or per order. It is also not stated whether a code applies on top of a pack price. | 2.md:2 "A discount code reduces the price"; 3.md:49 |
| G-08 | Order Ref rules are missing: whether it must be unique, whether it may repeat across rows, what a repeat means when an order has one product, and what happens if the same file is uploaded twice. It is also not stated how a form order gets a reference. | 3.md:12; 2.md:2 "An order has one product" |
| G-09 | Field limits are missing: lengths, allowed values for Customer Type, Phone and Tax ID format, and whether Quantity must be a positive whole number and has a maximum. | 3.md:12-23 |
| G-10 | Stock is listed but no requirement uses it: insufficient stock, stock reduction, several rows drawing on the same product, and how a pack order reduces stock counted in units. | 3.md:34-41 "Stock (units)" |
| G-11 | Discount code failure cases are missing: unknown code, ineligible SKU, no uses left (including part way through a file), letter case, and what counts as one use. | 3.md:46-49 "Available uses" |
| G-17 | P-006 has no pack. It is not stated what happens when a company chooses packs for it, or how automatic pack pricing treats it. | 3.md:41 "No pack"; 1.md:15; 2.md:4-5 |

Example for G-07: an Individual order for 5 units of P-001 with IPHONE100 totals 129,400 if the discount is per order, and 129,000 if it is per unit.

### Medium impact

| ID | Gap | Evidence |
|----|-----|----------|
| G-12 | Summary file details are missing: file name, sheet, column order, sorting and how staff receive it. | 1.md:19; 2.md:7 |
| G-13 | Roles and permissions are not defined beyond "sales staff". | 1.md:5 |
| G-14 | No non-functional requirements: performance, security, accessibility or localisation. | Absent from all three files |
| G-15 | File-level rules give no behaviour or message, and "empty" is not defined (no bytes, no rows, or header only). | 3.md:4-6 "Not support" |
| G-16 | Product and pack prices have no currency, and rounding is not defined. THB appears only for IPHONE100. | 3.md:36-41; 3.md:49 |

---

## 3. Ambiguities (two readings each)

### High impact (blockers)

| ID | Text | Reading 1 | Reading 2 |
|----|------|-----------|-----------|
| A-01 | "chooses single units or packs" (1.md:15), "number of packs" (2.md:2) and "the system automatically selects" the pack price (2.md:4). The file has no unit/pack column (3.md:12-23). | Staff choose, and Quantity is the number of units or of packs as chosen. | The system decides, and Quantity is always in units. |
| A-02 | "After the file is processed" (1.md:19) and "submitted successfully" (2.md:7). | A summary is returned even if some rows are invalid, covering the valid rows. | A summary is returned only if the whole file is valid. |
| A-03 | "total price is summed by Customer / Company Name" (1.md:19). | Rows with the same name are one customer. | Same-name customers are separate, identified by Tax ID, phone or customer type. |
| A-04 | REQ-8 is filed under "Excel upload" (1.md:20). | Discount codes work only for uploaded orders. | Discount codes work for uploaded and form orders. |
| A-05 | "automatically selects pack 3 price" (2.md:4-5). | "3" is a typing error and each product's own pack size applies. | "3" means a specific pack or tier. Only P-005 has pack size 3 (3.md:40). |
| A-06 | "if the ordered quantity reaches to pack" (2.md:4-5), for quantities that are not a multiple of the pack size. | Full packs at pack price and the remainder at unit price. | Pack price applies only to exact multiples, otherwise all units at unit price. |
| A-07 | SKU and Product are both required (3.md:18-19). | SKU decides the product and Product text is ignored. | Both must match, otherwise the row is invalid. |

Example for A-06: a company orders 7 units of P-001. Reading 1 gives 171,800 (120,000 + 2 × 25,900). Reading 2 gives 181,300 (7 × 25,900).

### Medium impact

| ID | Text | Reading 1 | Reading 2 |
|----|------|-----------|-----------|
| A-08 | Name and Phone "depend on Customer Type" (3.md:14, 17), but both types require them (3.md:29-30). | Both are always required. | There is a case where they are optional. Also not stated: what happens to Tax ID or Contact Person on an individual row. |

### Low impact

| ID | Text | Reading 1 | Reading 2 |
|----|------|-----------|-----------|
| A-09 | P-002 is named "iPhone Duo / Blue" but its details say "Black" (3.md:37). | The product is blue. | The product is black. |

---

## 4. Risks (what could ship broken)

All risks are inferences (low confidence) from the findings above, not stated behaviour.

| ID | Impact | Risk | From |
|----|--------|------|------|
| R-01 | High | Wrong totals charged, because developer and tester read pack or discount rules differently. | A-01, A-05, A-06, G-07, G-17 |
| R-02 | High | More units sold than are in stock. | G-10 |
| R-03 | High | Duplicate or partly imported orders after a failed or repeated upload. | G-06, G-08, A-02 |
| R-04 | High | Totals of different customers merged in the summary file. | A-03 |
| R-05 | High | Discount codes used more than 100 times, or on ineligible products. | G-11 |
| R-06 | Medium | Leading zeros lost in Phone and Tax ID, which are typed as "Number" (3.md:15, 17). | G-09 |
| R-07 | Medium | Form orders and uploaded orders validated or priced differently. | G-01, G-04, A-04 |
| R-08 | Medium | Unsafe or very large files accepted by the upload. | G-02, G-14 |

---

## 5. Questions for the author

### Blocking

1. Is a form order saved? (G-01)
2. Is the total of a form order shown to staff? (G-01)
3. Can you provide the sample Excel file? (G-02)
4. Which sheet and header rules apply to the upload? (G-02)
5. How are blank rows and extra columns treated? (G-02)
6. What are the maximum file size and row count? (G-02)
7. What are the acceptance criteria for REQ-1 to REQ-8? (G-03)
8. Which validation rules apply to the order form? (G-04)
9. How are form errors shown to staff? (G-04)
10. Which delivery dates are allowed? (G-05)
11. What is the maximum length of a note? (G-05)
12. If some rows are invalid, are the valid rows still created? (G-06)
13. How are row errors reported to staff? (G-06)
14. Is the 100 THB discount applied per unit, per pack or per order? (G-07)
15. Can a discount code be used on an order that gets a pack price? (G-07)
16. Must Order Ref be unique, and can it repeat across rows? (G-08)
17. What happens when the same file is uploaded twice? (G-08)
18. What is the maximum length of each text column? (G-09)
19. What are the allowed values of Customer Type? (G-09)
20. What format must Phone and Tax ID follow? (G-09)
21. What range of values may Quantity take? (G-09)
22. What should happen when an order exceeds available stock? (G-10)
23. What should happen for an unknown or ineligible discount code? (G-11)
24. What counts as one use of a code? (G-11)
25. What happens when uses run out part way through a file? (G-11)
26. What happens when a company orders packs of P-006, which has no pack? (G-17)
27. Do staff choose units or packs, or does the system decide? (A-01)
28. Does Quantity count units or packs? (A-01)
29. Is a summary file returned when the upload contains invalid rows? (A-02)
30. What identifies one customer when totals are summed? (A-03)
31. Can discount codes be used on form orders? (A-04)
32. What does "pack 3 price" mean? (A-05)
33. How is a quantity priced when it is not a multiple of the pack size? (A-06)
34. What happens when SKU and Product do not match? (A-07)

### Non-blocking

35. What columns and layout must the summary file have? (G-12)
36. How do staff receive the summary file? (G-12)
37. Which roles can create and upload orders? (G-13)
38. Are there performance requirements? (G-14)
39. Are there security requirements? (G-14)
40. Are there accessibility requirements? (G-14)
41. Are there localisation requirements? (G-14)
42. What should staff see when a file is rejected? (G-15)
43. What counts as an empty file? (G-15)
44. What currency applies to prices and totals? (G-16)
45. What rounding rule applies to totals? (G-16)
46. Are Name and Phone always required? (A-08)
47. What happens to company-only fields on individual rows? (A-08)
48. Is P-002 blue or black? (A-09)

---

## HUMAN REVIEW GATE

**Assumptions**
- The three files together are the full requirement set for one feature, order creation.
- `3.md` belongs to the same feature, although it has no heading that says so.

**What I could not confirm**
- The contents of the sample Excel file, which was not provided.
- Whether any JIRA ticket, design or earlier decision exists for this feature.
- The answer to every question above. For each one: insufficient information to determine.

**Confirm before I send these to the author.** Please confirm or edit the findings and questions. Scenario design should not start until they are confirmed.
