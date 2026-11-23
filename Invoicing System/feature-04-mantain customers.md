# Feature: Maintain Customers

**Feature ID:** 4
**Branch pattern:** `feature/4-maintain-customers`
**Status:** Draft
**Created:** 2026-11-17  
**Input:** Add, update, and deactivate client companies (name, address, office, main contact, sponsor, account number, invoice terms).
**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md)

---

## User Stories

### US-4.1: Add a customer

**As an** accounting clerk  
**I want to** add a client company  
**So that** projects and invoices can be made for it.  
**Priority:** P1  
**Independent test:** Add a customer and verify it is stored active with a unique account number.  
**Acceptance Scenarios:** see ### US-4.1 under Gherkin AC

### US-4.2: Update a customer

**As a** clerk  
**I want to** update client details and invoice terms  
**So that** invoices use the right client details and terms.  
**Priority:** P2  
**Independent test:** Change invoice terms from 30 to 15 days and verify the change is saved.  
**Acceptance Scenarios:** see ### US-4.2 under Gherkin AC

### US-4.3: Deactivate a customer

**As a** clerk  
**I want to** deactivate a client we no longer work with  
**So that** we do not start new work for a client we no longer serve.  
**Priority:** P1  
**Independent test:** Deactivate a customer with and without open projects and verify the results.  
**Acceptance Scenarios:** see ### US-4.3 under Gherkin AC

### US-4.4: Search and view customers

**As a** staff member  
**I want to** search and view clients  
**So that** I can find the right client quickly.  
**Priority:** P2  
**Independent test:** Search customers by name and verify the matches are listed.  
**Acceptance Scenarios:** see ### US-4.4 under Gherkin AC

---

## Functional Requirements

- **FR-001:** The system MUST require customer name, address, account number, and invoice terms.
- **FR-002:** Account number MUST be unique across customers.
- **FR-003:** The system MUST store office (office or location name), main contact (name, phone, email) as optional fields.
- **FR-004:** The system MUST validate email format when given.
- **FR-005:** Invoice terms MUST be NET_15 or NET_30 (payment due 15 or 30 days after invoice date).
- **FR-006:** Each customer MUST have status ACTIVE or INACTIVE.
- **FR-007:** The system MUST NOT delete a customer; it MUST deactivate instead.
- **FR-008:** The system MUST NOT allow a new project for an INACTIVE customer.
- **FR-009:** The system MUST NOT deactivate a customer that still has an ACTIVE or ON_HOLD project.
- **FR-010:** OWNER_ADMIN and ACCOUNTING_CLERK MAY add, update, and deactivate customers; all other levels MAY view.

---

## Assumptions

- "Sponsor" and "sponsor contacts" belong to each project, The customer record keeps only the main contact.
- The account number is our internal number for the client company and does not change.
- Rates for the client

---

## Edge Cases

- Duplicate account number -> `ValidationException`.
- Terms other than 15 or 30 days -> `ValidationException`.
- Terms changed later -> applies to invoices issued after the change.
- Deactivate with open projects -> `ValidationException`.

---

## Success Criteria

- **SC-001:** Every Gherkin scenario has at least one JUnit test before merge.
- **SC-002:** A clerk can add, update, and deactivate customers.
- **SC-003:** A customer with open projects cannot be deactivated.
- **SC-004:** Inactive customers get no new projects.

---

## Key Entities

- **Customer** — a client company that is billed for project work.

---

## Initial Data Model

### Customer

- id: String — Primary key
- account_number: String — Unique, required
- name: String — Required
- address: String — Required
- office: String — Optional
- main_contact_name: String — Optional
- main_contact_phone: String — Optional
- main_contact_email: String — Optional
- invoice_terms: Enum — One of `NET_15` | `NET_30`, required
- status: Enum — One of `ACTIVE` | `INACTIVE`, required

---

## Gherkin AC

### US-4.1 — Add a customer

#### Scenario: Clerk adds a customer

- **Given** an ACCOUNTING_CLERK is logged in
- **When** the clerk saves a customer with name, address, account number "C1", and terms NET_30
- **Then** the customer is stored as ACTIVE

#### Scenario: Duplicate account number

- **Given** account number "C1" exists
- **When** a clerk adds another customer with "C1"
- **Then** the system throws `ValidationException`

### US-4.2 — Update a customer

#### Scenario: Change invoice terms

- **Given** a customer on NET_30 has an issued invoice
- **When** the clerk changes the terms to NET_15
- **Then** the new terms are saved
- **And** the issued invoice keeps its original due date

#### Scenario: Terms other than 15 or 30 days

- **Given** a clerk is logged in
- **When** the clerk saves terms of 45 days
- **Then** the system throws `ValidationException`

### US-4.3 — Deactivate a customer

#### Scenario: Open project blocks deactivation

- **Given** a customer has an ACTIVE project
- **When** the clerk deactivates the customer
- **Then** the system throws `ValidationException`

### US-4.4 — Search and view customers

#### Scenario: User cannot change customers

- **Given** a USER is logged in
- **When** the user saves a customer
- **Then** the system throws `NotAuthorizedException`

---

## Data Ownership

- Customer records are company data managed by owner and clerks.
- Invoices keep their own copy of name and address at issue time.

---

## API Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `CustomerService` | `addCustomer(dto)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | |
| `CustomerService` | `updateCustomer(id, dto)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | |
| `CustomerService` | `deactivateCustomer(id)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Blocked by open projects. |
| `CustomerService` | `findCustomers(searchText, status)` | required | any | Returns `CustomerView` list. |

---

## Screen Requirements

- `CustomerListPanel`: search, status filter, table (account number, name, office, main contact, terms, status), Add / Edit / Deactivate buttons for owner and clerk.
- `CustomerDialog`: all fields, with a terms drop-down (15 days / 30 days).

---

## Definition of Done

- [ ] Domain, services, and Swing UI implemented per this spec
- [ ] **Success Criteria (SC-00N)** met
- [ ] All Gherkin scenarios have passing tests (`mvn test`)
- [ ] Data model and service reference docs updated if changed

---

## Out of Scope

* Customer-specific rates 
* Project sponsor details 
* Several addresses or contacts per customer
* Credit limits and collections