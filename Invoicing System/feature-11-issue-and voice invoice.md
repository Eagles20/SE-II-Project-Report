# Feature: Issue and Void Invoice

**Feature ID:** 11
**Branch pattern:** `feature/11-issue-and-void-invoice`
**Status:** Draft
**Created:** 2026-11-22
**Input:** Notes: invoice header has To (company name and address), Invoice Number, Invoice Date, Invoice Term (15/30 days), Invoice Due Date, Project Name, Project Sponsor, and "Remit To: Check Address / Wire Number".
**Depends on:** [Feature 2 — Maintain Company](feature-2-maintain-company.md); [Feature 4 — Maintain Customers](feature-4-maintain-customers.md); [Feature 6 — Maintain Projects and Budget Approval](feature-6-maintain-projects.md); [Feature 10 — Create Invoice](feature-10-create-invoice.md)

---

## User Stories

### US-11.1: Issue an invoice

**As an** accounting clerk  
**I want to** issue a draft invoice  
**So that** it gets a number and dates and is final.  
**Priority:** P1  
**Independent test:** Issue a draft and verify number, invoice date, and due date.  
**Acceptance Scenarios:** see ### US-11.1 under Gherkin AC

### US-11.2: Show the template details on the invoice

**As a** clerk  
**I want** the issued invoice to show the client, project, sponsor, terms, due date, and where to send payment, like our template  
**So that** the client sees all the information on our invoice template.  
**Priority:** P1  
**Independent test:** Open an issued invoice and verify all header fields of the template.  
**Acceptance Scenarios:** see ### US-11.2 under Gherkin AC

### US-11.3: Void an invoice

**As a** clerk or owner  
**I want to** void an issued invoice with a reason  
**So that** the time can be billed correctly again.  
**Priority:** P1  
**Independent test:** Void an invoice with and without a reason and verify both results.  
**Acceptance Scenarios:** see ### US-11.3 under Gherkin AC

### US-11.4: View issued invoices

**As a** project manager  
**I want to** view issued invoices of my projects  
**So that** I can check the final invoices of my projects.  
**Priority:** P2  
**Independent test:** View an issued invoice as project manager and verify issuing is rejected.  
**Acceptance Scenarios:** see ### US-11.4 under Gherkin AC

---

## Functional Requirements

- **FR-001:** The system MUST issue only `DRAFT` invoices.
- **FR-002:** The system MUST give each issued invoice a unique, sequential number (for example `INV-000001`).
- **FR-003:** The system MUST set invoice date to the issue date and due date to invoice date plus 15 days (`NET_15`) or 30 days (`NET_30`).
- **FR-004:** The system MUST save a copy on the invoice of: our company name, address, and remit-to text; the customer name and address; the project number, project name, and sponsor name.
- **FR-005:** The system MUST NOT issue an invoice when the company profile has no remit-to text (Feature 2).
- **FR-006:** The system MUST NOT issue a draft with no lines.
- **FR-007:** The system MUST NOT allow any change to an `ISSUED` invoice, its lines, or its expenses.
- **FR-008:** Time on an issued invoice MUST stay linked and locked.
- **FR-009:** `OWNER_ADMIN` and `ACCOUNTING_CLERK` MAY issue and void invoices.
- **FR-010:** The system MUST void only `ISSUED` invoices and MUST require a reason.
- **FR-011:** Voiding MUST unlink the time (it returns to `APPROVED`, unbilled) and keep the voided invoice and its number for the record.
- **FR-012:** The system MUST NOT reuse an invoice number and MUST NOT delete issued or voided invoices.
- **FR-013:** Two people issuing at the same moment MUST still get different numbers.

---

## Assumptions

- Void replaces credit notes in this version. A voided invoice cannot be reissued; the clerk makes a new draft from the freed time.
- Payments received are not tracked in this version.
- The layout of the printed invoice is shown on screen only; print and PDF are later.

---

## Edge Cases

- Company has no remit-to text -> `ValidationException`.
- Issue a draft with no lines -> `ValidationException`.
- Void without a reason -> `ValidationException`.
- Void a `DRAFT` or already `VOID` invoice -> `ValidationException`. Drafts are discarded instead (Feature 10).
- Customer terms change after issue: the invoice keeps its own terms and due date.

---

## Success Criteria

- **SC-001:** Every Gherkin scenario has at least one JUnit test before merge.
- **SC-002:** Issued invoices have unique sequential numbers and cannot be edited.
- **SC-003:** Due date is 15 or 30 days after the invoice date, by customer terms.
- **SC-004:** An issued invoice shows every header field of the notes' layout.
- **SC-005:** Voiding frees time for a new invoice and keeps the voided record.

---

## Key Entities

- **Invoice** — the final bill with number, dates, and saved copies of names and addresses.
- **InvoiceItem** and **InvoiceExpense** — read-only after issue.
- **ProjectTime** — approved time linked to the invoice; freed on void.

---

## Initial Data Model

### Invoice (columns filled by this feature)

- number: String — Unique, set on issue
- invoice_date: Date — Set on issue
- due_date: Date — Set on issue
- company_snapshot: String — Our name, address, remit-to text
- customer_snapshot: String — Customer name and address
- project_snapshot: String — Project number, name, sponsor name
- void_reason: String — Required when `VOID`
- voided_at: Date — Set on void
- voided_by: User reference — Set on void

### Invoice Number Seq

- last_number: Integer — Incremented in the same transaction as issue

---

## Gherkin AC

### US-11.1 — Issue an invoice

#### Scenario: Issue a draft

- **Given** a `DRAFT` invoice with lines for a customer on `NET_30`
- **When** the clerk issues it on 2026-12-16
- **Then** the status is `ISSUED` with a unique number
- **And** the invoice date is 2026-12-16 and the due date is 2027-01-15

#### Scenario: 15-day terms

- **Given** a draft for a customer on `NET_15`
- **When** the clerk issues it on 2026-12-16
- **Then** the due date is 2026-12-31

#### Scenario: Missing remit-to

- **Given** the company profile has no remit-to text
- **When** the clerk issues a draft
- **Then** the system throws `ValidationException`

### US-11.2 — Show the template details on the invoice

#### Scenario: Invoice shows the template fields

- **Given** an invoice was issued
- **When** the clerk opens it
- **Then** it shows: To (customer name and address), invoice number, invoice date, invoice term, due date, project name, project sponsor, and remit to

#### Scenario: Edit after issue

- **Given** an invoice is `ISSUED`
- **When** the clerk adds an expense
- **Then** the system throws `ValidationException`

### US-11.3 — Void an invoice

#### Scenario: Void with a reason

- **Given** an invoice is `ISSUED`
- **When** the clerk voids it with reason "Wrong rate"
- **Then** the status is `VOID`
- **And** its time is `APPROVED` and unlinked again

#### Scenario: Void without a reason

- **Given** an invoice is `ISSUED`
- **When** the clerk voids it with no reason
- **Then** the system throws `ValidationException`

### US-11.4 — View issued invoices

#### Scenario: Project manager views own project's invoice

- **Given** a `PROJECT_MANAGER` manages project P-001
- **When** the manager opens an issued invoice of P-001
- **Then** the invoice is shown read-only

#### Scenario: Project manager cannot issue

- **Given** a `PROJECT_MANAGER` is logged in
- **When** the manager issues an invoice
- **Then** the system throws `NotAuthorizedException`

---

## Data Ownership

- Issued and voided invoices are permanent company financial records.
- Only owner and clerks issue or void; nobody deletes.

---

## API Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `InvoiceService` | `issueInvoice(invoiceId)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Number, dates, saved copies. |
| `InvoiceService` | `voidInvoice(invoiceId, reason)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Frees time. |
| `InvoiceService` | `getInvoice(invoiceId)` | required | OWNER_ADMIN, ACCOUNTING_CLERK, PROJECT_MANAGER (own) | Shared with Feature 10. |

---

## Screen Requirements

- `InvoiceDetailPanel`: Issue button on drafts; Void button on issued invoices; shows the notes' layout: To (name, address), Invoice Number, Invoice Date, Invoice Term, Invoice Due Date, Project Name, Project Sponsor, Remit To, Services table, Expenses table, total, and status.
- `VoidInvoiceDialog`: required reason text area; Confirm and Cancel.

---

## Definition of Done

* [ ] Domain, services, and Swing UI implemented per this spec
* [ ] **Success Criteria (SC-00N)** met
* [ ] All Gherkin scenarios have passing tests (`mvn test`)
* [ ] Data model and service reference docs updated if changed

---

## Out of Scope

* Payments, receipts, aging reports
* Credit notes and partial voids
* Printing, PDF, email, fax, or mail
* Reissuing a voided invoice