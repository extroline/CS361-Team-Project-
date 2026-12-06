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
* Tools that arent checked out are either "ready to borrow" or "in maintenance". Employees can mark a tool out of service with a description of the problem. This does not change the waitlist, but the tool can't be borrowed until it is availible again.
* Tools are marked unreturned when they pass the due date. Late fees have a 1-day grace period, then a $1-3/day fee. Fees are capped at $20 or the tool's replacement value, whichever is lower. The patron can't borrow again until the balance is resolved.
## 2. Actors
| Actor |Role |
|---|---|
| **Patron** | Registers, browses and searches tools, reserves tools or joins waitlists, views dashboard , requests renewals, and pays fees . |
| **Library Employee** |Verifies eligibility and processes checkouts and returns. Approves or denies renewals, manages inventory and reservations, tracks unreturned tools, records in-person payments, and runs reports. |
| **Library API** |  Validates library cards and returns borrower info . |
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
| C12 | A patron with an unreturned tool or unresolved balance cannot borrow more tools. |
| C13 | Out-of-service status does not change the waitlist. Holds start only when a tool is in service and available. |
| C14 | A checked-out tool cannot be retired until it is returned. |

### Technical
| ID | Constraint |
|---|---|
| C15 | The system is a web application. No native mobile apps and no kiosk software. |
| C16 | The site must be mobile-friendly and usable on library computers and personal devices. |
| C17 | It is a standalone site and inventory system, separate from the county's book website and library management system. |
| C18 | Library card validation and borrower metadata come from the county library's existing API. |
| C19 | No existing tool database exists. The team must create one. |
| C20 | Each physical tool has a unique internal ID and a barcode. |
| C21 | One location only. No multi-branch inventory or transfers. |
| C22 | Two roles only: patron and employee. All employees have identical access. |
| C23 | Online fee payment requires a third-party payment processor. |
| C24 | Email is the only notification channel. |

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
| N20 | Scalability | Handles the single-location data volume in A16 without redesign. |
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

## 9. Interfaces

## 10. Invariants

## 11. Failure Modes
