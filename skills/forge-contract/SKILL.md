---
name: "forge-contract"
description: "FORGE Contract Builder — writes and maintains the CONTRACTS.md that defines modules, owners, data shapes and seams between them. Use after a spec/schema exists, before a module build, or to audit drift."
---

# FORGE Contract Builder

Purpose: stop silos. Every app gets ONE contracts file that says which module owns what and how modules talk. Claude loads this file plus one module, never the whole codebase.

## Modes

### 1. BUILD (new app or new module)
Inputs: 05-spec, 06-schema (or Supabase project), repo tree.
1. List modules. For each: name, one-line purpose, owner (a named person), status.
2. For each table/entity: ONE writer module. Everyone else reads through a declared interface (view, RPC, API route). No direct cross-module writes.
3. For each interface: name, inputs, outputs (field names + types), who consumes it, error cases.
4. Shared vocabulary: enums, statuses, ID formats, date/currency conventions. Defined once here.
5. Events/handoffs: what one module emits that another reacts to.
6. Open seams: anything unowned. List explicitly; do not guess.
Output: CONTRACTS.md at repo root (target under 300 lines) + a one-line entry in EDT-BRAIN.

### 2. BRIEF (before building a module)
Produce a one-page context pack for ONE module: its contract section, the interfaces it consumes, the interfaces it exposes, shared vocabulary it touches. Nothing else. This is what the builder (human or Claude) loads.

### 3. AUDIT (existing or drifting app)
Compare CONTRACTS.md to reality: Supabase schema (tables, columns, RLS), routes, and imports between modules. Report: undeclared cross-module reads/writes, tables with 2+ writers, interfaces whose shape changed, modules with no owner. Rank by risk. Propose edits; never auto-edit.

### 4. UPDATE (build close / seam check)
After any build: did any interface, table, enum or event change? If yes, edit CONTRACTS.md, bump the version, list affected consumers, and flag consumers that need rework. If no, write "no contract change" in the build review.

## Rules
- Single writer per table. Non-negotiable.
- A breaking change needs: version bump, consumer list, migration note.
- Plain language first, so non-coders (ops, IE) can read and write it. Code snippets only for field shapes.
- Do not invent. Unknowns go under Open seams.
- Log each run to EDT-BRAIN build_reviews with a self-score and what was learned.

## Gate (blind check, run by forge-validator style agent)
Given only CONTRACTS.md and the schema: every table has exactly one writer; every consumed interface is declared; every module has an owner; no undefined shared terms. Fail = fix before any module build starts.

## CONTRACTS.md template
- Version / date / owner
- Modules (table: name, purpose, owner, status)
- Data ownership (table: entity, writer module, readers via what)
- Interfaces (per interface: name, in, out, consumers, errors)
- Shared vocabulary
- Events and handoffs
- Open seams
- Change log (version, what changed, consumers affected)