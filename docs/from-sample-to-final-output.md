# From Sample Input to Final Output — Step-by-Step Transformation

This document shows exactly how the raw sample data became the final CRM-ready
output. Follow along with the two Excel files:

- **Input:** [`sample-data/sample_input.xlsx`](../sample-data/sample_input.xlsx) — the raw,
  unprocessed account list (120 anonymized companies, Company 001–120).
- **Final output:** [`sample-data/crm_simulation_final_output.xlsx`](../sample-data/crm_simulation_final_output.xlsx) —
  the CRM simulation workbook built from the live 50-row Clay run.

> All data is anonymized sample data. Companies are "Company 001–120", contacts
> are synthetic, and every email is on an `example.com` domain (simulated, not
> verified real addresses). This is a portfolio build, not production data.

## What the input looks like

In `sample_input.xlsx`, sheet **`CRM_Simulation`** holds one row per account
with CRM-style fields — `Company_ID`, `Company_Name`, `Contact_Name`,
`Contact_Email`, `Contact_Title` — and every processing field is still blank
or at its starting value:

| Field | Input state |
|---|---|
| `Lead_Score` | blank (not scored yet) |
| `Lead_Band` | blank (not banded yet) |
| `Lifecycle_Stage` | `Lead` for every row |
| `Lead_Status` | `New` for every row |
| `Suppression_Status` | `Not suppressed` |

Two supporting sheets ship with the input: **`Suppression_List`** (opt-outs to
exclude before any outreach) and **`Scoring_Reference`** (the scoring rules).
**`Execution_Log`** starts empty — it records what the automation did to each
record once processing runs.

At this stage sales cannot tell which accounts matter. The transformation
below answers, for every account: right company? right time? contactable?

## The transformation, step by step

The live build ran on a 50-account sample in Clay, then routed the qualified
leads in Power Automate. Each step adds columns; nothing from the input is
thrown away.

### Step 1 — Qualify (AI, exact rules)

Each row's fields (company, industry, employee range, revenue band, growth
signal, open roles, tech stack, contact seniority/department) go to an AI
qualification step governed by exact rules: a defined target customer,
row-fields-only (do not invent), named factors to consider, a 5-to-1 rubric
(5 = Excellent … 1 = Very poor), and a fixed output format
`<score> | <one-line reason>`. Formulas split that into `fit_score` (number)
and `qualify_reason` (text).

### Step 2 — Gate

`Gate = fit_score >= 4`. Gate-false accounts become **Reject** immediately and
enrichment stops — no credits are spent finding emails for poor-fit companies.
Result on the 50-account run: **32 pass / 18 fail**. (The gate was tightened
from `>= 3` to `>= 4` during QA because at 3 nearly everything passed.)

### Step 3 — Enrich (waterfall, gated rows only)

For the 32 gated rows, work-email enrichment runs as a waterfall —
**Prospeo → Hunter → Icypeas** — using contact name + company domain, stopping
at the first hit. Because the sample domains are anonymized, a clearly labeled
simulated **Demo Email** stands in, with an `Email Status` QA label
("Verified (simulated)" / "Not found (simulated)"). 30 of 32 gated leads have
an email; Company 008 and Company 043 deliberately have none — they are the
designed exceptions that prove the exception path works.

### Step 4 — Score (100 points, three subscores)

- **Fit (max 40)** — right company: employee range 10, revenue band 10,
  industry 8, tech stack 4, AI fit_score scaled 8.
- **Intent (max 40)** — right time: open roles 16, growth signal 12, contact
  department 6, founded band 6.
- **Reachability (max 20)** — contactable: email present 12, seniority 8.

`Total_Score = Fit + Intent + Reachability`. Subscores stay separate so the
model is explainable and tunable. Full formulas: [scoring-logic.md](scoring-logic.md).

### Step 5 — Band + Qualification Summary

| Band | Rule |
|---|---|
| **Hot** | Gate true **and** Total_Score >= 70 **and** email present |
| **Nurture** | Gate true, Total_Score >= 40, but not Hot |
| **Reject** | Gate false (even if the score is high — e.g. Company 044, score 73) |

A **Qualification Summary** formula joins Band + qualify_reason + a "Why now"
sentence (growth signal + open roles), so sales reads the action first, then
why the company fits, then why now. Result: **Hot 20 / Nurture 12 / Reject 18**,
top score 87 (Company 011).

### Step 6 — Routing JSON

The 32 gated leads (Hot + Nurture) are exported as JSON —
[`sample-data/leads_for_routing.json`](../sample-data/leads_for_routing.json) —
carrying company, contact, band, score, email status, and reason. This is the
handoff format between Clay and Power Automate (in production: a webhook/CRM
sync instead of a file).

### Step 7 — Power Automate routing + digest

The flow parses the JSON and routes every lead:

1. **Loop 1 — route by Band:** Hot → counter + instant sales alert email;
   Nurture → counter only, no email (nurture shouldn't interrupt sales).
2. **Loop 2 — email-quality check:** Email Status ≠ "Verified (simulated)" →
   exception counter. Qualified-but-unreachable leads are counted and visible,
   never silently dropped.
3. **Digest email** reports all counts.

Verified run: **Exceptions 2 · Hot 20 · Nurture 12 · Total processed 32**,
all 20 Hot alerts delivered.

## What the final output looks like

In `crm_simulation_final_output.xlsx`, sheet **`CRM_Simulation`** now holds the
50 processed accounts with every field filled — compare it against the input:

| Field | Input | Final output |
|---|---|---|
| `Lead_Score` | blank | 0–100 total score (top: 87) |
| `Lead_Band` | blank | Hot 20 / Nurture 12 / Reject 18 |
| `Lifecycle_Stage` | `Lead` (all) | `MQL` (Hot) / `Lead` (Nurture) / `Disqualified` (Reject) |
| `Lead_Status` | `New` (all) | `Qualified - route to sales` / `Nurture` / `Rejected` |
| `Contact_Email` | mostly blank | simulated email for 30 gated leads; blank for exceptions/Rejects |

The workbook also carries **`README_FIRST`** (source and honesty notes),
**`Suppression_List`**, **`Execution_Log`** (processing actions/results), and
**`Scoring_Reference`** (gate + scoring rules, matching the live Clay table).

So the end-to-end story is: **raw list in → qualify → gate → enrich → score →
band → routing JSON → Power Automate alerts/digest → CRM-ready workbook out**,
with a written reason on every lead and exceptions counted, not hidden.
