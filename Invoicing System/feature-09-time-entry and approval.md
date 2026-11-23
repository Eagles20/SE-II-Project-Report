# Feature: Time Entry, Review, and Approval

**Feature ID:** 9
**Branch pattern:** `feature/9-time-entry-and-approval`
**Status:** Draft
**Created:** 2026-11-19  
**Input:** Enter time on projects, then review and approve it (Pending, Reviewed, Approved) so it can be billed; the accounting clerk can add missing time.  
**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md); [Feature 6 — Maintain Projects and Budget Approval](feature-6-maintain-projects.md); [Feature 8 — Project Roles and Assignments](feature-8-project-roles-and-assignments.md)

---

## User Stories

### US-9.1: Enter time

**As a** user  
**I want to** enter my hours for a project, role, and date  
**So that** my work gets billed.  
**Priority:** P1  
**Independent test:** Enter time and verify it is saved as pending.  
**Acceptance Scenarios:** see ### US-9.1 under Gherkin AC

### US-9.2: Fix my pending time

**As a** user  
**I want to** fix or delete my time while it is still Pending  
**So that** my hours are correct before they are reviewed.  
**Priority:** P1  
**Independent test:** Edit a pending entry and verify a reviewed entry is rejected.  
**Acceptance Scenarios:** see ### US-9.2 under Gherkin AC

### US-9.3: Review and approve time

**As a** project manager  
**I want to** review my team's time and then approve it  
**So that** only correct time is billed.  
**Priority:** P1  
**Independent test:** Review then approve an entry and verify both status changes.  
**Acceptance Scenarios:** see ### US-9.3 under Gherkin AC

### US-9.4: Add missing time

**As an** accounting clerk  
**I want to** add time that someone forgot to enter  
**So that** invoices are complete.  
**Priority:** P1  
**Independent test:** Add missing time as clerk and verify it is pending with the clerk recorded.  
**Acceptance Scenarios:** see ### US-9.4 under Gherkin AC

### US-9.5: View time

**As a** user  
**I want to** see my own time and its status  
**So that** I can check what I entered and its status.  
**Priority:** P1  
**Independent test:** Open the time list as a USER and verify only own time shows.  
**Acceptance Scenarios:** see ### US-9.5 under Gherkin AC

---

## Functional Requirements

- **FR-001:** Each time entry MUST have person, project role (gives project and role), date, hours, and status. Task info (what was done) is optional.
- **FR-002:** Status MUST be PENDING, REVIEWED, or APPROVED. New time starts PENDING.
- **FR-003:** A USER (or any level acting as themselves) MAY enter time only on a project role they hold an ACTIVE assignment for.
- **FR-004:** Hours MUST be greater than 0 and at most 24 per entry; one person's total per day MUST NOT exceed 24.
- **FR-005:** Date MUST NOT be in the future and MUST NOT be before the project start date.
- **FR-006:** Time MUST be entered only on an ACTIVE project.
- **FR-007:** A person MAY edit or delete only their own PENDING time.
- **FR-008:** ACCOUNTING_CLERK MAY add missing time for any person who has an ACTIVE or ENDED assignment on the project role. It starts PENDING and records who entered it.
- **FR-009:** The project's own PROJECT_MANAGER (or OWNER_ADMIN) MAY move PENDING time to REVIEWED, and REVIEWED time to APPROVED.
- **FR-010:** A reviewer MAY send PENDING or REVIEWED time back to PENDING with a comment.
- **FR-011:** Only APPROVED time that is not linked to an invoice item MAY be billed. 
- **FR-012:** The system MUST NOT edit, delete, or change status of time linked to an invoice item.
- **FR-013:** APPROVED time not yet linked to an invoice item MAY be moved back to REVIEWED by the project manager or owner.
- **FR-014:** A USER sees only own time; a PROJECT_MANAGER sees time on projects they manage; owner and clerk see all.

---

## Assumptions

- Statuses follow the notes exactly. Invoiced is not a status; it is shown by the link to an invoice item.
- Hours are in 0.25 steps.
- Review means the manager checked the hours and task info; approve means they are final and billable.
- A manager is not allowed to review or approve time on projects they do not manage.

---

## Edge Cases

- Time on a role the person does not hold -> `NotAuthorizedException`.
- Day total above 24 hours -> `ValidationException`.
- Edit REVIEWED time by the person -> `ValidationException`.
- Assignment ended after the time was entered: time can still be reviewed, approved, and billed.
- Clerk adds time for a date before the project start -> `ValidationException`.

---

## Success Criteria

- **SC-001:** Every Gherkin scenario has at least one JUnit test before merge.
- **SC-002:** Time follows PENDING -> REVIEWED -> APPROVED and cannot skip a step.
- **SC-003:** Only PENDING time can be edited or deleted by its owner.
- **SC-004:** Only APPROVED and unlinked time is offered to invoices.
- **SC-005:** A manager can act only on their own projects.

---

## Key Entities

- **ProjectTime** — hours worked by a person on one project role on one date.
- **ProjectRoleAssign** — tells which project, role, and rate apply.

---

## Initial Data Model

### Project Time

- id: String — Primary key
- project_role_assign_id: Project Role Assign reference — Required (gives person, project, role)
- date: Date — Required
- hours: Decimal — Required, > 0
- task_info: String — Optional text
- status: Enum — One of `PENDING` | `REVIEWED` | `APPROVED`, required
- entered_by_user_id: User reference — Required (the person, or the clerk who added it)
- review_comment: String — Optional (set when sent back)
- invoice_item_id: Invoice Item reference — Optional; set while the time is on an invoice

---

## Gherkin AC

### US-9.1 — Enter time

#### Scenario: User enters time

- **Given** Sam holds an ACTIVE assignment as "Programmer" on an ACTIVE project
- **When** Sam enters 6.5 hours for today with task info "Login screen"
- **Then** a time entry is stored with status PENDING

#### Scenario: More than 24 hours in a day

- **Given** Sam already has 20 hours on a date
- **When** Sam enters 5 more hours that day
- **Then** the system throws `ValidationException`

#### Scenario: Role not held

- **Given** Sam has no assignment on project P-002
- **When** Sam enters time on P-002
- **Then** the system throws `NotAuthorizedException`

### US-9.2 — Fix my pending time

#### Scenario: Edit pending time

- **Given** Sam has a PENDING entry
- **When** Sam changes the hours to 7
- **Then** the entry shows 7 hours

#### Scenario: Edit reviewed time

- **Given** Sam has a REVIEWED entry
- **When** Sam changes the hours
- **Then** the system throws `ValidationException`

### US-9.3 — Review and approve time

#### Scenario: Review then approve

- **Given** a PENDING entry on a project managed by Pat
- **When** Pat reviews it and then approves it
- **Then** the status becomes REVIEWED and then APPROVED

#### Scenario: Cannot skip review

- **Given** a PENDING entry
- **When** the manager approves it directly
- **Then** the system throws `ValidationException`

#### Scenario: Send back

- **Given** a REVIEWED entry
- **When** the manager sends it back with comment "Wrong day"
- **Then** the status is PENDING and the comment is saved

#### Scenario: Other manager denied

- **Given** Lee does not manage the project
- **When** Lee reviews its time
- **Then** the system throws `NotAuthorizedException`

### US-9.4 — Add missing time

#### Scenario: Clerk adds missing time

- **Given** Sam held a role on the project and forgot to enter 4 hours
- **When** an ACCOUNTING_CLERK adds 4 hours for Sam
- **Then** the entry is PENDING and shows the clerk as who entered it

### US-9.5 — View time

#### Scenario: User sees own time

- **Given** a USER is logged in
- **When** the user opens the time list
- **Then** only that user's entries are shown

---

## Data Ownership

- A time entry belongs to the person on its assignment; that person edits it while PENDING.
- The project's manager and the owner control review and approval.
- Time linked to an invoice item is locked.

---

## API Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `TimeService` | `enterTime(assignId, date, hours, taskInfo)` | required | any (own assignments) | Starts `PENDING`. |
| `TimeService` | `addMissingTime(assignId, date, hours, taskInfo)` | required | ACCOUNTING_CLERK, OWNER_ADMIN | For another person. |
| `TimeService` | `updateTime(timeId, date, hours, taskInfo)` | required | owner of entry | `PENDING` only. |
| `TimeService` | `deleteTime(timeId)` | required | owner of entry | `PENDING` only. |
| `TimeService` | `reviewTime(timeIds)` | required | own PROJECT_MANAGER, OWNER_ADMIN | `PENDING` -> `REVIEWED`. |
| `TimeService` | `approveTime(timeIds)` | required | own PROJECT_MANAGER, OWNER_ADMIN | `REVIEWED` -> `APPROVED`. |
| `TimeService` | `sendBack(timeIds, comment)` | required | own PROJECT_MANAGER, OWNER_ADMIN | Back to `PENDING`. |
| `TimeService` | `findTime(projectId, employeeId, status, dateRange)` | required | any | Filtered by access level. |

---

## Screen Requirements

- `TimeEntryPanel`: project and role drop-down (my assignments only), date picker, hours, task info, Save; table of my time (status shown) with Edit / Delete on `PENDING` rows.
- `TimeReviewPanel` (project manager, owner): filters (project, person, date range, status), table with checkboxes, Review / Approve / Send Back buttons.
- `MissingTimeDialog` (clerk): person, project role, date, hours, task info.

---

## Definition of Done

- [ ] Domain, services, and Swing UI implemented per this spec
- [ ] **Success Criteria (SC-00N)** met
- [ ] All Gherkin scenarios have passing tests (`mvn test`)
- [ ] Data model and service reference docs updated if changed

---

## Out of Scope

* Timers or import from the old shared spreadsheet
* Expense entry 
* Overtime or holiday rates
* Client approval of time