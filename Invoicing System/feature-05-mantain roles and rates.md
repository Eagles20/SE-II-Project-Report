# Feature: Maintain Roles and Rates

**Feature ID:** 5
**Branch pattern:** `feature/5-maintain-roles-and-rates`
**Status:** Draft
**Created:** 2026-11-17  
**Input:** Maintain standard roles and hourly rates, with different rates for each client.

**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md); [Feature 4 — Maintain Customers](feature-4-maintain-customers.md)

---

## User Stories

### US-5.1: Maintain standard roles

**As an** accounting clerk  
**I want** a list of standard roles with standard hourly rates  
**So that** new projects start with sensible rates.  
**Priority:** P1  
**Independent test:** Add a standard role and verify it is stored active.  
**Acceptance Scenarios:** see ### US-5.1 under Gherkin AC

### US-5.2: Set customer rates

**As a** clerk  
**I want to** set a different rate for a role for one client  
**So that** each client is billed at the rate they agreed.  
**Priority:** P1  
**Independent test:** Set a customer rate and verify the effective rate for that customer and for another.  
**Acceptance Scenarios:** see ### US-5.2 under Gherkin AC

### US-5.3: Create a role as project manager

**As a** project manager  
**I want to** create a new role when a project needs one  
**So that** the project can be staffed with the right kind of work.  
**Priority:** P1  
**Independent test:** Create a role as project manager and verify rates cannot be changed.  
**Acceptance Scenarios:** see ### US-5.3 under Gherkin AC

### US-5.4: View roles and rates

**As a** staff member  
**I want to** view roles and rates I am allowed to see  
**So that** I know which roles exist.  
**Priority:** P1  
**Independent test:** Open the roles list as a USER and verify customer rates are hidden.  
**Acceptance Scenarios:** see ### US-5.4 under Gherkin AC

---

## Functional Requirements

- **FR-001:** The system MUST require a unique role name (case-insensitive).
- **FR-002:** Each role MUST have a standard hourly rate greater than zero with two decimals.
- **FR-003:** Each role MUST have status ACTIVE or INACTIVE; roles are never deleted.
- **FR-004:** OWNER_ADMIN, ACCOUNTING_CLERK, and PROJECT_MANAGER MAY create a role.
- **FR-005:** Only OWNER_ADMIN and ACCOUNTING_CLERK MAY change a standard rate, rename a role, or deactivate a role.
- **FR-006:** OWNER_ADMIN and ACCOUNTING_CLERK MAY set a customer rate for a role (rate for that client only).
- **FR-007:** Rate inheritance order MUST be: project role rate if set, else customer rate, else standard rate.
- **FR-008:** The system MUST provide a method that returns the rate a role would get on a given customer.
- **FR-009:** A change to a standard or customer rate MUST NOT change project role rates already saved.
- **FR-010:** An INACTIVE role MUST NOT be added to a project.
- **FR-011:** USER MAY NOT see customer rates; PROJECT_MANAGER MAY see rates of roles on their own projects.

---

## Assumptions

- All rates are hourly in USD.
- A role created by a project manager starts ACTIVE with the rate they enter; the clerk can correct it later.
- "Project Manager" costs 150 at client C1 and C2 and 200 at client C3.

---

## Edge Cases

- Duplicate role name -> `ValidationException`.
- Rate 0 or negative -> `ValidationException`.
- Customer rate set twice for the same role and customer -> the second call updates the first.
- Project manager tries to change a standard rate -> `NotAuthorizedException`.

---

## Success Criteria

- **SC-001:** Every Gherkin scenario has at least one JUnit test before merge.
- **SC-002:** getEffectiveRate(roleId, customerId) returns the customer rate when one exists, otherwise the standard rate.
- **SC-003:** Changing a rate leaves saved project role rates unchanged.
- **SC-004:** A project manager can create but not re-price a role.

---

## Key Entities

- **Role** — a kind of work (Programmer, Analyst, Project Manager) with a standard rate.
- **CustomerRate** — a rate for one role at one customer.

---

## Initial Data Model

### Role

- id: String — Primary key
- name: String — Unique, required
- std_rate: Decimal — Required, > 0
- status: Enum — One of ACTIVE | INACTIVE, required

### Customer Rate

- id: String — Primary key
- customer_id: Customer reference — Required
- role_id: Role reference — Required
- rate: Decimal — Required, > 0

Unique: (customer_id, role_id`).

---

## Gherkin AC

### US-5.1 — Maintain standard roles

#### Scenario: Clerk adds a role

- **Given** an ACCOUNTING_CLERK is logged in
- **When** the clerk saves role "Programmer" with standard rate 100.00
- **Then** the role is stored as ACTIVE

#### Scenario: Invalid rate

- **Given** a clerk is logged in
- **When** the clerk saves a role with rate 0
- **Then** the system throws `ValidationException`

### US-5.2 — Set customer rates

#### Scenario: Customer rate wins

- **Given** role "Project Manager" has standard rate 150.00 and customer C3 has a rate of 200.00 for it
- **When** the effective rate for C3 is requested
- **Then** it is 200.00

#### Scenario: Fallback to standard

- **Given** customer C1 has no rate for "Project Manager"
- **When** the effective rate for C1 is requested
- **Then** it is 150.00

#### Scenario: Rate change does not touch projects

- **Given** a project role was saved at 150.00
- **When** the standard rate changes to 160.00
- **Then** the project role rate stays 150.00

### US-5.3 — Create a role as project manager

#### Scenario: Create but not re-price

- **Given** a PROJECT_MANAGER is logged in
- **When** the manager creates role "Tester" with rate 80.00
- **Then** the role is stored
- **And** changing the rate of "Programmer" throws `NotAuthorizedException`

### US-5.4 — View roles and rates

#### Scenario: User cannot see customer rates

- **Given** a USER is logged in
- **When** the user asks for customer rates
- **Then** the system throws `NotAuthorizedException`

---

## Data Ownership

- Roles and rates are company data. Owner and clerks maintain rates; project managers may only add roles.
- Customer rates belong to one customer and are confidential to owner and clerks.

---

## API Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `RoleService` | `addRole(dto)` | required | OWNER_ADMIN, ACCOUNTING_CLERK, PROJECT_MANAGER | |
| `RoleService` | `updateRole(id, dto)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Does not touch project role rates. |
| `RoleService` | `deactivateRole(id)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | |
| `RoleService` | `setCustomerRate(customerId, roleId, rate)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Insert or update. |
| `RoleService` | `getEffectiveRate(roleId, customerId)` | required | not USER | Customer rate, else standard. |
| `RoleService` | `listRoles(status)` | required | any | `USER` gets names only. |

---

## Screen Requirements

- `RoleListPanel`: table (name, standard rate, status), Add / Edit / Deactivate buttons by access level.
- `CustomerRatesPanel` (tab on the customer screen, owner and clerk only): table of roles with standard rate and this customer's rate, editable.

---

## Definition of Done

- [ ] Domain, services, and Swing UI implemented per this spec
- [ ] **Success Criteria (SC-00N)** met
- [ ] All Gherkin scenarios have passing tests (`mvn test`)
- [ ] Data model and service reference docs updated if changed

---

## Out of Scope

* Rate history or effective dates
* Other currencies
* Project-level rate changes 
* Deleting roles