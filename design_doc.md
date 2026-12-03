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

## 5. Assumptions

## 6. Non-Functional Requirements

## 7. Component Diagram and Description

## 8. Data Model

## 9. Interfaces

## 10. Invariants

## 11. Failure Modes
