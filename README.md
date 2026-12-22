# GTM Lead Enrichment, Scoring & Routing — Clay + Power Automate

**By Bindu Madhuri Chalasani** · Irving, Texas
Portfolio: https://bindu-portfolio-nu.vercel.app · LinkedIn: https://www.linkedin.com/in/bindu-madhuri-chalasani/

> **Honest framing:** This is a portfolio build (December 2026) on sample data. The 50 accounts are anonymized (Company 001–050) and the 30 demo emails are simulated (`@companyXXX.example.com`, labeled "Verified (simulated)") — they are not verified real addresses. It demonstrates the design and logic I would run in production; it is not a claim of production Clay experience.

## The problem

Sales gets a raw account list and doesn't know which companies are worth contacting first. This system answers three questions for every account, then routes it:

1. **Right company?** — does it fit our target customer?
2. **Right time?** — is there a reason it needs support in the next 90 days?
3. **Can sales contact the right person?** — do we have a reachable, senior-enough contact?

Each lead is banded **Hot** (sales acts now), **Nurture** (keep warm), or **Reject** (poor fit — don't spend enrichment credits or sales time), with a written reason sales can read in one line.

## Architecture

```
Sample account list (50 rows, CRM-style fields)
        │
        ▼
CLAY — qualify → gate → enrich → score → band
  1. Qualify (AI, exact rules + 5–1 rubric) → fit_score + qualify_reason
  2. Gate: fit_score >= 4  ── false ──► Reject, enrichment stops
  3. Enrichment waterfall (gated rows only): Prospeo → Hunter → Icypeas
  4. Score: Fit 40 + Intent 40 + Reachability 20 = Total 100
  5. Band: Hot / Nurture / Reject + Qualification Summary
        │  (32 gated leads exported as JSON)
        ▼
POWER AUTOMATE — route
  Parse JSON → Hot: count + instant sales alert email
             → Nurture: count only, no email
             → Exception loop: count leads with no verified email
             → Digest email: Exceptions · Hot · Nurture · Total
```

## Step 1 — AI qualification with exact rules

I did not tell the AI "just rate this company 1 to 5." I gave it exact rules:

- **Target customer** defined up front (companies that need workforce-management / global contractor-compliance support).
- **Row fields only** — company, industry, employee range, revenue band, growth signal, open roles, tech stack, contact seniority and department. **Do not invent** information that isn't in the row.
- **Factors to consider:** company size, industry relevance, growth, hiring, technology integration readiness, contact relevance.
- **My 5-to-1 rubric:** 5 = Excellent fit, 4 = Good fit, 3 = Moderate fit, 2 = Weak fit, 1 = Very poor fit.
- **Fixed output format:** `<score> | <one-line reason>` — split by formula into `fit_score` (number) and `qualify_reason` (text), so the score drives logic and the reason stays human-readable.

I designed the business rules, thresholds, and weights; AI assistance helped translate them into Clay formula syntax faster, and I reviewed, tested, and corrected the outputs against sample rows.

## Step 2 — The Gate

```
Gate = fit_score >= 4
```

Gate-false rows are **Reject** and enrichment stops — no credits are spent finding emails for poor-fit companies. The gate was tightened from `>= 3` to `>= 4` during QA because at 3 nearly everything passed and the gate did no work.

## Step 3 — Enrichment waterfall

For gated rows only, work-email enrichment runs as a waterfall — **Prospeo → Hunter → Icypeas** — using contact name + company domain, stopping at the first found email. In this sample build the domains are anonymized, so the live waterfall returns nothing and a clearly labeled **Demo Email** (simulated) stands in, with an `Email Status` QA label of "Verified (simulated)" or "Not found (simulated)". In production, the live waterfall result replaces the demo column.

Two gated leads (Company 008 and Company 043) deliberately have no email — they are the designed exceptions that prove the exception path works.

## Step 4 — Scoring (100 points, three explainable subscores)

The three subscores stay separate on purpose: each answers a different sales question, and separate scores keep the model explainable, QA-able, and tunable. Full formulas: [docs/scoring-logic.md](docs/scoring-logic.md).

### Fit — right company? (max 40)

| Component | Max | Logic |
|---|---|---|
| Employee range | 10 | Larger organization = more need |
| Revenue band | 10 | Purchasing capacity ($1B+ = 10, $500M–$1B = 8, stepping down) |
| Industry | 8 | Healthcare / SaaS / Fintech / Logistics / Manufacturing strongest; Insurance / Professional Services / E-commerce mid; others low |
| Tech stack | 4 | HubSpot / Salesforce / Dynamics 365 strongest; Apollo / ZoomInfo / Clearbit lower |
| AI fit_score | 8 | The Qualify rubric score, scaled |

### Intent — right time? (max 40)

| Component | Max | Logic |
|---|---|---|
| Open roles | 16 | Hiring signal; 30+ open roles is strongest, stepping down |
| Growth signal | 12 | Hiring surge, recent funding, new region/office expansion |
| Contact department | 6 | Closer to the buying decision scores higher |
| Founded band | 6 | Company maturity band |

### Reachability — can sales contact the right person? (max 20)

| Component | Max | Logic |
|---|---|---|
| Email present | 12 | Without it, sales cannot act |
| Seniority | 8 | C-Level/VP = 8, Head/Director = 6, others = 3 |

```
Total_Score = Fit_Points + Intent_Points + Reachability_Points   (max 100)
```

## Step 5 — Bands and the Qualification Summary

| Band | Rule |
|---|---|
| **Hot** | Gate true **and** Total_Score >= 70 **and** email present |
| **Nurture** | Gate true, Total_Score >= 40, but not Hot |
| **Reject** | Gate false (even if the score is high) |

The **Qualification Summary** is a formula (not a separate AI agent) joining Band + qualify_reason + a "Why now" sentence built from growth signal and open roles — so sales sees the action first, then why the company fits, then why now. Gate-false rows read "Gate failed – not enriched."

## Step 6 — Power Automate routing

The 32 gated leads (Hot + Nurture) are exported as JSON ([sample-data/leads_for_routing.json](sample-data/leads_for_routing.json)) and routed by a Power Automate flow:

1. **Manual trigger** (demo) → **Compose** holds the 32-lead JSON → **Parse JSON**.
2. Counters initialized: `HotCount`, `NurtureCount`, `ExceptionCount` = 0.
3. **Loop 1 — route by Band:**
   - Band = Hot → increment `HotCount` + send an instant **Hot alert email** to sales with the lead's details and reason.
   - Band ≠ Hot → check Band = Nurture → increment `NurtureCount` only, **no email** (nurture leads shouldn't interrupt sales).
4. **Loop 2 — email-quality check:** Email Status ≠ "Verified (simulated)" → increment `ExceptionCount`. Qualified-but-unreachable leads are counted and visible, never silently dropped.
5. **Digest email** after the loops reports all counts.

**Verified run:** Exceptions **2** · Hot **20** · Nurture **12** · Total processed **32**, with all 20 Hot alerts delivered. One line summary: *first loop routes by Band, second loop checks email quality, digest reports everything.*

## QA approach

Tested happy and failure paths, not just the success case ([docs/qa-test-cases.md](docs/qa-test-cases.md)):

- Qualified + high score + email → Hot alert sent.
- Qualified but below Hot threshold → Nurture, counted, no alert.
- Qualified but **no email** (Company 008, Company 043) → stays Nurture, counted as exception.
- High score but **Gate false** (Company 044, score 73) → Reject; score never overrides fit.
- Gate threshold tuned 3 → 4 after testing showed 3 passed almost everything.
- Nothing silently dies: every lead lands in a band, and exceptions are counted in the digest.

## Results on the 50-account sample

| Metric | Result |
|---|---|
| Accounts processed | 50 |
| Gate pass / fail | 32 / 18 |
| Hot / Nurture / Reject | 20 / 12 / 18 |
| Demo emails present (simulated) | 30 |
| Top score | 87 (Company 011, Hot) |
| Designed exceptions caught | 2 (Company 008, Company 043) |

Full sample output: [sample-data/clay_sample_50.csv](sample-data/clay_sample_50.csv).

## How this runs in production

- **In:** CRM (e.g. HubSpot) sync or webhook sends new/updated accounts to Clay; rules are built once and run on every row.
- **Clay:** qualify → gate → enrichment waterfall → score → band, writing Band, score, reason, and email status back to the CRM by Record ID.
- **Route:** finished rows trigger Power Automate (webhook/HTTP) running the same routing logic — Hot alerts to the sales owner, nurture to campaign lists, exceptions to an ops review queue.
- **Report:** funnel counts (entered / qualified / enriched / reachable / Hot / Nurture / Reject / exceptions), drops by stage, and meetings/conversions by band to tune thresholds against outcomes. Output connects to Power BI for visuals.

## Repo contents

- `sample-data/sample_input.xlsx` — raw input account list (120 anonymized companies, processing fields blank)
- `sample-data/crm_simulation_final_output.xlsx` — final CRM-ready output workbook from the live 50-row run (scores, bands, lifecycle stages filled)
- `sample-data/clay_sample_50.csv` — full 50-row Clay output (anonymized, simulated emails)
- `sample-data/leads_for_routing.json` — the 32 gated leads passed to Power Automate
- `docs/from-sample-to-final-output.md` — step-by-step: how the raw sample became the final output
- `docs/scoring-logic.md` — every formula in text form
- `docs/qa-test-cases.md` — QA test cases and expected vs actual results

Happy to walk through this live in my Clay and Power Automate accounts on a call.

## Skills demonstrated

Clay (AI qualification, enrichment waterfalls, formula columns) · Power Automate (JSON parsing, conditions, loops, counters, email alerts/digests) · lead scoring & routing design · CRM data modeling (HubSpot-style fields) · QA test design · GTM/marketing operations
