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

<!-- Sections 11 to 18: a developer must be able to build from this document alone.
Scale to size: a small project may answer a section with "Not needed: <reason>". Never delete or leave one blank.
In the client's copy, keep test results and version history out of the main text. -->
## 11. Tech stack and language (language, framework, database, hosting, versions; why, and what it costs to run)
## 12. Screens and flows
Mockups: <link to 05b-screens, one per menu item> · Brand standards: <link, or the stated default>
Menu: collapsible sidebar on the left. Items in order: <list>

| Screen (address) | Who opens it | Shows | Charts, and the question each answers | Can do | Refuses, and what it says |
|------------------|--------------|-------|---------------------------------------|--------|---------------------------|

(then the main journeys, step by step, per role)
## 13. Server functions
| Function | Who may call it | Input and limits | Result | Errors |
|----------|-----------------|------------------|--------|--------|

(also jobs, downloads, messages sent, and any public API)
## 14. Calculation rules (every formula, rate, rounding and limit, each with its source; at least one worked example per calculation, checked by hand or by running it)
## 15. Data schema (tables, columns, types, allowed values, keys, links, who may read and write; a draft until `06-schema` passes V5, then replaced by it)
## 16. Not built yet (one entry per piece: what, who uses it, screen, data, rules, done when, waits for; "specified" is not "approved to build")
## 17. Setup, running and testing (install, settings, update, backup and restore, monitoring, expected size, what is tested and what is not)
## 18. Open questions
| Question | Who answers | What it blocks | Suggested answer | In force today? |
|----------|-------------|----------------|------------------|-----------------|

(a blocking UNKNOWN stays open: a suggested answer is never treated as confirmed)
