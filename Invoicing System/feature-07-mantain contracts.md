# Feature: Maintain Contracts

**Feature ID:** 7
**Branch pattern:** `feature/7-maintain-contracts`
**Status:** Draft
**Created:** 2026-11-18  
**Input:** Create and maintain contracts with clients and link them to projects.
**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md); [Feature 4 — Maintain Customers](feature-4-maintain-customers.md); [Feature 6 — Maintain Projects and Budget Approval](feature-6-maintain-projects.md)

---

## User Stories

### US-7.1: Create a contract

**As an** accounting clerk  
**I want to** record a contract with a client  
**So that** we know the agreed terms for the work.  
**Priority:** P1  
**Independent test:** Create a contract and verify it is stored as draft.  
**Acceptance Scenarios:** see ### US-7.1 under Gherkin AC

### US-7.2: Link projects to a contract

**As a** clerk  
**I want to** link a contract to the projects it covers  
**So that** each project is tied to its agreement.  
**Priority:** P1  
**Independent test:** Link a project to a contract of the same customer and of another customer; verify both results.  
**Acceptance Scenarios:** see ### US-7.2 under Gherkin AC

### US-7.3: End a contract

**As a** clerk  
**I want to** end a contract when it expires or is cancelled  
**So that** expired or cancelled agreements are clearly closed.  
**Priority:** P1  
**Independent test:** End a contract and verify linked projects are unchanged.  
**Acceptance Scenarios:** see ### US-7.3 under Gherkin AC

### US-7.4: View contracts

**As a** project manager  
**I want to** view the contract of my project  
**So that** I know what was agreed with the client.  
**Priority:** P1  
**Independent test:** Open contracts as a USER and verify access is denied.  
**Acceptance Scenarios:** see ### US-7.4 under Gherkin AC

---

## Functional Requirements

- **FR-001:** The system MUST require contract number (unique), customer, start date, and a short description of the agreed terms.
- **FR-002:** System MAY store an end date; when given it MUST NOT be before the start date.
- **FR-003:** Contract status MUST be DRAFT, ACTIVE, or ENDED. New contracts start DRAFT.
- **FR-004:** A project MAY be linked to one contract of the same customer; a contract MAY cover many projects.
- **FR-005:** The system MUST NOT link a project to a contract of a different customer.
- **FR-006:** The system MUST NOT link a project to an ENDED contract.
- **FR-007:** OWNER_ADMIN and ACCOUNTING_CLERK MAY create, update, activate, end, and link contracts.
- **FR-008:** PROJECT_MANAGER MAY view contracts of projects they manage. USER has no access.
- **FR-009:** Ending a contract MUST NOT change existing projects, time, or invoices.
- **FR-010:** The system MUST NOT delete contracts.

---

## Assumptions

- creates contracts. keeps contracts simple: a record with terms text and optional file reference. 
- A contract does not block time entry or invoicing in this version; it is a record for reference.
- Open question: if contracts should enforce dates or rates, that is a later feature.

---

## Edge Cases

- Duplicate contract number -> `ValidationException`.
- End date before start date -> `ValidationException`.
- Link project of customer C2 to a contract of C1 -> `ValidationException`.
- Activate a contract with a blank description -> `ValidationException`.

---

## Success Criteria

- **SC-001:** Every Gherkin scenario has at least one JUnit test before merge.
- **SC-002:** A clerk can create, activate, link, and end a contract.
- **SC-003:** A project is never linked to another customer's contract.
- **SC-004:** Users cannot see contracts.

---

## Key Entities

- **Contract** — the written agreement with a client.
- **Project** — may point to its contract.

---

## Initial Data Model

### Contract

- id: String — Primary key
- number: String — Unique, required
- customer_id: Customer reference — Required
- start_date: Date — Required
- end_date: Date — Optional
- terms: String — Required text
- document_ref: String — Optional (file name or location of the signed copy)
- status: Enum — One of `DRAFT` | `ACTIVE` | `ENDED`, required

`projects.contract_id` is a nullable FK to `contracts.id`.

---

## Gherkin AC

### US-7.1 — Create a contract

#### Scenario: Clerk creates a contract

- **Given** an ACCOUNTING_CLERK is logged in and customer C1 exists
- **When** the clerk saves contract "K-100" with start date and terms
- **Then** the contract is stored as DRAFT

#### Scenario: Duplicate number

- **Given** contract "K-100" exists
- **When** a clerk saves another contract "K-100"
- **Then** the system throws `ValidationException`

### US-7.2 — Link projects to a contract

#### Scenario: Link to the same customer

- **Given** contract K-100 and project P-001 both belong to C1
- **When** the clerk links P-001 to K-100
- **Then** the project shows contract K-100

#### Scenario: Wrong customer

- **Given** contract K-100 belongs to C1 and project P-009 belongs to C2
- **When** the clerk links P-009 to K-100
- **Then** the system throws `ValidationException`

### US-7.3 — End a contract

#### Scenario: End a contract

- **Given** contract K-100 is ACTIVE
- **When** the clerk ends it
- **Then** its status is ENDED
- **And** linked projects are unchanged

### US-7.4 — View contracts

#### Scenario: User denied

- **Given** a USER is logged in
- **When** the user opens contracts
- **Then** the system throws `NotAuthorizedException`

---

## Data Ownership

- Contracts are confidential company records managed by owner and clerks.
- A contract belongs to one customer.

---

## API Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `ContractService` | `createContract(dto)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Starts `DRAFT`. |
| `ContractService` | `updateContract(id, dto)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | |
| `ContractService` | `changeStatus(id, status)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | `DRAFT` -> `ACTIVE` -> `ENDED`. |
| `ContractService` | `linkProject(contractId, projectId)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Same customer only. |
| `ContractService` | `findContracts(customerId, status)` | required | OWNER_ADMIN, ACCOUNTING_CLERK, PROJECT_MANAGER | Manager sees own projects' contracts. |

---

## Screen Requirements

- `ContractListPanel`: filters (customer, status), table (number, customer, dates, status), Add / Edit / Activate / End buttons.
- `ContractDialog`: customer, number, dates, terms, document reference, linked projects list.

---

## Definition of Done

- [ ] Domain, services, and Swing UI implemented per this spec
- [ ] **Success Criteria (SC-00N)** met
- [ ] All Gherkin scenarios have passing tests (`mvn test`)
- [ ] Data model and service reference docs updated if changed

---

## Out of Scope

* Storing or uploading the contract file itself
* Contract renewal reminders
* Rules that stop time or invoices by contract date or value
* Deleting contracts