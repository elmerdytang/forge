---
name: "forge-marketing"
description: "Campaign-build playbook for the 9-step sales and marketing framework, run by forge-cmo with blind validator gates M1–M3."
---

This is the campaign-build PLAYBOOK. `forge-cmo` is the orchestrator: it runs
this playbook in Mode A (Build) and Mode C (Outcome), spawns the blind
validator (`forge-marketing-validator`) at each gate, and dispatches the crew
(`forge-crew-content`, `forge-crew-ads`, `forge-crew-community`). If invoked
directly, route through `forge-cmo`. `forge-cfo` may be consulted for Step 6
economics.

## Inputs
- The **venture profile** (ICP, offer, red lines, budget cap, approvers, data
  sources). Never invent venture facts; missing = UNKNOWN.
- The founder's campaign request (via the CMO).

## Folder per campaign
`campaigns/<venture>-<yyyymm>-<slug>/` with numbered artifacts:
00-campaign-card · 01-target-market · 02-messaging · 03-channel ·
04-lead-capture · 05-nurture · 06-conversion · 07-execution · 08-ltv ·
09-referral · 10-launch-pack · 11-outcome · gates/M1.v*.yaml, M2, M3.
Revisions are versioned (`02-messaging.v2.md`); never overwrite a gated version.

## Step 0 — Campaign Card (the baseline every gate checks against)
Objective (one sentence, one number) · venture · product/offer · dates ·
budget and hard cap · primary KPI + the 9 step KPIs (each: definition, source,
baseline or "baseline in weeks 1–4") · economics guardrail (max CAC = unit
gross margin × allowed share, or UNKNOWN) · red lines (copied from profile) ·
approvers · blocking UNKNOWNs.
The founder approves the card before Step 1. The card is frozen; changing it
requires a new card version and re-running every gate already passed.

## The 9 steps (each artifact: input → activity → output → KPI → self-check)

Before drafting any step artifact, read that step's entry in the **Step Field
Guide** at the end of this playbook. Use its Activities as the activity
checklist, its Gate as the exit condition, and its Common mistakes as extra
self-checks. The KPI names below and in the Field Guide are the same; the
Campaign Card must use them.

1. **Target Market** — one primary segment: who, trigger moment, pain, current
   alternative, where they gather, disqualifiers. KPI: ICP-fit %.
   Self-check: could a stranger pick this person out of a crowd?
2. **Messaging (incl. Offer)** — offer stack (price, terms, risk reversal,
   reason to act now that is TRUE), core message, 5 hooks, proof points with
   sources. KPI: hook rate / CTR.
   Self-check: every claim sourced; nothing crosses a red line; the offer
   matches the profile's price list.
3. **Target Channel** — channels ranked by where Step 1's segment actually is;
   budget split within the cap; why each channel. KPI: cost per qualified lead (ICP-fit leads only) by channel.
   Self-check: budget sums ≤ cap; no channel without a reason from Step 1.

→ **GATE M1 (Aim).** CMO spawns validator with: Campaign Card + 01–03. Stop until PASS.

4. **Lead Capturing** — every CTA → capture point → CRM field mapping (source,
   ICP tag). KPI: engagement → lead %.
5. **Lead Nurturing** — response SLA, follow-up cadence, templates (marked tier),
   handoff rule to sales. KPI: speed-to-lead; lead → qualified/booked %.
6. **Sales Conversion** — conversion event (demo, call, checkout), script
   outline, objection map, close owner. KPI: conversion % and CAC vs guardrail.
7. **World Class Execution** — delivery promise, SLA, owner, complaint path.
   KPI: on-time-in-full %, 5-star rate (top-box CSAT: % rating 5/5).
8. **Customer LTV** — the next purchase (consumable, upgrade, service), timing,
   trigger. KPI: repeat % within the profile's repeat window (default 90 days;
   event and annual-purchase businesses usually 12 months). Drafted by
   `forge-crew-ltv`.
9. **Referrals** — when and how to ask, the incentive (within red lines), how
   referred leads are tagged. KPI: % new leads from referral.

10. **Launch Pack** — task list grouped by crew skill (`forge-crew-content`,
    `forge-crew-ads`, `forge-crew-community`) or named human owner, each with
    tier and approver; tracking test results (a test lead travelled CTA → CRM
    with correct source tag); week-1–4 scorecard template including the seat
    scorecard (CMO + each crew skill's approval log).

→ **GATE M2 (Pre-spend).** CMO spawns validator with: Campaign Card + 01–10.
   No money is spent and nothing is published before M2 PASS **and** the
   approver's sign-off. Budget or offer changes still go to the founder (Tier 2).

11. **Outcome (day 30, or the card's review date)** — actuals vs each KPI,
    guardrail result, data-quality notes, recommendation: SCALE / FIX (name the
    step) / KILL.

→ **GATE M3 (Outcome).** CMO spawns validator with: Campaign Card + 11 + scorecard data.

## Gate protocol
- The validator is always a separate agent receiving ONLY: the Campaign Card,
  the artifacts under review, the checklist name (M1/M2/M3), and the venture
  profile. Never the generator's reasoning or draft history.
- On FAIL: fix only what the blocking findings name, bump versions, re-submit.
- **Max 2 FAILs per gate.** A third means the problem is upstream (usually the
  Campaign Card or Step 1): stop and escalate to the founder with the findings.
- Record each verdict in `gates/`.

## Disciplines
- Validate against the ORIGINAL Campaign Card, never against a later step.
- Counts before rates at low volume; say when a sample is too small.
- No autonomous spend, publishing, or customer contact. The CMO plans; humans
  approve; the crew executes.
- Venture-agnostic: all specifics come from the profile and card, so this
  playbook runs unchanged for clients.
- **Diagnosis rule:** when results are bad, name the upstream-most step whose
  KPI is RED and fix that one first. Never optimize a later step while an
  earlier one is broken.

## Step Field Guide

The practical how-to for each step. Used (a) by the CMO and crew when drafting
step artifacts, (b) by the validator as extra checks, and (c) when the founder
asks the CMO to coach or train humans on a step. In coaching use, explain the
step's job, walk the Activities, give the KPI with how to measure it, the Gate,
and the Common mistake, and end with an exercise on the trainee's own venture.
Examples must come from the venture profile, never invented.

**Phases:** Aim = Steps 1–3 (Gate M1) · Capture = Step 4 (Gate M2 before spend)
· Convert = Steps 5–6 · Grow = Steps 7–9 · Outcome = Gate M3 at day 30.

### 1. Target Market — decide exactly who we sell to
- Activities: study the best 10 customers (who, problem, why bought, what
  almost stopped them); write a one-line buyer profile (who + situation +
  want + constraint); list pains, wants, objections in the buyer's own words;
  name who we are NOT targeting.
- KPI: lead fit rate = % of new leads matching the profile, tagged by sales
  with 2–3 qualifying questions.
- Gate: profile written, checked against real customers, owner-approved.
- Common mistakes: "everyone can use this"; a profile built from opinion, not
  from actual customers.

### 2. Messaging — say what they want to hear, in their words
- Activities: pull exact customer language from Step 1; write one core promise
  ("We help [buyer] get [result] without [pain]"); build 3–5 angles (pain,
  dream outcome, proof, demo, objection-buster); one hook per angle (first
  line / first 3 seconds); "So what?" test on every line.
- KPI: link CTR; for video, hook rate (% watching past 3 seconds).
- Gate: promise + 3+ angles, all claims true and sourced, within red lines.
- Common mistakes: features in the hook instead of benefits; invented
  testimonials or fake urgency.

### 3. Target Channel — be strong where the buyer already is
- Activities: list where the buyer gathers and buys; sort by intent (demand
  capture = already searching vs demand creation = not looking yet); score each
  1–5 on buyer presence, format fit, cost, team capacity; pick 1 main + 1 test
  channel (~80/20 budget); adapt format per channel, keep the promise.
- KPI: cost per qualified lead by channel = spend ÷ leads passing the Step 1
  fit check. Judge a channel only after ~1 month of data.
- Gate (M1 Aim): buyer + message + channel align.
- Common mistakes: trendy or copycat channels; spreading a small budget across
  many channels so none learns.

### 4. Lead Capturing — turn attention into a contact in the CRM
- Activities: choose the capture point (chat, instant form, landing page,
  offline QR/tablet) by buyer intent; give a reason to reach out (lead magnet);
  ask only name + contact + 1–2 fit questions; auto-route to CRM with a source
  tag; set speed-to-lead (owner, time, first message); test with a fake lead.
- KPI: lead capture rate = leads ÷ clicks/visits/chats started. Secondary:
  average first-response time.
- Gate (M2 Pre-spend): test lead arrived tagged, notification fired, named
  reply owner.
- Common mistakes: buying traffic before capture works; slow replies.

### 5. Lead Nurturing — move interested → ready to talk
- Activities: fast, personal first reply with one forward-moving question;
  sort hot / warm / cold; cadence for warm leads (e.g., Day 0-1-3-7-14-30)
  where every touch adds value (objection answered, customer result, payment
  math, demo invite); nurture on the channel they came from; log every touch;
  after the cadence, move silent leads to a periodic broadcast.
- KPI: lead-to-appointment rate = % of leads booking a demo/call/visit.
  Secondary: % of leads that received every planned touch.
- Gate: written cadence + templates; every warm lead has an owner and next date.
- Common mistakes: one follow-up then silence; empty "any update?" messages.

### 6. Sales Conversion — turn the conversation into a paid order
- Activities: prep from CRM notes; ask before showing (goal, situation,
  blocker); demo the result, not the features; prepared answers to the top 5
  objections; simple offer (one price, an affordable payment option, a TRUE
  reason to decide now); ask for the sale; log won/lost WITH reason.
- KPI: close rate = orders ÷ sales conversations. Secondary: cost per sale vs
  profit per sale (the CAC guardrail).
- Gate: script, objection sheet, offer exist; every lost deal has a reason.
- Common mistakes: jumping to features and price; accepting "I'll think about
  it" without finding the blocker.

### 7. World Class Execution — deliver what we promised, or better
- Activities: list every promise made (date, inclusions, warranty, support);
  map the post-payment journey (confirmed → prepared → delivered → onboarded →
  checked on); define "great" with a time at each stage; SOP + owner per
  handoff; one small "wow" moment; fast, owned problem resolution.
- KPI: 5-star rate = % rating 5/5 on a one-question survey 1–3 days after
  delivery. Secondary: as-promised rate (on time, complete, no defects).
- Gate: post-sale SOP with owners; every customer asked for a rating.
- Common mistakes: going quiet after payment; no owner for the sales →
  delivery handoff.

### 8. Increase Customer LTV — sell again to happy customers
- Activities: "next buy" list per product (consumables, add-ons, upgrades,
  repeat occasions); time offers to the customer's moment; store dates and
  purchase data in the CRM for automatic reminders; a reason to return (perk,
  member price, early access, community); bundle at point of sale; check in
  before selling.
- KPI: repeat purchase rate within a set window (90 or 180 days). Secondary:
  revenue per customer per year.
- Gate: next-buy list exists; reminders run from the CRM, not memory.
- Common mistakes: all budget on new customers; selling again before a good
  Step 7 experience.

### 9. Generate Referrals — turn customers into the sales team
- Activities: ask at the right moment (after a 5-star, repeat buy, or praise);
  specific ask ("one person who…"); make it easy (forwardable message, personal
  code/link, shareable result); two-sided reward within red lines, paid
  reliably; recruit referral partners who already serve the buyer; thank every
  referrer; tag source = Referral + referrer in the CRM.
- KPI: referral share of new customers. Secondary: % of customers who referred
  at least one person.
- Gate: offer + ask script + tracking tag exist; every 5-star customer is asked.
- Common mistakes: waiting for referrals to happen; paying rewards late.
- Loop: top referrers usually match the ideal buyer — feed them back into Step 1.