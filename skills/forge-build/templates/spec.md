---
pipeline: forge
client:
engagement:
stage: 5-spec
status:
iteration: 1
next_stage: 5b-validate-spec
problem_card:
---
# System Spec: [Client] — [Engagement]
*Built on framework v[N] + context pack v[N] + reference architecture. Every module cites its source.*

## 1. System overview
(one paragraph; which framework method-steps this system implements)
## 2. Module breakdown
| Module | Purpose | Framework step | Rules implemented (IDs) | Golden cases exercised |
|--------|---------|----------------|--------------------------|------------------------|
## 3. Data requirements (from Context Pack data dictionary — cite field IDs)
## 4. Business rules implementation map
| Rule ID | Type | Where implemented (module/layer) | HITL? |
|---------|------|-----------------------------------|-------|
## 5. Integrations (destination systems, exact doc types/fields; file storage; auth)
## 6. Human-in-the-loop touchpoints (from framework thresholds — concrete mechanisms)
## 7. Non-functional: roles & permissions, audit log, backup, data retention
## 8. Migration plan (legacy sources inventory → cutover decision → reconciliation method)
## 9. ADRs (one page each, appended: decision, alternatives, trade-offs, consequences)
## 10. Out of scope (carried from proposal verbatim)
