# Feature: Project Roles and Assignments

**Feature ID:** 8
**Branch pattern:** `feature/8-project-roles-and-assignments`
**Status:** Draft
**Created:** 2026-11-19  
**Input:**Add roles to a project with a billing rate and assign people to those roles; one person can hold several roles.  
**Depends on:** [Feature 3 — Maintain Users](feature-3-maintain-users.md); [Feature 5 — Maintain Roles and Rates](feature-5-maintain-roles-and-rates.md); [Feature 6 — Maintain Projects and Budget Approval](feature-6-maintain-projects.md)

---

## User Stories

### US-8.1: Add roles to a project

**As a** project manager  
**I want to** add roles to my project  
**So that** people can be billed for the work they do.  
**Priority:** P1  
**Independent test:** Add a role to a project and verify the rate comes from the customer rate or the standard rate.  
**Acceptance Scenarios:** see ### US-8.1 under Gherkin AC

### US-8.2: Assign people to roles

**As a** project manager  
**I want to** assign people to those roles, including one person to several roles  
**So that** people can enter time on the roles they hold.  
**Priority:** P1  
**Independent test:** Assign one person to two roles and verify two assignments exist.  
**Acceptance Scenarios:** see ### US-8.2 under Gherkin AC

### US-8.3: Override a project rate

**As a** clerk  
**I want to** override a rate on one project when the client agreed a special price  
**So that** the client's special price is billed.  
**Priority:** P1  
**Independent test:** Override a rate as clerk and verify a project manager cannot.  
**Acceptance Scenarios:** see ### US-8.3 under Gherkin AC

### US-8.4: View my roles

**As a** user  
**I want to** see which roles I hold on which projects  
**So that** I know where I can enter time.  
**Priority:** P1  
**Independent test:** Open my assignments as a USER and verify own roles are listed.  
**Acceptance Scenarios:** see ### US-8.4 under Gherkin AC

---

## Functional Requirements

- **FR-001:** The system MUST link a project to a role with a billing rate (a project role).
- **FR-002:** The rate MUST default using Feature 5 rules: the customer rate if it exists, else the standard rate.
- **FR-003:** OWNER_ADMIN and ACCOUNTING_CLERK MAY override the project role rate. PROJECT_MANAGER MAY NOT.
- **FR-004:** A role MUST appear only once per project.
- **FR-005:** OWNER_ADMIN and the project's own PROJECT_MANAGER MAY add project roles and assign or end assignments.
- **FR-006:** The system MUST allow only ACTIVE roles and ACTIVE employees in new project roles and assignments.
- **FR-007:** One employee MAY hold several project roles, on one project or on many projects.
- **FR-008:** Many employees MAY hold the same project role.
- **FR-009:** An employee MUST NOT be assigned to the same project role twice.
- **FR-010:** The system MUST NOT delete an assignment that has time; it MUST set it to `ENDED`.
- **FR-011:** A rate change MUST apply only to time that is not yet linked to an invoice item.
- **FR-012:** The system MUST NOT allow changes on a CLOSED project.
- **FR-013:** A USER MAY view only their own assignments.

---

## Assumptions

- A person's job on a project (project role) is different from their login access level. For example a USER may hold the project role "Programmer" and a PROJECT_MANAGER may also hold the project role "Programmer" on another project.
- The rate on the project role is the rate printed on invoice lines.
- Assignment status is ACTIVE or ENDED.

---

## Edge Cases

- Same role added twice to a project -> `ValidationException`.
- Same person assigned twice to one project role -> `ValidationException`.
- Inactive employee or role -> `ValidationException`.
- Manager of another project tries to assign -> `NotAuthorizedException`.
- Removing an assignment that has time -> status ENDED, time unchanged.

---

## Success Criteria

- **SC-001:** Every Gherkin scenario has at least one JUnit test before merge.
- **SC-002:** A new project role gets the customer rate when one exists, else the standard rate.
- **SC-003:** One person can hold two roles on the same project.
- **SC-004:** Assignments with time are never deleted.
- **SC-005:** A project manager can assign but not change rates.

---

## Key Entities

- **ProjectRole** — a role on a project with its billing rate.
- **ProjectRoleAssign** — a person assigned to a project role.

---

## Initial Data Model

### Project Role

- id: String — Primary key
- project_id: Project reference — Required
- role_id: Role reference — Required
- rate: Decimal — Required, > 0

Unique: (`project_id`, `role_id`).

### Project Role Assign

- id: String — Primary key
- project_role_id: Project Role reference — Required
- employee_id: Employee reference — Required
- status: Enum — One of ACTIVE | ENDED, required

Unique: (`project_role_id`, `employee_id`).

---

## Gherkin AC

### US-8.1 — Add roles to a project

#### Scenario: Customer rate is used

- **Given** customer C3 has rate 200.00 for "Project Manager" (standard 150.00)
- **When** the project manager adds "Project Manager" to a C3 project
- **Then** the project role rate is 200.00

#### Scenario: Standard rate is used

- **Given** customer C1 has no rate for "Project Manager" (standard 150.00)
- **When** the project manager adds "Project Manager" to a C1 project
- **Then** the project role rate is 150.00

#### Scenario: Duplicate role

- **Given** "Programmer" is already on the project
- **When** it is added again
- **Then** the system throws `ValidationException`

### US-8.2 — Assign people to roles

#### Scenario: One person, two roles

- **Given** a project has roles "Programmer" and "Analyst" and employee Sam is active
- **When** the project manager assigns Sam to both
- **Then** two ACTIVE assignments exist for Sam

#### Scenario: Not my project

- **Given** a PROJECT_MANAGER who does not manage project P-001
- **When** that manager assigns someone to P-001
- **Then** the system throws `NotAuthorizedException`

#### Scenario: Assignment with time is ended

- **Given** an assignment has time entries
- **When** the project manager removes the assignment
- **Then** the status is ENDED and the time is unchanged

### US-8.3 — Override a project rate

#### Scenario: Manager cannot change a rate

- **Given** a PROJECT_MANAGER is logged in
- **When** the manager changes a project role rate
- **Then** the system throws `NotAuthorizedException`

#### Scenario: Clerk overrides a rate

- **Given** an ACCOUNTING_CLERK is logged in
- **When** the clerk sets a project role rate to 120.00
- **Then** the new rate applies to time not yet on an invoice

### US-8.4 — View my roles

#### Scenario: User sees own roles

- **Given** Sam holds two project roles on project P-001
- **When** Sam opens My Assignments
- **Then** both roles and the project are listed
- **And** no other person's assignments are shown

---

## Data Ownership

- Project roles and assignments belong to the project; its manager and the owner control assignments, owner and clerks control rates.
- A USER sees only their own assignments.

---

## API Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `ProjectRoleService` | `addProjectRole(projectId, roleId)` | required | OWNER_ADMIN, own PROJECT_MANAGER | Rate from Feature 5 rules. |
| `ProjectRoleService` | `overrideRate(projectRoleId, rate)` | required | OWNER_ADMIN, ACCOUNTING_CLERK | Future (unlinked) time only. |
| `ProjectRoleService` | `assignEmployee(projectRoleId, employeeId)` | required | OWNER_ADMIN, own PROJECT_MANAGER | |
| `ProjectRoleService` | `endAssignment(assignId)` | required | OWNER_ADMIN, own PROJECT_MANAGER | Sets `ENDED`. |
| `ProjectRoleService` | `getProjectTeam(projectId)` | required | OWNER_ADMIN, ACCOUNTING_CLERK, PROJECT_MANAGER (own) | Returns `ProjectTeamView`. |
| `ProjectRoleService` | `getMyAssignments()` | required | any | Own assignments. |

---

## Screen Requirements

- `ProjectTeamPanel` (tab on the project screen): table of project roles (role, rate) with assigned people; Add Role, Assign, End buttons for the manager; Edit Rate button for owner and clerk only.
- `MyAssignmentsPanel`: list of my projects and roles.

---

## Definition of Done

- [ ] Domain, services, and Swing UI implemented per this spec
- [ ] **Success Criteria (SC-00N)** met
- [ ] All Gherkin scenarios have passing tests (`mvn test`)
- [ ] Data model and service reference docs updated if changed

---

## Out of Scope

* Hour limits or percent allocation per assignment
* Rate history by date
* Time entry and approval 