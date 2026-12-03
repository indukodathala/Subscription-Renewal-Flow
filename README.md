# Subscription Renewal Follow-up Automation using Scheduled Flow

A Salesforce project built with a **Schedule-Triggered Flow** (no code).

## Problem Statement
Subscription-based sales teams forget to follow up on expiring contracts until after the customer cancels.

## Solution
A daily Scheduled Flow checks every **Activated** Contract. When a contract is close to expiry, the Flow automatically creates a follow-up **Task** for the contract owner and updates the contract's **Renewal Status**, so no renewal is missed.

## Tools Used
- Salesforce Developer Edition org
- Flow Builder (Schedule-Triggered Flow)
- Contract object with custom fields

## Components
| Component | Details |
|---|---|
| Formula field | `Days to Expiry` (Number) = `EndDate - TODAY()` |
| Picklist field | `Renewal Status`: Not Started, Task Created, Email Sent, Manager Alerted, Renewal Opp Created |
| Flow | Subscription Renewal Flow (runs daily at 2:00 AM) |

## How It Works
1. **Start:** runs daily on Contract records where Status = Activated.
2. **Decision (30 Days):** Days to Expiry <= 30 AND Renewal Status does not equal Task Created.
3. **Create Records:** creates a Task "Follow up on expiring contract" assigned to the contract owner and related to the contract.
4. **Update Records:** sets Renewal Status = Task Created, so the same task is not created every day.

## Screenshots
**Flow canvas**
![Flow canvas](screenshots/1-flow-canvas.jpg)

**Decision outcome conditions**
![Decision](screenshots/2-decision-outcome.jpg)

**Create Task element**
![Create Task](screenshots/3-create-task-element.jpg)

**Test contracts (all Activated)**
![Contracts](screenshots/4-test-contracts.jpg)

**Result: task created on contract 00000102**
![Result](screenshots/5-contract-task-created.jpg)

**Debug run completed**
![Debug](screenshots/6-debug-run.jpg)

## Test Result
Contract 00000102 (29 days to expiry) met the 30-day condition. The Flow created the task "Follow up on expiring contract" and set Renewal Status to Task Created.

## Future Enhancements
- 60-day path: email reminder to the owner
- 90-day path: early follow-up task
- Manager alert and auto-created Renewal Opportunity
- Dashboard of upcoming renewals

## Author
Kodathala Indu
