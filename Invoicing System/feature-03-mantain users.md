# Feature: Maintain Users

**Feature ID:** 3
**Branch pattern:** `feature/3-maintain-users`
**Status:** Draft
**Created:** 2026-11-17  
**Input:** Add, update, and deactivate the people who work on projects and log in to the system.
**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md)

---

## User Stories

### US-3.1: Add a person

**As an** accounting clerk  
**I want to** add a new person (employee with a login)  
**So that** they can enter time.  
**Priority:** P1  
**Independent test:** Add a USER as a clerk and verify the employee and the login exist.  
**Acceptance Scenarios:** see ### US-3.1 under Gherkin AC

### US-3.2: Update a person

**As a** clerk or owner  
**I want to** update a person's name, title, or email  
**So that** employee details stay correct.  
**Priority:** P1  
**Independent test:** Change an employee's title and verify it is saved.  
**Acceptance Scenarios:** see ### US-3.2 under Gherkin AC

### US-3.3: Deactivate a person

**As the** owner  
**I want to** deactivate someone who leaves  
**So that** they cannot log in.  
**Priority:** P1  
**Independent test:** Deactivate an employee and verify the login is rejected.  
**Acceptance Scenarios:** see ### US-3.3 under Gherkin AC

### US-3.4: Search and view people

**As a** staff member  
**I want to** search and view people  
**So that** I can find the right person quickly.  
**Priority:** P2  
**Independent test:** Search by name as owner; as a USER verify only the own record shows.  
**Acceptance Scenarios:** see ### US-3.4 under Gherkin AC

---

## Functional Requirements

- **FR-001:** The system MUST require name and email for each employee; title is optional.
- **FR-002:** The system MUST keep email unique.
- **FR-003:** Each employee MUST have a status of ACTIVE or INACTIVE.
- **FR-004:** The system MUST NOT delete an employee; it MUST deactivate instead.
- **FR-005:** The system MUST let OWNER_ADMIN and ACCOUNTING_CLERK add and update employees and create their login account (username, password, access level).
- **FR-006:** An ACCOUNTING_CLERK MAY create only USER and PROJECT_MANAGER accounts. Only OWNER_ADMIN MAY create or change OWNER_ADMIN and ACCOUNTING_CLERK accounts.
- **FR-007:** Only OWNER_ADMIN MAY deactivate an employee or change an access level.
- **FR-008:** An INACTIVE employee MUST NOT log in or be newly assigned to a project role.
- **FR-009:** The system MUST NOT deactivate the last active OWNER_ADMIN.
- **FR-010:** Deactivating an employee MUST NOT change their existing time entries.
- **FR-011:** Any logged-in user MAY view employees (a USER sees only themselves).

---

## Assumptions

- "User" means any person who enters time. One person = one employee record = at most one login.
- A person's project roles (Programmer, Analyst...) are assigned per project.
- Passwords are set by staff at creation; no reset flow.

---

## Edge Cases

- Duplicate email -> `ValidationException`.
- Clerk tries to create an `OWNER_ADMIN` -> `NotAuthorizedException`.
- Deactivate someone with `PENDING` time -> allowed; time stays and can still be reviewed.
- Deactivate the last active owner -> `ValidationException`.

---

## Success Criteria

- **SC-001:** Every Gherkin scenario has at least one JUnit test before merge.
- **SC-002:** Clerk can add a `USER`; clerk cannot add an `OWNER_ADMIN`.
- **SC-003:** Inactive employees cannot log in.
- **SC-004:** The last active owner cannot be deactivated.

---

## Key Entities

- **Employee** — a person who works for the company and can be timed.
- **User** — that person's login account.

---

## Initial Data Model

### Employee

- id: String — Primary key
- name: String — Required
- title: String — Optional
- email: String — Unique, required
- status: Enum — One of `ACTIVE` | `INACTIVE`, required

`users.employee_id` is an FK to `employees.id`.

---

## Gherkin AC

### US-3.1 — Add a person

#### Scenario: Clerk adds a user

- **Given** an ACCOUNTING_CLERK is logged in
- **When** the clerk saves a new employee with a unique email and a `USER` login
- **Then** the employee is stored as ACTIVE
- **And** the login account exists

#### Scenario: Clerk cannot create an owner

- **Given** an ACCOUNTING_CLERK is logged in
- **When** the clerk creates a login with level OWNER_ADMIN
- **Then** the system throws NotAuthorizedException

#### Scenario: Duplicate email

- **Given** "a@x.com" belongs to an employee
- **When** another employee is saved with "a@x.com"
- **Then** the system throws ValidationException

### US-3.2 — Update a person

#### Scenario: Clerk updates a title

- **Given** an employee exists and an ACCOUNTING_CLERK is logged in
- **When** the clerk changes the employee's title to "Senior Analyst"
- **Then** the new title is saved

#### Scenario: User cannot update others

- **Given** a USER is logged in
- **When** the user changes another employee's email
- **Then** the system throws NotAuthorizedException

### US-3.3 — Deactivate a person

#### Scenario: Owner deactivates

- **Given** an active employee exists
- **When** the owner deactivates the employee
- **Then** the status is INACTIVE
- **And** the employee can no longer log in

#### Scenario: Last owner

- **Given** only one active OWNER_ADMIN exists
- **When** that owner is deactivated
- **Then** the system throws ValidationException

### US-3.4 — Search and view people

#### Scenario: User sees only self

- **Given** a USER is logged in
- **When** the user opens the people list
- **Then** only that user's own record is shown

---

## Data Ownership

- Employee records are company data managed by owner and clerks.
- A `USER` may see only their own record.

---

## API Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `EmployeeService` | `addEmployee(dto, username, password, level)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Clerk limited to USER / PROJECT_MANAGER. |
| `EmployeeService` | `updateEmployee(id, dto)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | |
| `EmployeeService` | `changeAccessLevel(id, level)` | required | OWNER_ADMIN | |
| `EmployeeService` | `deactivateEmployee(id)` | required | OWNER_ADMIN | |
| `EmployeeService` | `findEmployees(searchText, status)` | required | any | `USER` gets own record only. |

---

## Screen Requirements

- `EmployeeListPanel`: search, status filter, table (name, title, email, access level, status), Add / Edit / Deactivate buttons shown by access level.
- `EmployeeDialog`: name, title, email, username, password, access level drop-down (limited by who is logged in).

---

## Definition of Done

- [ ] Domain, services, and Swing UI implemented per this spec
- [ ] **Success Criteria (SC-00N)** met
- [ ] All Gherkin scenarios have passing tests (`mvn test`)
- [ ] Data model and service reference docs updated if changed

---

## Out of Scope

* Payroll or pay rates 
* Password reset and MFA
* Deleting employees
* Assigning project roles.