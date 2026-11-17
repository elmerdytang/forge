---
pipeline: forge
client:
engagement:
stage: 7a-build-plan
status: PASS | FAIL | NEEDS_HUMAN
iteration: 1
next_stage: 8-build
problem_card: ./01-problem-card.v<N>.md
spec: ./05-spec.v<N>.md
schema: ./06-schema.v<N>.md
---

# Build plan

Derived from the spec and schema. It decides nothing new. Anything they leave
open is listed under Blocking questions and the status is `NEEDS_HUMAN`.

## Coverage table

Every spec module and every rule ID appears here with at least one task.

| Spec section / rule ID | Task ids | Golden cases that prove it |
|---|---|---|
|  |  |  |

## Tasks

Order tasks so each one leaves the system working. One task is one sitting of
work: one rule, one screen, one migration source. If a task needs the word
"and" to describe it, split it.

### T01 — <short name>

- **Stage:** payments | migration | UI
- **Depends on:** <task ids, or none>
- **Serves:** <spec §, rule IDs>
- **Files:** <exact paths to create or change>
- **Interface:** <names, signatures, table/column names, route — the things a
  second agent must match exactly>
- **Test first:** <the test to write, the golden case or rule it encodes, and
  the expected value copied from the golden dataset or rules catalog>
- **Done when:** `<command>` → <expected output>

### T02 — ...

## Blocking questions

<anything the spec, schema or golden dataset does not answer. Empty if none.>

## Not in this plan

<work the spec assigns to a later step (go-live, hypercare), so nobody builds it early>
