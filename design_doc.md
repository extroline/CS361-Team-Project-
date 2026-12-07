# Tool Lending Library — Design Document
 
**CS 361 — Software Engineering**
 
**Team Members:**
- Dakota Rentz
- Brendan Bessman
- Zach Yarvis
- Benny Garcia
 
## 1. Overview
The Tool Lending Library is a web-based system that lets patrons rent tools from the county library. It has two sides: a patron side for browsing, reserving, and tracking tools, and an employee side for checkouts, returns, inventory, and reporting. It is a standalone application and does not relate to the county's existing library system but it integrates with the county's card-validation API to confirm that a library card is valid and to retrieve borrower information.
 
Borrowing rules:
* Patrons must be 18 or older, have a valid county library card, register an account, and sign a liability waiver. Employees verify age with ID at checkout.
* A patron can borrow up to five tools at once. Each checkout lasts up to 14 days and can be renewed once. Renewals are blocked if the tool is overdue or has a waitlist.
* All checkouts go through a librarian no self service.
* When all units of a tool is out, patrons can join a waitlist. When a unit is available off the waitlist, the next person gets a 3 day period to pick it up, after the period passes it goes to the next person on the list. There is no reserved pickup area the patron takes the tool off the shelf and brings it to the desk.
* Each tool has a unique ID and barcode. A kit counts as a single item, and clerks verify its components on return.
* Tools that aren't checked out are either "ready to borrow" or "in maintenance". Employees can mark a tool out of service with a description of the problem. This does not change the waitlist, but the tool can't be borrowed until it is available again.
* Tools are marked unreturned when they pass the due date. Late fees have a 1-day grace period, then a $1-3/day fee. Fees are capped at $20 or the tool's replacement value, whichever is lower. The patron can't borrow again until the balance is resolved.
## 2. Actors
| Actor |Role |
|---|---|
| **Patron** | Registers, browses and searches tools, reserves tools or joins waitlists, views dashboard, requests renewals, and pays fees. |
| **Library Employee** |Verifies eligibility and processes checkouts and returns. Approves or denies renewals, manages inventory and reservations, tracks unreturned tools, records in-person payments, and runs reports. |
| **Library API** |  Validates library cards and returns borrower info. |
| **Email notifications** | Sends reservation confirmations, pickup deadlines, renewal decisions, due-date, and overdue reminders. |
| **Payment processor** | Handles online fee payments. |
## 3. Goals/Non-Goals
 
### Goals
1. Track who has what. Maintain an accurate, real-time record of every tool's status.
2. Enforce borrowing eligibility. Check card validity through the county API, require the one-time waiver, verify age at checkout, enforce the five-tool limit, and block borrowing while fees are unpaid.
3. Have features: reservation, waitlist, checkout, one-time renewal, overdue handling, and 3-day pickup hold with advancing to the next person after that period.
4. Let patrons find tools easily. Provide search and filtering by name, category, type, availability.
5. Give patrons a dashboard showing loans, loan day remainder, reservations and waitlist position, history, fees, and online payment with receipts.
6. Give employees a dashboard with barcode-based checkout and return, condition/inspection reviews, maintenance and out-of-service flagging, inventory management, in-person payment recording, and reservations on a patron's behalf.
7. Apply the 1 day grace period, the standard and high-demand rates, and the late price cap.
8. reports each day, currently checked out, overdue, tools in repair, and most borrowed.
9. Send email notifications for reservations, holds, renewals, and due and overdue reminders.
10. Work on computers, kiosk and personal devices with a mobile-friendly responsive web interface.
### Non-Goals
1. Delivery or off-site pickup
2. Selling or purchasing tools
3. Tool-use classes or training
4. Mobile app
5. Multiple locations
6. Self-service checkout
7. Employee permission tiers
8. Replacing the county library system
9. Dedicated kiosk software
10. Shared or household accounts
11. Billing beyond the library account
## 4. Constraints
### Business and Policy
| ID | Constraint |
|---|---|
| C1 | Patrons must be 18 or older, hold their own valid county library card, register an account, and sign a one-time electronic liability waiver. |
| C2 | Age is verified by an employee with ID at checkout. |
| C3 | Maximum 5 tools checked out per patron. A kit counts as 1 tool. |
| C4 | Checkout period is at most 14 days. One renewal is allowed, for the original checkout duration. |
| C5 | Renewal is denied if the loan was already renewed or if anyone is on the tool's waitlist. |
| C6 | All checkouts and returns are processed by a library employee. No self-service. |
| C7 | A waitlist hold lasts 3 days. If the patron does not pick up, the hold passes to the next patron. |
| C8 | No reserved pickup area. The patron takes the tool from the shelf to the desk. |
| C9 | A loan becomes Unreturned the moment its due date passes. |
| C10 | Late fees: 1-day grace period (through closing on the next open day), then $1/day (standard) or $3/day (high-demand or large). The fee per loan is capped at the lower of the tool's replacement value or $20. |
| C11 | A patron with an unreturned tool or unresolved balance cannot borrow more tools. |
| C12 | Out-of-service status does not change the waitlist. Holds start only when a tool is in service and available. |
| C13 | A checked-out tool cannot be retired until it is returned. |
 
### Technical
| ID | Constraint |
|---|---|
| C14 | The system is a web application. No native mobile apps and no kiosk software. |
| C15 | The site must be mobile-friendly and usable on library computers and personal devices. |
| C16 | It is a standalone site and inventory system, separate from the county's book website and library management system. |
| C17 | Library card validation and borrower metadata come from the county library's existing API. |
| C18 | No existing tool database exists. The team must create one. |
| C19 | Each physical tool has a unique internal ID and a barcode. |
| C20 | One location only. No multi-branch inventory or transfers. |
| C21 | Two roles only: patron and employee. All employees have identical access. |
| C22 | Online fee payment requires a third-party payment processor. |
| C23 | Email is the only notification channel. |
 
## 5. Assumptions
 
| ID | Assumption |
|---|---|
| A1 | The county library API is available, documented, and returns card validity and borrower metadata (such as name and contact info). |
| A2 | The county API is read-only for this system. We store a reference to the library card number and do not modify county records. |
| A3 | Employee accounts are created and managed by the library, outside this system's registration flow. |
| A4 | Every tool type has a fee class (standard or high-demand/large) and a replacement value, entered by an employee at intake. |
| A5 | The library publishes its open days and closing times, so the system can calculate the grace period. |
| A6 | A patron with an account but an invalid card at checkout is refused by the employee. |
| A7 | Barcode scanners act as keyboard input devices. No special drivers are needed. |
| A8 | Library computers have a modern browser and, for employees, a barcode scanner. |
| A9 | An email service is available and patrons provide a working email address. |
| A10 | The payment processor handles card data. The system never stores card numbers. |
| A11 | In-person payments are taken outside the system. Employees record them in the system. |
| A12 | The system runs in a single time zone, the library's. |
| A13 | Daily scheduled jobs handle overdue marking, fee accrual, reminders, and hold expiry. |
| A14 | Waitlist order is first-come, first-served. |
| A15 | Fees are in USD |
| A16 | A reservation and a waitlist entry are the same mechanism: a patron queued for a tool type, with a 3-day pickup hold when a unit is available. |
| A17 | Patrons and employees can both create and cancel reservations. Employees do so only on a patron's request. |
 
## 6. Non-Functional Requirements
 
> Proposed Targets. Client has not specified markers
 
| ID | Category | Requirement |
|---|---|---|
| N1 | Performance | Standard pages load in under 3 seconds on a normal broadband connection. |
| N2 | Performance | Barcode scan to checkout or return confirmation takes under 2 seconds, excluding the county API call. |
| N3 | Performance | Search and filter results return in under 2 seconds. |
| N4 | Availability | The system is available during library open hours. Target 99% uptime. |
| N5 | Reliability | Tool status is accurate in real time. A tool is never checked out to two patrons at once. |
| N6 | Reliability | If the county API is down, checkout is blocked with a clear message. Browsing and dashboards still work. |
| N7 | Reliability | Failed emails are retried and logged. A failed email never blocks a transaction. |
| N8 | Data integrity | Fees, loans, holds, and payments are changed only through system rules. Fee calculations are deterministic and repeatable. |
| N9 | Security | All traffic uses HTTPS. |
| N10 | Security | Passwords are hashed. Sessions expire after inactivity. |
| N11 | Security | Employee pages and actions require employee login. Patrons can see only their own data. |
| N12 | Security | Card data is handled only by the payment processor. |
| N13 | Privacy | Store only the data needed to run the service. Patron data is not shared outside the library. |
| N14 | Auditability | Log checkouts, returns, renewals, payments, status changes, and the employee who made each. Logs are not editable. |
| N15 | Usability | A new employee can process a checkout or return with minimal training. |
| N16 | Usability | The patron site works at phone, tablet, and desktop widths. |
| N17 | Accessibility | Meet WCAG 2.1 AA where practical. |
| N18 | Compatibility | Supports current versions of Chrome, Firefox, Safari, and Edge. |
| N19 | Maintainability | Components have clear boundaries. Business rules (limits, periods, fee rates) are configuration values, not hard-coded. |
| N20 | Scalability | Handles the data volume of a single location without redesign. |
| N21 | Backup | Database is backed up daily and can be restored. |
 
## 7. Component Diagram and Description
 
### Diagram
 
```mermaid
flowchart TB
    PatronUI["Patron Web UI"]
    EmployeeUI["Employee Web UI"]
 
    subgraph App["Tool Lending Library Application"]
        API["Application API / Controllers"]
        Auth["Auth and Account Service"]
        Catalog["Catalog and Inventory Service"]
        Loans["Loan Service"]
        Res["Reservation and Waitlist Service"]
        Fees["Fee and Payment Service"]
        Notify["Notification Service"]
        Reports["Reporting Service"]
        Jobs["Scheduled Jobs"]
    end
 
    DB[("Database")]
    CountyAPI["County Library API"]
    Email["Email Service"]
    Pay["Payment Processor"]
 
    PatronUI --> API
    EmployeeUI --> API
 
    API --> Auth
    API --> Catalog
    API --> Loans
    API --> Res
    API --> Fees
    API --> Reports
 
    Loans --> Catalog
    Loans --> Res
    Loans --> Fees
    Res --> Catalog
    Reports --> DB
 
    Auth --> CountyAPI
    Fees --> Pay
 
    Loans --> Notify
    Res --> Notify
    Jobs --> Loans
    Jobs --> Res
    Jobs --> Fees
    Jobs --> Notify
    Notify --> Email
 
    Auth --> DB
    Catalog --> DB
    Loans --> DB
    Res --> DB
    Fees --> DB
    Notify --> DB
```
 
### Components
 
| Component | Responsibility | Depends on |
|---|---|---|
| **Patron Web UI** | Registration, login, waiver, tool search, reservations and waitlists, dashboard, renewal requests, fees and online payment. Responsive. | Application API |
| **Employee Web UI** | Employee login, eligibility check, checkout, return and inspection, renewal review, inventory, reservations, unreturned tools, payment recording, reports. | Application API |
| **Application API** | Single entry point for both UIs. Validates requests, enforces role access (patron or employee), routes to services. | All services |
| **Auth and Account Service** | Registers patrons, validates library cards through the county API, stores the waiver, handles login and sessions, separates patron and employee roles. | County Library API, Database |
| **Catalog and Inventory Service** | Stores tool types and units (name, category, fee class, replacement value, kit flag, unique ID, barcode). Tracks status: Available, Checked Out, On Hold, Out of Service, Retired. Handles search and filters. Stores maintenance notes. | Database |
| **Loan Service** | Checkout, return, renewal. Enforces the 5-tool limit, 14-day maximum, one renewal, and the borrowing block. Marks loans Unreturned. Stores the loan history. | Catalog, Reservation, Fee, Notification, Database |
| **Reservation and Waitlist Service** | Queues patrons per tool type. Starts a 3-day hold when a unit is available. Expires holds and advances the queue. Marks a reservation fulfilled at checkout. Supports employee action on a patron's behalf. | Catalog, Notification, Database |
| **Fee and Payment Service** | Calculates fees (grace period, daily rate, cap). Keeps patron balances and payment history. Starts online payments and records the result. Records in-person payments. | Payment Processor, Database |
| **Notification Service** | Builds and sends emails: reservation confirmation, pickup deadline, renewal decision, due-date reminder, daily overdue reminder. Logs delivery. | Email Service, Database |
| **Reporting Service** | Generates four reports: currently checked out, overdue, in repair, most borrowed. | Database |
| **Scheduled Jobs** | Runs daily: marks loans Unreturned, accrues fees, sends reminders, expires holds. | Loan, Reservation, Fee, Notification |
| **Database** | Persistent store for accounts, tools, loans, reservations, fees, payments, notes, audit logs. | None |
 
### External Systems
 
| System | Purpose | Interface |
|---|---|---|
| **County Library API** | Validates library cards. Returns borrower metadata. | Outbound calls from Auth Service |
| **Email Service** | Delivers notification emails. | Outbound calls from Notification Service |
| **Payment Processor** | Handles online fee payments. | Outbound calls from Fee and Payment Service |
 
 
## 8. Data Model
 
### 8.1 Entity Diagram
 
```mermaid
erDiagram
    PATRON ||--o{ LOAN : borrows
    PATRON ||--o{ RESERVATION : places
    PATRON ||--o{ PAYMENT : makes
    PATRON ||--o{ NOTIFICATION : receives
    TOOL_TYPE ||--|{ TOOL_UNIT : "has units"
    TOOL_TYPE ||--o{ RESERVATION : "queued for"
    TOOL_UNIT ||--o{ LOAN : "lent in"
    TOOL_UNIT ||--o{ MAINTENANCE_RECORD : "serviced in"
    LOAN ||--o{ RENEWAL_REQUEST : has
    LOAN |o--o| RESERVATION : fulfills
    LOAN ||--o{ PAYMENT_ALLOCATION : "paid by"
    PAYMENT ||--o{ PAYMENT_ALLOCATION : "splits into"
    EMPLOYEE ||--o{ LOAN : processes
    EMPLOYEE |o--o{ RESERVATION : "creates for patron"
    EMPLOYEE |o--o{ PAYMENT : "records in person"
```
 
AUDIT_LOG, CONFIG, and LIBRARY_HOURS are not shown. Other employee references (`decided_by`, `flagged_by`, and similar) are listed in the entity table.
 
### 8.2 Entities
 
| Entity | Fields | Notes |
|---|---|---|
| **Patron** | id, card_number (unique), name, email, phone, password_hash, waiver_signed_at, waiver_version, waiver_signature, created_at | Name and contact info are copied from the county API at registration. The card number is a reference only (A2). The waiver is signed once. Age is not stored; an employee checks ID at checkout. |
| **Employee** | id, name, username (unique), password_hash, active | Created and managed by the library outside this system (A3). All employees have the same access (C21). |
| **ToolType** | id, name, description, category, fee_class, replacement_value, is_kit, kit_contents | One row per kind of tool or kit, set at intake (A4). `kit_contents` is the component list clerks check on return. HighDemand covers both high-demand and large tools (C10). |
| **ToolUnit** | id (internal ID), tool_type_id, barcode (unique), status, created_at, retired_at | One row per physical item. A kit is one unit. |
| **MaintenanceRecord** | id, unit_id, description, flagged_by, flagged_at, cleared_by, cleared_at | Open while `cleared_at` is null. Feeds the In repair report. |
| **Loan** | id, patron_id, unit_id, checkout_employee_id, return_employee_id, checked_out_at, period_days, due_date, renewed, returned_at, status, return_notes, daily_rate, fee_cap, fee_accrued | `period_days` (1 to `max_loan_days`) is the original checkout length, reused for the renewal. `daily_rate` and `fee_cap` are copied from the tool type and config at checkout. `return_employee_id` is set at return. |
| **RenewalRequest** | id, loan_id, status, requested_at, decided_by, decided_at, denial_reason | At most one Pending request per loan. |
| **Reservation** | id, patron_id, tool_type_id, status, created_at, created_by_employee_id, hold_started_at, hold_expires_at, loan_id, closed_at | One mechanism for reservations and waitlist entries (A16). A reservation queues for a tool type, not a unit. `created_by_employee_id` is set only when an employee acts for a patron. The hold fields are set only while Ready and cleared if the reservation returns to Waitlisted. `loan_id` is set when Fulfilled. `closed_at` is set when the reservation becomes Fulfilled, Cancelled, or Expired. |
| **Payment** | id, patron_id, amount, method, status, processor_ref (unique, nullable), recorded_by, created_at | Also serves as the receipt. `recorded_by` is set only for in-person payments. No card data (A10). Method Card means a card payment taken in person outside the system (A11). |
| **PaymentAllocation** | id, payment_id, loan_id, amount | Applies a payment to loans, oldest `due_date` first. |
| **Notification** | id, patron_id, type, recipient_email, ref_type, ref_id, status, attempts, last_error, created_at, sent_at | Delivery log and retry queue (N7). Unique on type, ref, and day, so daily reminders are never sent twice. |
| **AuditLog** | id, created_at, actor_type, actor_id, action, entity_type, entity_id, details | Append-only (N14). Age-verification at checkout is recorded here. |
| **Config** | key, value, updated_at | Business rules (N19). See below. |
| **LibraryHours** | weekday or date, is_open, close_time | Weekly default hours, with date rows that override them (holidays, closures). Used for the grace period (A5). |
 
Config keys and defaults: `max_active_loans` 5, `max_loan_days` 14, `max_renewals` 1, `hold_window_days` 3, `standard_daily_fee` 1.00, `high_demand_daily_fee` 3.00, `max_fee_cap` 20.00, `session_timeout_minutes`, `county_api_timeout_seconds`, `email_max_retries`, `payment_pending_timeout_minutes`.
 
### 8.3 Enumerations
 
| Field | Values |
|---|---|
| ToolType.fee_class | Standard, HighDemand |
| ToolUnit.status | Available, Checked Out, On Hold, Out of Service, Retired |
| Loan.status | Active, Unreturned, Returned |
| RenewalRequest.status | Pending, Approved, Denied |
| Reservation.status | Waitlisted, Ready, Fulfilled, Cancelled, Expired |
| Payment.method | Online, Cash, Card, Check |
| Payment.status | Pending, Completed, Failed |
| Notification.type | ReservationConfirmation, PickupDeadline, RenewalDecision, DueReminder, OverdueReminder |
| Notification.status | Pending, Sent, Failed |
| AuditLog.actor_type | Patron, Employee, System |
 
### 8.4 Derived Values
 
Derived values are computed from stored fields. `fee_accrued` is stored but is always the result of the formula below.
 
| Value | Definition |
|---|---|
| Open loans of a patron | Loans with status Active or Unreturned. |
| Free units of a tool type | Units with status Available or On Hold. |
| Waitlist of a tool type | Reservations with status Waitlisted, ordered by `created_at`, then `id`. Queue position is the rank in this order. |
| Grace end (G) | Closing time of the first open day after `due_date` (A5). |
| Fee | `fee_accrued = min(daily_rate × billable_days, fee_cap)`. `billable_days = max(0, end_date − date(G))` in whole calendar days, where `end_date` is the return date, or today if not returned. `fee_cap = min(replacement_value, config max_fee_cap)`. |
| Loan fee paid | Sum of the loan's PaymentAllocation amounts. |
| Patron balance | Sum of `fee_accrued` over all the patron's loans, minus the sum of all their PaymentAllocation amounts. |
| Days remaining | `due_date` minus today, shown on the patron dashboard. |
 
### 8.5 Holds
 
Holds are counted per tool type, not tied to one physical unit. There is no reserved pickup area (C8), so the patron may take any free unit of the type from the shelf.
 
* A Ready reservation uses up one free unit. The system marks that many free units On Hold.
* The On Hold marker is not owned by a patron. It moves to another free unit when a different unit is taken or flagged.
* A reservation can start Ready only if free units exceed the Ready reservations already there. Otherwise it is Waitlisted.
 
### 8.6 State Transitions
 
```mermaid
stateDiagram-v2
    state "Checked Out" as CheckedOut
    state "On Hold" as OnHold
    state "Out of Service" as OutOfService
 
    [*] --> Available: intake
    Available --> OnHold: hold marked
    OnHold --> Available: hold released
    Available --> CheckedOut: checkout
    OnHold --> CheckedOut: checkout
    CheckedOut --> Available: return, no hold needed
    CheckedOut --> OnHold: return, hold needed
    Available --> OutOfService: flagged
    OnHold --> OutOfService: flagged
    OutOfService --> Available: marked in service, no hold needed
    OutOfService --> OnHold: marked in service, hold needed
    Available --> Retired: retire
    OnHold --> Retired: retire
    OutOfService --> Retired: retire
    Retired --> [*]
```
 
```mermaid
stateDiagram-v2
    [*] --> Ready: reserve, free unit available
    [*] --> Waitlisted: reserve, no free unit
    Waitlisted --> Ready: unit freed, front of queue
    Ready --> Waitlisted: free units fell below holds
    Ready --> Fulfilled: checkout
    Ready --> Expired: hold window passes
    Waitlisted --> Cancelled: cancel
    Ready --> Cancelled: cancel
    Fulfilled --> [*]
    Expired --> [*]
    Cancelled --> [*]
```
 
Loan: Active → Returned, or Active → Unreturned → Returned. Renewal request: Pending → Approved or Denied.
 
## 9. Interfaces
 
Rules for all application operations:
* Every operation requires a session, except `registerPatron`, `login`, and the payment callback (which is signed). Callers: **P** = patron (own data only), **E** = employee.
* A patron without a signed waiver can call only `signWaiver` and `logout`.
* All traffic uses HTTPS (N9).
* Each operation is atomic and writes an audit entry (I18).
* A rejected operation changes nothing and returns an error code and a plain-language message.
* Two requests that conflict (for example, two scans of the same unit) are resolved by the database: one succeeds, the other is rejected with a conflict error (F7).
 
### 9.1 External Interfaces
 
| System | Direction | Operation | Input → Output | Rules |
|---|---|---|---|---|
| County Library API | Outbound, read-only | `validateCard` | card_number → valid, name, email, other borrower metadata | Called at registration and at every checkout eligibility check. Uses a request timeout (config). Never writes to county records (A2). |
| Email Service | Outbound, async | `send` | recipient, template, data → accepted or failed | Called only by the Notification Service. Failures are retried (F6). |
| Payment Processor | Outbound | `createPayment` | amount, idempotency key, return URL → payment reference, redirect URL | The processor handles all card input. The system never sees card data (A10). |
| Payment Processor | Inbound callback | `confirmPayment` | signed event: payment reference, result, amount → none | Signature is verified. Idempotent. Unknown or duplicate references are ignored and logged. |
| Barcode scanner | Local input | keyboard entry | barcode text → focused input field | Acts as a keyboard (A7). Manual entry is always available as a fallback. |
 
### 9.2 Application Operations
 
**Accounts**
 
| Operation | Caller | Input → Output | Rejected when |
|---|---|---|---|
| `registerPatron` | Public | card_number, password → patron, session | Card invalid, card already registered, county API down |
| `signWaiver` | P | waiver_version, signature → waiver_signed_at set | Already signed (no-op) |
| `login` | Public | card number and password (patron), or username and password (employee) → session | Bad credentials |
| `logout` | P, E | none → session ended | None |
 
**Catalog and inventory**
 
| Operation | Caller | Input → Output | Rejected when |
|---|---|---|---|
| `searchTools` | P, E | name, category, kit flag, availability → tool types with available count and waitlist length | None |
| `getToolType` | P, E | tool_type_id → details, kit contents, fee class, availability. Employees also see units and barcodes. | Not found |
| `addToolType` | E | type fields, units (id, barcode) → tool type, units Available | Duplicate id or barcode, missing fee class or replacement value |
| `addUnit` | E | tool_type_id, unit id, barcode → unit Available | Duplicate id or barcode |
| `updateToolType` | E | tool_type_id, fields → tool type | Not found |
| `flagOutOfService` | E | unit_id, description → open MaintenanceRecord | Unit Checked Out or Retired, empty description |
| `returnToService` | E | unit_id → unit Available or On Hold | Unit not Out of Service |
| `retireUnit` | E | unit_id → unit Retired | Unit Checked Out |
 
**Reservations**
 
| Operation | Caller | Input → Output | Rejected when |
|---|---|---|---|
| `reserve` | P, E (adds patron_id) | tool_type_id → Ready (hold started) if free units exceed Ready reservations, else Waitlisted | Patron already has an open reservation for the type, type has no non-Retired units |
| `cancelReservation` | P (own), E | reservation_id → Cancelled | Reservation not open |
| `listReservations` | P (own), E | optional tool_type_id → reservations with queue position and pickup deadline | None |
 
**Loans**
 
| Operation | Caller | Input → Output | Rejected when |
|---|---|---|---|
| `lookupPatron` | E | card number or name → patron, open loans, balance | Not found |
| `checkEligibility` | E | patron_id, id_shows_18_plus → pass or fail for each of the five checks (card valid, account and waiver, age 18 or older, fewer than 5 open loans, no unreturned tools or unpaid balance) | None (returns the result) |
| `checkout` | E | patron_id, barcode, duration_days (1 to `max_loan_days`) → loan | Any eligibility check fails, unit not takeable (see below) |
| `returnTool` | E | barcode, kit_complete, notes, optional out-of-service description → loan Returned, optionally unit Out of Service | Unit not Checked Out |
| `requestRenewal` | P | loan_id → RenewalRequest Pending | Not own loan, loan Unreturned or already renewed, waitlist not empty, request already pending |
| `listRenewals` | E | none → pending requests with waitlist counts | None |
| `decideRenewal` | E | request_id, approve or deny, reason (required on deny) → due date extended by `period_days`, patron emailed | Approve when any `requestRenewal` condition now fails (employee must deny) |
| `listLoans` | P (own), E | optional status → loans with days remaining and fees | None |
 
`checkout` takes any unit of the tool type that is Available or On Hold. It is rejected for a unit that is Checked Out, Out of Service, or Retired. Hold rules (§8.5):
* A patron with a Ready reservation for the type may take any free unit. The reservation becomes Fulfilled.
* A patron without one may take a unit only if free units exceed Ready reservations.
* The On Hold marker moves to another free unit if the scanned unit carried it.
 
**Fees and payments**
 
| Operation | Caller | Input → Output | Rejected when |
|---|---|---|---|
| `getFees` | P (own), E | patron_id → balance, fee per loan, payment history and receipts | None |
| `startOnlinePayment` | P | amount → Pending payment, redirect URL | amount ≤ 0 or > balance, a Pending payment already exists, processor down |
| `recordPayment` | E | patron_id, amount, method (Cash, Card, Check) → Completed payment | amount ≤ 0 or > balance, patron has a Pending online payment |
 
**Dashboard and reports**
 
| Operation | Caller | Input → Output | Rejected when |
|---|---|---|---|
| `getDashboard` | P | none → open loans with days remaining, reservations with queue position or pickup deadline, history, fees, balance | None |
| `runReport` | E | report name → rows and generation time | Unknown report name |
 
| Report | Columns |
|---|---|
| Currently checked out | Loan, patron, tool, barcode, checked-out date, due date |
| Overdue | Same as above, plus days overdue and fee accrued |
| In repair | Unit, tool, barcode, description, flagged by, flagged date |
| Most borrowed | Tool type, total loans (ranked, all time) |
 
### 9.3 Scheduled Jobs
 
All jobs are idempotent (A13).
 
| Schedule | Job | Action |
|---|---|---|
| Daily, shortly after midnight library time, in this order | 1. `markUnreturned` | Active loans past `due_date` become Unreturned. |
| | 2. `accrueFees` | Recompute `fee_accrued` for every Unreturned loan. |
| | 3. `expireHolds` | Ready reservations past `hold_expires_at` become Expired. Freed capacity goes to the next Waitlisted patrons. |
| | 4. `sendReminders` | Due-date reminder for loans due today. Overdue reminder for every Unreturned loan. |
| Every few minutes | `retryNotifications` | Resend Pending or failed emails, up to the retry limit. |
| Every few minutes | `reconcilePayments` | Check Pending payments older than the timeout with the processor. Complete or fail them. |
 
### 9.4 Internal Service Calls
 
| Call | Behavior |
|---|---|
| `Reservation.onCapacityChange(tool_type_id)` | Runs in the same transaction as any change to free units or Ready reservations. Called by Loan (return), Reservation (cancel), Scheduled Jobs (expiry), and the Application API after a Catalog change (flag, return to service, retire). First expires stale holds. Then starts holds for the head of the queue while free units exceed Ready reservations. If free units fall below Ready reservations, reverts the Ready reservation with the latest `created_at` to Waitlisted, repeating as needed. Re-marks On Hold units to match, through `Catalog.setStatus`. |
| `Catalog.setStatus(unit_id, status)` | The only way unit status changes. |
| `Fees.accrue(loan)` | Applies the fee formula (§8.4). Called by `accrueFees` and at return. |
| `Fees.allocate(payment)` | Splits a Completed payment across loans, oldest `due_date` first, up to each loan's unpaid fee. |
| `Notify.enqueue(type, patron_id, ref)` | Stores a Notification and returns at once. Delivery is asynchronous. |
 
## 10. Invariants
 
These hold after every committed operation. A change that touches several entities (for example unit, loan, and reservation at checkout) commits together or not at all. Numbers such as 5 loans, 14 days, 3 days, and $20 are the Config defaults (§8.2).
 
### Inventory and holds
 
| ID | Invariant | Source | Enforced by |
|---|---|---|---|
| I1 | A unit has exactly one status. A unit is Checked Out if and only if it has exactly one loan with status Active or Unreturned. | N5 | Partial unique index on `Loan(unit_id)` where status is not Returned. Unit and loan change in one transaction. |
| I2 | Unit IDs and barcodes are unique. | C19 | Primary key and unique constraint. |
| I3 | A unit is Out of Service if and only if it has exactly one open MaintenanceRecord. | C12 | Partial unique index on `MaintenanceRecord(unit_id)` where `cleared_at` is null. |
| I4 | Retired is final. A unit can be retired only when it is not Checked Out. | C13 | State check inside the transaction. |
| I5 | For each tool type, the number of On Hold units equals the number of Ready reservations. Ready reservations never exceed free units. | C7, C12 | `onCapacityChange` runs in the same transaction as every change that affects either count. |
| I6 | If a tool type has any Waitlisted reservation, none of its units is Available. | C7, C12 | Same as I5. |
 
### Loans
 
| ID | Invariant | Source | Enforced by |
|---|---|---|---|
| I7 | A patron has at most 5 open loans. A kit is one unit, so it counts once. | C3 | Patron row lock and count inside the checkout transaction. |
| I8 | A loan is created only if the patron has a signed waiver, the card is valid at that moment, an employee has seen ID showing age 18 or older, and the patron has no Unreturned loan and a balance of 0. Every loan records its checkout employee. | C1, C2, C6, C11 | Server-side gate in `checkout`. `checkout_employee_id` is not null. |
| I9 | `period_days` is between 1 and `max_loan_days`. A loan is renewed at most once, and the renewal adds `period_days` to `due_date`. Approval requires the loan to be Active (not Unreturned), not yet renewed, and its tool type to have no Waitlisted reservations. These are checked again at decision time. | C4, C5 | `period_days` is validated against `max_loan_days` at checkout. Transactional checks in `decideRenewal`. |
| I10 | A loan is Unreturned if and only if `returned_at` is null and today is after `due_date`. Returned is final. | C9 | Date comparison on every read, plus the daily job. |
 
### Reservations
 
| ID | Invariant | Source | Enforced by |
|---|---|---|---|
| I11 | Holds go to the Waitlisted reservation with the earliest `created_at` (then lowest `id`). | A14 | Ordered query with row lock inside `onCapacityChange`. |
| I12 | `hold_expires_at = hold_started_at + hold_window_days`. A Ready reservation past that time is treated as Expired immediately, even before the daily job runs. | C7 | `onCapacityChange` first expires stale holds. It runs before `checkout`, `reserve`, and the daily job. |
| I13 | A patron has at most one open (Waitlisted or Ready) reservation per tool type. | Proposed | Partial unique index on `Reservation(patron_id, tool_type_id)` where status is Waitlisted or Ready. |
 
### Fees and payments
 
| ID | Invariant | Source | Enforced by |
|---|---|---|---|
| I14 | `0 ≤ fee_paid ≤ fee_accrued ≤ fee_cap`. `fee_accrued` follows §8.4, never decreases, and stops changing when the loan is returned. | C10 | Fee function is pure and deterministic. Check constraints. |
| I15 | `daily_rate` and `fee_cap` are fixed at checkout. Later config or tool changes do not alter existing loans. | N8 | Values are copied onto the loan. |
| I16 | A payment's allocations sum to its amount. A payment never exceeds the balance when completed, so the balance is never negative. A patron has at most one Pending payment. Money is exact decimal USD. | N8, A15 | Checks in `recordPayment` and `startOnlinePayment`. Unique partial index on Pending payments per patron. |
| I17 | A payment is Completed only on processor confirmation (online) or employee entry (in person). Card numbers are never stored. Payment, PaymentAllocation, and AuditLog rows are never updated or deleted, except a Payment's status moving from Pending. | N12, N14, A10, A11 | Schema has no card fields. Database permissions block update and delete on these tables. |
 
### Security, audit, and configuration
 
| ID | Invariant | Source | Enforced by |
|---|---|---|---|
| I18 | Every checkout, return, renewal, payment, and status change writes an AuditLog entry with its actor, in the same transaction. | N14 | Written by the service that makes the change. |
| I19 | A patron can read and change only their own data. Employee operations require an employee session. | N11, C21 | Role check on every request. |
| I20 | A failed email never rolls back or blocks the transaction that caused it. | N7 | Notifications are queued and sent asynchronously. |
| I21 | Limits, periods, and rates come from Config, not from code. All dates and times use the library's time zone. | N19, A12 | Services read Config. Validation on config writes. |
| I22 | One patron account per library card number. | C1 | Unique constraint on `card_number`. |
 
## 11. Failure Modes
 
| ID | Failure | Behavior |
|---|---|---|
| F1 | County API down or times out | Registration and checkout are blocked with a clear message. Employees cannot override (A6). Returns, browsing, dashboards, inventory, and reports still work (N6). |
| F2 | County API says the card is invalid at checkout | Employee refuses the checkout. The patron's account is unchanged. |
| F3 | County API returns no usable email | Registration asks the patron to enter one (A9). |
| F4 | Payment processor down or payment declined | The payment is marked Failed. The balance is unchanged. The patron can retry or pay at the desk. |
| F5 | Payment callback lost, delayed, or repeated | Callbacks are signature-checked and idempotent, so repeats change nothing. `reconcilePayments` settles a Pending payment past the timeout by asking the processor. |
| F6 | Email service fails | The Notification is retried with backoff and logged. After the retry limit it is marked Failed. The transaction is unaffected (I20). The deadline still shows on the patron's dashboard. |
| F7 | Two requests change the same unit, reservation, or loan at once (two scans, or two patrons for the last unit) | One request wins in a database transaction with row locks. The other is rejected with a conflict error and the screen refreshes (I1, I5). |
| F8 | Barcode unreadable, scanner disconnected, or unit missing from the shelf | The employee looks up the unit by internal ID. A missing unit can be flagged Out of Service with a note. |
| F9 | Unit scanned for checkout is Checked Out, Out of Service, or Retired, or no free unit exists beyond holds | The scan is rejected with the reason. |
| F10 | A free unit is flagged Out of Service or retired, leaving fewer free units than Ready reservations | The hold marker moves to another free unit if one exists. Otherwise the Ready reservation with the latest `created_at` returns to Waitlisted and keeps its queue position (C12). The patron's dashboard shows the change. |
| F11 | Hold not picked up within the hold window | The reservation becomes Expired. The next Waitlisted patron gets the hold. If none, the unit returns to Available. |
| F12 | Waitlist grows after a renewal request is submitted | Approval re-checks the waitlist (I9). The employee must deny. |
| F13 | Tool never returned | The loan stays Unreturned. The fee stops growing at its cap. The patron stays blocked until the tool is returned and the balance is paid. The unit stays Checked Out. |
| F14 | Tool returned late | The return completes. Accrued fees stay on the account and stop growing (I14). |
| F15 | Daily job missed, delayed, or run twice | Rerun it. Unreturned status, fees, and hold expiry come from timestamps, so a late run does not lose accruals or let a rule be broken. Reminders are deduplicated per day. Reminders for missed days are not resent. |
| F16 | Library hours wrong or missing | Date overrides fall back to the weekly hours. If neither exists, the grace period falls back to one calendar day and an alert is logged. Employees can correct the hours. Fees are recomputed and the correction is audited. |
| F17 | Duplicate or oversized payment | Rejected. A second online payment cannot start while one is Pending. In-person recording is blocked while an online payment is Pending, so a balance can never be overpaid (I16). |
| F18 | Session expires mid-operation, or a patron leaves a library computer signed in | Server-side timeout. The operation is rejected, nothing is saved, and the user logs in again (N10). A logout button is always visible. |
| F19 | A patron requests another patron's data or calls an employee operation | Rejected and logged (I19). |
| F20 | Database unavailable | All operations fail with a service-unavailable error. No partial changes are saved. |
| F21 | Database restored from the daily backup | Changes since the backup are lost. Staff reconcile unit status by scanning barcodes, and payments are reconciled against processor records (N21). |
| F22 | Invalid or missing config value | The system refuses to start, or rejects the config change. It does not fall back to hard-coded values (N19). |
| F23 | A patron with a Ready hold becomes ineligible before pickup (unreturned tool, unpaid balance, or invalid card) | Checkout is refused (I8). The hold is not cancelled. It expires normally and the next patron gets it (F11). |
 