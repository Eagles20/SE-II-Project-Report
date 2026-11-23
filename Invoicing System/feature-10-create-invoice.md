# Feature: Create Invoice

**Feature ID:** 10
**Branch pattern:** `feature/10-create-invoice`
**Status:** Draft
**Created:** 2026-11-19
**Input:** Create a draft invoice for a project from approved time (services) and expenses.
**Depends on:** [Feature 2 — Maintain Company](feature-2-maintain-company.md); [Feature 4 — Maintain Customers](feature-4-maintain-customers.md); [Feature 6 — Maintain Projects and Budget Approval](feature-6-maintain-projects.md); [Feature 8 — Project Roles and Assignments](feature-8-project-roles-and-assignments.md); [Feature 9 — Time Entry, Review, and Approval](feature-9-time-entry-and-approval.md)

---

## User Stories

### US-10.1: Create a draft invoice

**As an** accounting clerk  
**I want to** create a draft invoice for a project from approved time  
**So that** I do not retype hours.  
**Priority:** P1  
**Independent test:** Create a draft from approved time and verify line totals and invoice total.  
**Acceptance Scenarios:** see ### US-10.1 under Gherkin AC

### US-10.2: Choose the date range

**As a** clerk  
**I want to** choose the date range and see the services lines (role, rate, hours, total)  
**So that** I bill only the period I choose.  
**Priority:** P1  
**Independent test:** Create a draft for one date range and verify only that range is billed.  
**Acceptance Scenarios:** see ### US-10.2 under Gherkin AC

### US-10.3: Add expenses

**As a** clerk  
**I want to** add expense lines (date, description, total)  
**So that** costs paid for the client appear on the same invoice.  
**Priority:** P1  
**Independent test:** Add an expense to a draft and verify the invoice total.  
**Acceptance Scenarios:** see ### US-10.3 under Gherkin AC

### US-10.4: Edit or discard a draft

**As a** clerk  
**I want to** edit or discard a draft before issuing it  
**So that** mistakes are fixed before the invoice is final.  
**Priority:** P1  
**Independent test:** Discard a draft and verify its time can be billed again.  
**Acceptance Scenarios:** see ### US-10.4 under Gherkin AC

### US-10.5: View invoices

**As a** project manager  
**I want to** view invoices of my projects  
**So that** I can check what was billed on my projects.  
**Priority:** P1  
**Independent test:** Open invoices as project manager and as USER; verify own projects only and denial.  
**Acceptance Scenarios:** see ### US-10.5 under Gherkin AC

---

## Functional Requirements

- **FR-001:** The system MUST create one invoice for one project and its customer.
- **FR-002:** Services lines MUST be built only from APPROVED time not yet linked to an invoice item.
- **FR-003:** The system MUST group time into one services line per project role and rate. Each line has start date, end date (the earliest and latest date of its time), role, description, rate, hours, and total (hours x rate, two decimals).
- **FR-004:** Line description MUST default to the role name followed by the distinct task info of its time; the clerk MAY edit it on the draft.
- **FR-005:** The system MUST let the clerk add, edit, and remove expense lines (date, description, total greater than zero) on a draft.
- **FR-006:** Invoice total MUST equal the services total plus the expenses total.
- **FR-007:** The system MUST NOT create an invoice with no services lines and no expense lines.
- **FR-008:** A new invoice MUST have status DRAFT, no invoice number, no invoice date, and no due date.
- **FR-009:** The system MUST copy the customer's invoice terms (NET_15 or NET_30) onto the draft.
- **FR-010:** The system MUST link included time to its services line (invoiceItemId) so that it cannot be used twice and is locked.
- **FR-011:** The system MUST release linked time when a line is removed or the draft is discarded.
- **FR-012:** OWNER_ADMIN and ACCOUNTING_CLERK MAY create, edit, and discard drafts.
- **FR-013:** OWNER_ADMIN, ACCOUNTING_CLERK MAY view all invoices; PROJECT_MANAGER MAY view invoices of own projects; USER has no access.

---

## Assumptions

- The invoice layout in the notes is the model. Header fields (invoice number, date, due date, remit to) are filled in Feature 11.
- Invoice statuses are DRAFT, ISSUED, and VOID.
- Expenses are typed in by the clerk; there is no expense approval in this version.
- No tax or discount lines.
- Example: Programmer, 12/1-12/15, task info, rate 100.00, hours 60, total 600.00.

---

## Edge Cases

- No approved unbilled time and no expenses -> `ValidationException`.
- Time already on another draft -> not offered.
- Rate changed after approval: the line uses the project role rate at draft time.
- Project CLOSED: invoicing remaining approved time is still allowed.
- Removing the last line of a draft -> allowed; the draft cannot be issued until it has a line.

---

## Success Criteria

- **SC-001:** Every Gherkin scenario has at least one JUnit test before merge.
- **SC-002:** Line total = hours x rate, rounded to two decimals.
- **SC-003:** Invoice total = services total + expenses total.
- **SC-004:** A time entry is never on two invoices.
- **SC-005:** Discarding a draft frees its time.

---

## Key Entities

- **Invoice** — a bill for one project.
- **InvoiceItem** — a services line.
- **InvoiceExpense** — an expense line.
- **ProjectTime** — approved time that feeds services lines.

---

## Initial Data Model

### Invoice

- id: String — Primary key
- number: String — Optional until issued, unique
- project_id: Project reference — Required
- customer_id: Customer reference — Required
- invoice_terms: Enum — One of NET_15 | NET_30, copied from customer
- invoice_date: Date — Optional until issued
- due_date: Date — Optional until issued
- services_total: Decimal — Required
- expenses_total: Decimal — Required
- total: Decimal — Required
- status: Enum — One of DRAFT | ISSUED | VOID, required

### Invoice Item (services)

- id: String — Primary key
- invoice_id: Invoice reference — Required
- project_role_id: Project Role reference — Required
- start_date: Date — Required
- end_date: Date — Required
- role_name: String — Required (copy)
- description: String — Required
- rate: Decimal — Required
- hours: Decimal — Required
- amount: Decimal — Required

### Invoice Expense

- id: String — Primary key
- invoice_id: Invoice reference — Required
- date: Date — Required
- description: String — Required
- amount: Decimal — Required, > 0

---

## Gherkin AC

### US-10.1 — Create a draft invoice

#### Scenario: Services line from approved time

- **Given** project P-001 has 60 approved hours for "Programmer" at 100.00 from 12/1 to 12/15
- **When** the clerk creates an invoice for the project
- **Then** a DRAFT invoice has one services line: role "Programmer", 12/1-12/15, rate 100.00, hours 60, total 600.00
- **And** the invoice total is 600.00

#### Scenario: Nothing to bill

- **Given** the project has no approved unbilled time and no expenses are entered
- **When** the clerk creates an invoice
- **Then** the system throws `ValidationException`

### US-10.2 — Choose the date range

#### Scenario: Only the chosen dates

- **Given** approved time exists in November and December
- **When** the clerk creates an invoice for December only
- **Then** only December time is in the lines

#### Scenario: Pending time is not billed

- **Given** 10 hours are PENDING and 20 hours are APPROVED
- **When** the clerk creates an invoice
- **Then** only the 20 approved hours are billed

### US-10.3 — Add expenses

#### Scenario: Add an expense

- **Given** a DRAFT invoice with total 600.00
- **When** the clerk adds expense Train ticket for 45.50
- **Then** the expenses total is 45.50 and the invoice total is 645.50

### US-10.4 — Edit or discard a draft

#### Scenario: Discard frees time

- **Given** a DRAFT invoice includes approved time
- **When** the clerk discards the draft
- **Then** that time can go on a new invoice

### US-10.5 — View invoices

#### Scenario: User denied

- **Given** a USER is logged in
- **When** the user opens invoices
- **Then** the system throws `NotAuthorizedException`

---

## Data Ownership

- Invoices are company financial records managed by owner and clerks.
- Each invoice belongs to one project and one customer.

---

## API Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `InvoiceService` | `createDraft(projectId, dateRange)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Builds services lines and totals. |
| `InvoiceService` | `updateItemDescription(invoiceId, itemId, text)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Draft only. |
| `InvoiceService` | `removeItem(invoiceId, itemId)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Draft only; releases time. |
| `InvoiceService` | `addExpense(invoiceId, date, description, amount)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Draft only. |
| `InvoiceService` | `updateExpense(expenseId, ...)` / `removeExpense(expenseId)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Draft only. |
| `InvoiceService` | `discardDraft(invoiceId)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Releases time. |
| `InvoiceService` | `findInvoices(customerId, projectId, status, dateRange)` | required | OWNER_ADMIN, ACCOUNTING_CLERK, PROJECT_MANAGER (own) | Returns `InvoiceView` list. |
| `InvoiceService` | `getInvoice(invoiceId)` | required | same | Returns `InvoiceDetailView`. |

---

## Screen Requirements

- `InvoiceListPanel`: filters (customer, project, status, dates), table (number, customer, project, invoice date, total, status), New Invoice button.
- `InvoiceDraftDialog`: project, date range, preview of **Services** (date range, role, description, rate, hours, total) and **Expenses** (date, description, Add Expense, Remove, Save Draft.
- `InvoiceDetailPanel`: same layout, read-only after issue.

---

## Definition of Done

- [ ] Domain, services, and Swing UI implemented per this spec
- [ ] **Success Criteria (SC-00N)** met
- [ ] All Gherkin scenarios have passing tests (`mvn test`)
- [ ] Data model and service reference docs updated if changed

---

## Out of Scope

* Issuing and voiding 
* Tax, discounts, credit notes
* Recurring invoices
* Printing, PDF, email, fax, or mail of invoices
* Expense approval