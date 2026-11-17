---
pipeline: forge
client:
engagement:
stage: 12-turnover
status:
iteration: 1
next_stage: 13-hypercare
problem_card:
---
# Turnover record: [Client] — [Engagement]
*The client owns and can run this system without us. A system on the builder's
accounts is a dependency neither side wants. Never write a secret's VALUE in
this file: record where it is kept and who holds it.*

## 1. Accounts (all in the client's name)
| Service | What it is for | Account owner (client) | Billing on client's card? | Our access (role) | Access removed on |
|---------|----------------|------------------------|---------------------------|-------------------|-------------------|
| Domain / DNS | | | | | |
| Hosting | | | | | |
| Database | | | | | |
| File storage | | | | | |
| Code repository | | | | | |
| Email / SMS / messaging | | | | | |
| Payment provider (UBP etc.) | | | | | |
| AI / API providers | | | | | |

## 2. Secrets
| Secret (name only) | Used by | Stored in (client's secret store) | Holder (client) | Rotated at turnover? |
|--------------------|---------|-----------------------------------|-----------------|----------------------|
(every key the builder ever saw is rotated at turnover, or listed here with the reason it was not)

## 3. What was handed over
| Item | Location | Version |
|------|----------|---------|
| Source code | | |
| Database schema + migrations | | |
| Signed spec and ADRs | | |
| Rules catalog and golden dataset | | |
| UAT script and acceptance certificate | | |
| Runbook: deploy, backup, restore | | |
| Migration reconciliation report | | |
| User guide per role | | |

## 4. Running costs (client pays these directly)
| Service | Plan | Monthly (PHP) | Renews | What happens if unpaid |
|---------|------|---------------|--------|------------------------|

## 5. People
| Role | Client person | Can do | Trained on |
|------|---------------|--------|------------|
| System owner (decides changes) | | | |
| Admin (users, config, thresholds) | | | |
| First contact for bugs | | | |

## 6. Support after turnover
- Warranty window and what it covers: [from proposal §6]
- How to report a bug: [in-app module / contact]
- Retainer terms, if any: [from proposal §4]
- Our remaining access, why, and when it ends: [ ]

## 7. Known limits and open items
(anything deferred at the Fix Gate, known gaps, things the client should watch)

Handed over by (Provider): ______ Date: ______
Received by (Client): ______ Date: ______
