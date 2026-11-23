# Feature: Maintain Projects and Budget Approval

**Feature ID:** 6
**Branch pattern:** `feature/6-maintain-projects`
**Status:** Draft
**Created:** 2026-11-18
**Input:** Create and maintain projects for clients (unique project number, sponsor, dates, budget) and approve the budget before work starts.

**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md); [Feature 3 — Maintain Users](feature-3-maintain-users.md); [Feature 4 — Maintain Customers](feature-4-maintain-customers.md)

---

## User Stories

### US-6.1: Create a project

**As an** accounting clerk  
**I want to** create a project under a client with a unique project number  
**So that** time and invoices have a home.  
**Priority:** P1  
**Independent test:** Create a project and verify it is stored as pending; repeat the number under the same customer and verify rejection.  
**Acceptance Scenarios:** see ### US-6.1 under Gherkin AC

### US-6.2: Record the project sponsor

**As a** clerk  
**I want to** record the project sponsor and sponsor contact  
**So that** the sponsor prints on the invoice.  
**Priority:** P1  
**Independent test:** Save a project without a sponsor and verify rejection; with a sponsor verify it is stored.  
**Acceptance Scenarios:** see ### US-6.2 under Gherkin AC

### US-6.3: Enter and revise the budget

**As a** clerk  
**I want to** enter a budget and later a revised budget  
**So that** we can track the cost of the project against a limit.  
**Priority:** P1  
**Independent test:** Add a revised budget and verify the original is kept.  
**Acceptance Scenarios:** see ### US-6.3 under Gherkin AC

### US-6.4: Approve the budget

**As a** project manager or owner  
**I want to** approve the budget before work starts  
**So that** work starts only on an agreed budget.  
**Priority:** P1  
**Independent test:** Approve a budget as the project manager and verify the project can become active.  
**Acceptance Scenarios:** see ### US-6.4 under Gherkin AC

### US-6.5: View projects

**As a** staff member  
**I want to** search and view projects I may see  
**So that** I can find the projects I work on or manage.  
**Priority:** P1  
**Independent test:** Open the project list as a USER and verify only assigned projects show.  
**Acceptance Scenarios:** see ### US-6.5 under Gherkin AC

---

## Functional Requirements

- **FR-001:** The system MUST require project name, customer, project number, start date, budget, and a project manager.
- **FR-002:** Project number MUST be unique within its customer (the same number may exist under another customer).
- **FR-003:** The system MUST allow only an ACTIVE customer on a new project.
- **FR-004:** The system MUST store sponsor name, sponsor phone, and sponsor email (the sponsor is a person at the client company); sponsor name is required.
- **FR-005:** Estimated end date, when given, MUST NOT be before the start date.
- **FR-006:** Budget MUST be greater than zero, two decimals. A revised budget MAY be added later; the original budget MUST be kept.
- **FR-007:** Budget status MUST be PENDING_APPROVAL or APPROVED. New budgets and any new revised budget start as PENDING_APPROVAL.
- **FR-008:** OWNER_ADMIN or the project's own PROJECT_MANAGER MAY approve the budget. Clerks MAY NOT.
- **FR-009:** Project status MUST be PENDING, ACTIVE, ON_HOLD, or CLOSED. New projects start PENDING.
- **FR-010:** A project MUST NOT become ACTIVE until its budget is APPROVED.
- **FR-011:** Time MUST NOT be entered on a project that is not ACTIVE.
- **FR-012:** A project MUST NOT be closed while it has time that is not APPROVED, or approved time not yet on an issued invoice.
- **FR-013:** The customer of a project MUST NOT change after time exists.
- **FR-014:** OWNER_ADMIN and ACCOUNTING_CLERK MAY create and update projects. A USER sees only projects they are assigned to; a PROJECT_MANAGER sees projects they manage.

---

## Assumptions

- Effective budget = revised budget if present, otherwise the original budget.
- Budget is a tracking limit, not a fixed price: invoices bill hours x rate plus expenses.
- "Cost control" is hours billed against the effective budget on the project view.
- Status flow: PENDING -> ACTIVE <-> ON_HOLD -> CLOSED; a closed project cannot reopen.
- Open question: the notes say "approve the budget and times" without naming who approves the budget. We chose owner or the project's manager.

---

## Edge Cases

- Duplicate project number under the same customer -> `ValidationException`.
- Activate with unapproved budget -> `ValidationException`.
- Revised budget on an ACTIVE project: project stays ACTIVE, new budget waits for approval, time entry continues.
- Hours billed above the effective budget -> allowed; project view shows "over budget".

---

## Success Criteria

- **SC-001:** Every Gherkin scenario has at least one JUnit test before merge.
- **SC-002:** Project numbers are unique per customer only.
- **SC-003:** A project cannot become ACTIVE before budget approval.
- **SC-004:** Original budget stays visible after a revision.
- **SC-005:** A project cannot be closed while unbilled time exists.

---

## Key Entities

- **Project** — billable work for one customer, with sponsor, budget, and project manager.
- **Customer** — owner of the project.

---

## Initial Data Model

### Project

- id: String — Primary key
- customer_id: Customer reference — Required
- number: String — Required; unique with `customer_id`
- name: String — Required
- sponsor_name: String — Required
- sponsor_phone: String — Optional
- sponsor_email: String — Optional
- manager_employee_id: Employee reference — Required (access level `PROJECT_MANAGER`)
- start_date: Date — Required
- est_end_date: Date — Optional
- budget_amount: Decimal — Required, > 0
- revised_budget: Decimal — Optional
- budget_status: Enum — One of `PENDING_APPROVAL` | `APPROVED`, required
- budget_approved_by: User reference — Optional
- budget_approved_at: Date — Optional
- status: Enum — One of `PENDING` | `ACTIVE` | `ON_HOLD` | `CLOSED`, required

---

## Gherkin AC

### US-6.1 — Create a project

#### Scenario: Clerk creates a project

- **Given** an ACCOUNTING_CLERK is logged in and customer C1 is active
- **When** the clerk saves project "Portal" number "P-001", a sponsor, a budget, and a manager
- **Then** the project is stored with status PENDING and budget PENDING_APPROVAL

#### Scenario: Duplicate number under one customer

- **Given** customer C1 already has project number "P-001"
- **When** the clerk creates another project "P-001" under C1
- **Then** the system throws `ValidationException`

#### Scenario: Same number under another customer

- **Given** customer C1 has project number "P-001"
- **When** the clerk creates project "P-001" under customer C2
- **Then** the project is stored

### US-6.2 — Record the project sponsor

#### Scenario: Sponsor is required

- **Given** a clerk is logged in
- **When** the clerk saves a project with no sponsor name
- **Then** the system throws `ValidationException`

#### Scenario: Sponsor is shown

- **Given** a project has sponsor "meta", phone, and email
- **When** the project is opened
- **Then** the sponsor name, phone, and email are shown

### US-6.3 — Enter and revise the budget

#### Scenario: Revised budget keeps the original

- **Given** a project has budget 10000.00
- **When** the clerk adds revised budget 12000.00
- **Then** the original stays 10000.00, the effective budget is 12000.00, and the budget status is `PENDING_APPROVAL`

### US-6.4 — Approve the budget

#### Scenario: Manager approves

- **Given** a project budget is `PENDING_APPROVAL` and its `PROJECT_MANAGER` is logged in
- **When** the manager approves the budget
- **Then** the budget status becomes `APPROVED`

#### Scenario: Clerk cannot approve

- **Given** an `ACCOUNTING_CLERK` is logged in
- **When** the clerk approves a budget
- **Then** the system throws `NotAuthorizedException`

#### Scenario: Activate without approval

- **Given** a project budget is `PENDING_APPROVAL`
- **When** the project is set to `ACTIVE`
- **Then** the system throws `ValidationException`

### US-6.5 — View projects

#### Scenario: User sees assigned projects only

- **Given** a USER is assigned to project P-001 only
- **When** the user opens the project list
- **Then** only P-001 is shown

---

## Data Ownership

- Projects are company data managed by owner and clerks.
- A project belongs to one customer and has one project manager.
- Budget approval is recorded with who approved and when.

---

## API Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `ProjectService` | `createProject(dto)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Starts `PENDING`. |
| `ProjectService` | `updateProject(id, dto)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Customer locked after time exists. |
| `ProjectService` | `reviseBudget(id, amount)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Resets budget status. |
| `ProjectService` | `approveBudget(id)` | required | OWNER_ADMIN, own PROJECT_MANAGER | |
| `ProjectService` | `changeStatus(id, status)` | required | OWNER_ADMIN, ACCOUNTING_CLERK, own PROJECT_MANAGER | Enforces flow and rules above. |
| `ProjectService` | `findProjects(searchText, customerId, status)` | required | any | Filtered by access level. |

---

## Screen Requirements

- `ProjectListPanel`: filters (customer, status), table (customer, number, name, sponsor, manager, effective budget, budget status, status).
- `ProjectDialog`: customer drop-down, number, name, sponsor fields, manager drop-down, dates, budget, revised budget.
- `ProjectDetailPanel`: Approve Budget button for owner and the project manager; hours billed vs. effective budget.

---

## Definition of Done

- [ ] Domain, services, and Swing UI implemented per this spec
- [ ] **Success Criteria (SC-00N)** met
- [ ] All Gherkin scenarios have passing tests (`mvn test`)
- [ ] Data model and service reference docs updated if changed

---

## Out of Scope

* Contracts 
* Project roles and assignments 
* Fixed-price or milestone billing
* Deleting projects