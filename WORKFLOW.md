# The Complete FORGE Workflow — Start to Finish

One engagement, end to end: from a client's first complaint to a delivered,
supported system that makes the next build cheaper. Roles: **You** (founder),
**Client**, **Agents** (autonomous), **Validators** (blind), **Gates** (human).

---

## PHASE 0 — Intake (before the pipeline)

**Trigger:** a prospect describes a pain, or you spot one worth solving.

1. Record the discovery conversation (Fathom / recording). Thoroughness here is
   leverage everywhere downstream — the transcript is behavioral evidence.
2. Collect whatever exists: sample spreadsheets, SOPs, screenshots, exports.
3. Start the run: `/forge <client> — <problem in 2-3 sentences>` and hand over
   the material. Engagement folder + registry row created automatically.

**Your time: ~15 minutes beyond the meeting you were having anyway.**

---

## PHASE 1 — FORGE Discovery (Problem Card FREE — it's the sales asset; the rest paid)

```
F  Problem Agent   → 01-problem-card      root cause (5 whys), pain in ₱/hours,
                                          outside-in research, KPIs, out-of-scope
        ▼
   GATE A (you)    "Is this the real problem?" — 30 seconds. Sign or correct.
        ▼
O  Context Agent   → 02-context-pack      rules catalog (5 types, every rule
                                          CONFIRMED/INFERRED/UNKNOWN + cited),
                                          data dictionary, edge cases,
                                          GOLDEN DATASET (10-20 real cases with
                                          accepted answers), open questions
        ▼
R  Validator V1    context vs ORIGINAL problem card — fail → loop (max 3)
        ▼
   Client SME sign-off (~30 min)  client confirms their own rules — fidelity
                                  against reality + contractual responsibility shift
        ▼
G  Framework Agent → 03-framework         industry acronym (BUILD/STORY family),
                                          principles + method layers, HITL
                                          thresholds, TRACEABILITY MATRIX
        ▼
   Validator V2    framework vs ORIGINAL problem card; matrix checked mechanically
```

**Commercial split:** Stage F + Gate A are FREE — the Problem Card is the pitch
(a quantified diagnosis of their business). The proposal is generated right after
Gate A, priced on the quantified pain + module catalog with stated assumptions
and a re-price clause. Context pack, golden dataset, and framework run AFTER
signature — the human-heavy work never happens unpaid, and the framework IP goes
only to signed clients. Giving more away free = an explicit reference exchange
(logo/case study/referrals), never a silent discount.

---

## THE COMMERCIAL HINGE

```
   CFO Agent       → 04-proposal          price anchored to quantified pain,
                                          payment schedule, timeline with CLIENT
                                          obligations, ACCEPTANCE CRITERIA
                                          (golden replay + KPIs — agreed NOW,
                                          while cheap), warranty definition,
                                          change-order rule (Re-frame = priced
                                          variation order)
        ▼
   CLIENT GATE     signature = Contract 2. No signature, no spec.
                   The commercial firewall: never finance the client's
                   decision with your build labor.
```

---

## PHASE 2 — Build (Contract 2)

```
   CTO Agent       → 05-spec + ADRs       starts from the REFERENCE ARCHITECTURE
                                          (catalog of confirmed components),
                                          specifies the delta; enforces
                                          Design→Schema→Build→Audit→Document→Ship
        ▼
   Validator V4    spec vs framework + problem card (orphan modules/requirements)
        ▼
   GATE C (you)    ADRs only, with CFO cost note per ADR — 10 minutes.
                   Architecture is a founder call; the rest is delegated.
        ▼
   Data & Logic    → 06-schema + rules    schema from the data dictionary AND
   Engineer                               business-rules implementation (thresholds
                                          as config); golden-case coverage self-test
        ▼
   Validator V5    schema vs spec + golden coverage
        ▼
   ┌─ Migration Agent → legacy ingest + RECONCILIATION REPORT (legacy totals =
   │                    migrated totals; golden cases survive intact)
   └─ UI/UX Agent    → workflow-first screens (framework method steps, not
                       database shape); golden-case walkability self-check
        ▼
   Local deploy
        ▼
   Debugger visual sweep   screenshots per module × state × viewport, reviewed
                           against the visual checklist; findings → bug queue;
                           post-Gate-D screenshots become the pixel-diff baseline
        ▼
   → 08-uat-script         generated from golden cases: smoke → golden replay
                           (expected answers printed per step) → edge cases →
                           failure paths → migration verification
        ▼
   GATE D (you)    run the script checkbox by checkbox. Failures → bug reports
                   → Debugger triage (reproduce → classify DEFECT/GAP/ENHANCEMENT
                   → attribute stage) → FIX GATE (you approve each fix, batched)
                   → implement → verified by repro case + golden replay
        ▼
   Client walkthrough      sections A-C of the same script, together
        ▼
   ACCEPTANCE      certificate pre-filled from the proposal's criteria.
                   Client signs — second and last client signature.
                   Checklist, not negotiation: they agreed to this bar at
                   proposal time, and their own historical cases just passed.
```

---

## PHASE 3 — Support (post-go-live)

- The delivered app ships with an in-app **bug report module** (+ automatic error
  capture). Reports → Debugger triage → your Fix Gate → fix → verify.
- **Classification decides cost:** DEFECT (violates signed spec) = warranty, yours.
  GAP (spec never covered it) = Re-frame Event, priced variation order, client's.
  ENHANCEMENT = quoted. Enforced from the signed proposal, not from memory.
- Every confirmed bug's repro case joins the golden dataset **permanently** —
  a fixed bug can never silently return. Fixes re-run the visual pixel-diff.

---

## PHASE 4 — Compounding (what makes build #5 cost half of build #1)

1. **Extraction pass** (CTO agent, retrospective mode): proven components flip
   PROPOSED → CONFIRMED in the reference architecture; new patterns added; defect
   patterns become prompt fixes for the responsible agents. Module catalog updated.
2. **Stage scorecard** reviewed (after 3-4 runs, not before): first-pass rates,
   loops, CONFIRMED ratio, golden-replay rate, cost per run, defect attribution.
   Weak stage = fix that agent's prompt, evidenced by data.
3. **Autonomy ramp:** a stage graduates (loses its human check) after N clean
   cycles AND clean spot-checks. Ceiling ~95%: Gates A and B/D stay human forever —
   interventions are the drift-detection signal, and accountability is not
   delegable.
4. **Reference-case replication:** the Problem Agent's research already flagged
   how many companies share this pain. The delivered build + its framework =
   the pitch for the next client in the vertical. The catalog's maturity map
   prices it: confirmed modules fixed-price, new modules co-funded.

---

## Your total touchpoints per engagement

| # | Touchpoint | Time |
|---|-----------|------|
| 1 | Record discovery, start `/forge` | ~15 min |
| 2 | Gate A — problem sign-off | 30 sec |
| 3 | Blocking questions relay (if any) | minutes |
| 4 | Deliver proposal, obtain signature | a meeting |
| 5 | Gate C — ADR review | 10 min |
| 6 | Gate D — run UAT script + Fix Gate approvals | 1-2 hrs |
| 7 | Client walkthrough + acceptance | ~1 hr |
| 8 | Commit the extraction-pass diff | 5 min |

Everything else — research, context extraction, validation loops, framework
generation, spec, schema, migration, UI, visual QA, bug triage — runs without you.
