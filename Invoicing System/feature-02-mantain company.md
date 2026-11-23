# Feature: Maintain Company

**Feature ID:** 2
**Branch pattern:** `feature/2-maintain-company`
**Status:** Draft
**Created:** 2026-11-17  
**Input:** Maintain the company's own profile (name, address, website, phone, email, remit-to) that prints on invoices.
**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md)

---

## User Stories

### US-2.1: Set up the company profile

**As the** owner  
**I want to** set up our own company profile  
**So that** invoices show the right company details.  
**Priority:** P1  
**Independent test:** Save a company profile and verify it is stored once.  
**Acceptance Scenarios:** see ### US-2.1 under Gherkin AC

### US-2.2: Update the company profile

**As the** owner  
**I want to** change the profile (for example a new remit-to address)  
**So that** invoices show current payment instructions.  
**Priority:** P2  
**Independent test:** Change the remit-to text as owner and verify it is saved; try as clerk and verify it is rejected.  
**Acceptance Scenarios:** see ### US-2.2 under Gherkin AC

### US-2.3: View the company profile

**As a** staff member  
**I want to** view the company profile  
**So that** I know which company details appear on invoices.  
**Priority:** P2  
**Independent test:** Open the company screen as a USER and verify it is read-only.  
**Acceptance Scenarios:** see ### US-2.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** The system MUST keep exactly one company profile.
- **FR-002:** The system MUST require name and address.
- **FR-003:** The system MUST store website URL, phone, and email as optional fields.
- **FR-004:** The system MUST require remit to payment instructions (check address and/or wire number) before any invoice is issued.
- **FR-005:** The system MUST validate email and URL format when given.
- **FR-006:** Only OWNER_ADMIN MAY create or change the profile.
- **FR-007:** Any logged-in user MAY view the profile.
- **FR-008:** The system MUST NOT delete the profile.

---

## Assumptions

- The system serves one consulting company.
- Bank info on the whiteboard is the Remit To block on the invoice: check mailing address, wire number, or both, as free text.
- Changes affect invoices issued later; issued invoices keep their own copy.

---

## Edge Cases

- Second create when a profile exists -> `ValidationException`.
- Blank name or address -> `ValidationException`.
- Invalid email or URL -> `ValidationException`.
- Profile saved without remit-to text: allowed, but issuing an invoice is then blocked.

---

## Success Criteria

- **SC-001:** Every Gherkin scenario has at least one JUnit test before merge.
- **SC-002:** The owner can create and update the profile.
- **SC-003:** Only one company row can exist.
- **SC-004:** Other access levels can view but not change it.

---

## Key Entities

- **Company** — our own consulting business, printed on every invoice.

---

## Initial Data Model

### Company

- id: String — Primary key
- name: String — Required
- address: String — Required
- website_url: String — Optional
- phone: String — Optional
- email: String — Optional
- remit_to: String — Optional here, required to issue invoices (check address / wire number)

---

## Gherkin AC

### US-2.1 — Set up the company profile

#### Scenario: Owner creates the profile

- **Given** no profile exists and the owner is logged in
- **When** the owner saves a name, address, and remit-to text
- **Then** the profile is stored

#### Scenario: Missing address

- **Given** the owner is logged in
- **When** the owner saves a profile with no address
- **Then** the system throws ValidationException

### US-2.2 — Update the company profile

#### Scenario: Clerk cannot update

- **Given** an ACCOUNTING_CLERK is logged in
- **When** the clerk changes the company phone
- **Then** the system throws NotAuthorizedException

### US-2.3 — View the company profile

#### Scenario: Any user views

- **Given** a USER is logged in and a profile exists
- **When** the user opens the company screen
- **Then** the profile is shown read-only

---

## Data Ownership

- The profile is company data owned by the business; only OWNER_ADMIN changes it.

---

## API Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `CompanyService` | `saveCompany(dto)` | required | OWNER_ADMIN | Creates or updates the single profile. |
| `CompanyService` | `getCompany()` | required | any | Returns `CompanyView`. |

---

## Screen Requirements

- `CompanyPanel`: fields for name, address, website, phone, email, remit-to; Save button for the owner; read-only for everyone else.

---

## Definition of Done

- [ ] Domain, service, and Swing UI implemented per this spec
- [ ] **Success Criteria (SC-00N)** met
- [ ] All Gherkin scenarios have passing tests (`mvn test`)
- [ ] Data model reference updated if schema changed

---

## Out of Scope

* Multiple companies or branches
* Logo upload
* Tax registration numbers