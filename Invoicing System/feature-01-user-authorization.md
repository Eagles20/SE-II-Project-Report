# Feature: User Authorization

**Feature ID:** 1
**Branch pattern:** `feature/1-user-authorization`
**Status:** Draft
**Created:** 2026-11-17  
**Input:** Control access to the Invoicing System by identity and access level; support log in and log out for a multi-user system that protects company data.  
**Depends on:** None

---

## User Stories

### US-1.1: Log in

**As a** staff member  
**I want to** log in with my username and password  
**So that** I can use the system.  
**Priority:** P1  
**Independent test:** Log in with a valid and a wrong password and verify only the valid one creates a session.  
**Acceptance Scenarios:** see ### US-1.1 under Gherkin AC

### US-1.2: Log out

**As a** logged-in user  
**I want to** log out  
**So that** nobody else can use my session.  
**Priority:** P1  
**Independent test:** Log out and verify protected methods are rejected afterwards.  
**Acceptance Scenarios:** see ### US-1.2 under Gherkin AC

### US-1.3: Limit each access level

**As the** owner  
**I want** each access level to reach only its own functions  
**So that** business data stays protected.  
**Priority:** P1  
**Independent test:** Call a clerk-only method as a USER and as a clerk and verify only the clerk is allowed.  
**Acceptance Scenarios:** see ### US-1.3 under Gherkin AC

### US-1.4: Block outsiders

**As the** owner  
**I want** people outside the business to have no access at all  
**So that** business data cannot be reached from outside the company.  
**Priority:** P1  
**Independent test:** Call any method with no session and verify it is rejected.  
**Acceptance Scenarios:** see ### US-1.4 under Gherkin AC

---

## Functional Requirements

- **FR-001:** The system MUST authenticate a user by username and password.
- **FR-002:** The system MUST create an AuthSession in AppContext on successful login.
- **FR-003:** The system MUST reject bad credentials with NotAuthenticatedException and MUST NOT reveal whether the username or the password was wrong.
- **FR-004:** The system MUST reject login for an INACTIVE employee.
- **FR-005:** The system MUST end the session on log out so no user remains authorized in AppContext.
- **FR-006:** The system MUST reject log out when no user is authorized (NotAuthenticatedException).
- **FR-007:** Each user MUST have exactly one access level: OWNER_ADMIN, ACCOUNTING_CLERK, PROJECT_MANAGER, or USER.
- **FR-008:** The system MUST require a valid AuthSession for every service method except login.
- **FR-009:** The system MUST throw NotAuthorizedException when the logged-in user's access level is not allowed for a method.
- **FR-010:** The system MUST NOT offer self-registration; accounts are created only by staff.
- **FR-011:** An initial OWNER_ADMIN account MUST exist by seed or documented setup.

---

## Assumptions

- One password per user; no MFA.
- Username is unique.
- Stand-alone Java Swing desktop client against a shared database: one logged-in person per running client; no HTTP API or tokens.
- Users outside of business are protected because there is no registration and every method needs a session.
- Access level (system permission) is different from a project role (job such as Programmer, billed at a rate). A person has one access level but can have several project roles.

---

## Edge Cases

- Empty username or password -> `NotAuthenticatedException`.
- Unknown username -> same message as wrong password.
- Employee is set to `INACTIVE` while logged in -> next protected call fails with `NotAuthenticatedException`.
- Any service call with no session -> `NotAuthenticatedException`.

---

## Success Criteria

- **SC-001:** Every Gherkin scenario has at least one automated JUnit test before merge.
- **SC-002:** A user of each of the four access levels can log in and receive their access level.
- **SC-003:** Bad credentials never create an `AuthSession`.
- **SC-004:** After log out, every protected method throws `NotAuthenticatedException`.

---

## Key Entities

- **User** — login account with username, hashed password, and access level; linked to one employee.
- **AuthSession** — in-memory record of the logged-in user.
- **AppContext** — holds the current `AuthSession`.

---

## Initial Data Model

### User

- id: String — Primary key
- username: String — Unique, required
- password_hash: String — Hashed; never leaves the security package
- access_level: Enum — One of `OWNER_ADMIN` | `ACCOUNTING_CLERK` | `PROJECT_MANAGER` | `USER`, required
- employee_id: Employee reference — Required

No token table. `AuthSession` exists only in memory.

---

## Gherkin AC

### US-1.1 — Log in

#### Scenario: Valid credentials

- **Given** an active user "Eric" exists
- **When** he logs in with the correct password
- **Then** an `AuthSession` is created
- **And** his access level is returned

#### Scenario: Wrong password

- **Given** an active user "Eric" exists
- **When** someone logs in as "Eric" with a wrong password
- **Then** the system throws `NotAuthenticatedException`
- **And** no `AuthSession` is created

#### Scenario: Inactive employee

- **Given** the employee behind "Eric" is `INACTIVE`
- **When** he logs in with the correct password
- **Then** the system throws `NotAuthenticatedException`

### US-1.2 — Log out

#### Scenario: Log out

- **Given** a user is logged in
- **When** the user logs out
- **Then** no user remains authorized in `AppContext`

#### Scenario: Log out with no session

- **Given** nobody is logged in
- **When** log out is requested
- **Then** the system throws `NotAuthenticatedException`

### US-1.3 — Limit each access level

#### Scenario: User denied a clerk function

- **Given** a user with access level `USER` is logged in
- **When** the user creates a customer
- **Then** the system throws `NotAuthorizedException`

#### Scenario: Clerk allowed a clerk function

- **Given** a user with access level `ACCOUNTING_CLERK` is logged in
- **When** the clerk creates a customer
- **Then** the call is allowed

### US-1.4 — Block outsiders

#### Scenario: No session

- **Given** nobody is logged in
- **When** any service method other than login is called
- **Then** the system throws `NotAuthenticatedException`

---

## Data Ownership

- `AuthSession` belongs to the person who logged in and MUST NOT give access to anyone else's data.
- Password hashes belong to the security package and MUST NOT reach the UI.
- All business data belongs to the company and is reachable only through a valid session.

---

## API Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `AuthService` | `login(username, password)` | none | any | Sets `AuthSession`; never returns the hash. |
| `AuthService` | `logout()` | required | any | Clears `AuthSession`. |
| `AuthService` | `requireLevel(levels...)` | required | listed levels | Throws `NotAuthorizedException` otherwise. Used by every other service. |
| `AuthService` | `currentUser()` | required | any | Returns `UserView`. |

---

## Screen Requirements

- `LoginFrame`: username, password, Log in button, cancel button, error message area.
- `MainFrame`: menu with one entry per feature; entries the user may not use are hidden; Log out button returns to `LoginFrame`.

---

## Definition of Done

- [ ] Domain, services, and Swing UI implemented per this spec (**FR-00N** satisfied)
- [ ] **Success Criteria (SC-00N)** met
- [ ] All Gherkin scenarios have passing tests (`mvn test`)
- [ ] Data model and service reference docs updated if changed

---

## Out of Scope

* Self-registration, MFA, password reset, password rules
* HTTP/REST API or JWT tokens
* Creating and maintaining employees 
* Audit log of logins