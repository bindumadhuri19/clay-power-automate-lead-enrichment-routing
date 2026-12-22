# Scoring Logic — formulas in text form

All logic below is implemented as Clay formula columns (Qualify is the AI step; everything after it is deterministic formulas), then routed in Power Automate.

## Qualify (AI step)

Prompt rules given to the AI:

- Target customer defined; judge fit for workforce-management / global contractor-compliance support.
- Use **row fields only**: company, industry, employee range, revenue band, growth signal, open roles, tech stack, contact seniority, contact department.
- Consider: company size, industry relevance, growth, hiring, technology integration readiness, contact relevance.
- **Do not invent** information not present in the row.
- Rubric: **5 = Excellent fit, 4 = Good fit, 3 = Moderate fit, 2 = Weak fit, 1 = Very poor fit.**
- Output format fixed: `<score> | <one-line reason>`

Parsing formulas:

```
fit_score      = parseInt(Qualify)              // number before the pipe
qualify_reason = text after "|" in Qualify      // one-line reason
```

## Gate

```
Gate = fit_score >= 4
```

- Gate true → enrichment + scoring continue.
- Gate false → Band = Reject, enrichment stops (no credits spent on poor-fit companies).
- Threshold was tightened from `>= 3` to `>= 4` in QA: at 3, nearly every row passed.

## Enrichment waterfall (Gate-true rows only)

```
Work Email (Live) = waterfall(Prospeo → Hunter → Icypeas,
                              inputs: contact_name + company_domain,
                              stop at first found email)
```

Sample build note: domains are anonymized (`companyXXX.example.com`), so the live waterfall returns no email. A labeled simulation stands in:

```
Demo Email   = simulated address for gated rows,
               deliberately blank for Company 008 and Company 043 (exception test)
Email Status = "Verified (simulated)" if Demo Email present
               else "Not found (simulated)"
```

In production, the live waterfall result replaces Demo Email and Email Status comes from the provider's verification.

## Fit_Points (max 40) — right company?

```
Fit_Points = employee_range_points   (max 10)
           + revenue_points          (max 10)
           + industry_points         (max 8)
           + tech_stack_points       (max 4)
           + ai_fit_points           (max 8, from fit_score)
```

- **Employee range (10):** larger organization scores higher — more workforce complexity, more need.
- **Revenue (10):** purchasing capacity, not "already bought." $1B+ = 10, $500M–$1B = 8, stepping down by band.
- **Industry (8):** Healthcare / SaaS / Fintech / Logistics / Manufacturing = strongest tier; Insurance / Professional Services / E-commerce = mid (5); others = low (2).
- **Tech stack (4):** HubSpot / Salesforce / Dynamics 365 = strongest (integration-ready CRM); Apollo / ZoomInfo / Clearbit = lower.
- **AI fit (8):** the Qualify rubric score scaled into points, so the AI judgment is one auditable input among exact rules — not the whole decision.

Worked example — Company 011: 7 (size) + 10 (revenue) + 8 (industry) + 0 (tech) + 8 (AI fit) = **33**.

Qualify vs Fit_Points: Qualify is the quick 1–5 fit judgment + reason that drives the Gate. Fit_Points is the detailed, exact-rule 40-point score. The gate protects credits; the points rank priority.

## Intent_Points (max 40) — right time?

```
Intent_Points = open_roles_points    (max 16)
              + growth_points        (max 12)
              + department_points    (max 6)
              + founded_points       (max 6)
```

- **Open roles (16):** hiring signal. 30+ open roles = strongest (16), stepping down as count falls.
- **Growth signal (12):** hiring surge in operations, recent funding, expanding to a new region / opening a new office.
- **Contact department (6):** departments closer to the buying decision score higher.
- **Founded band (6):** company maturity band.

## Reachability_Points (max 20) — can sales contact the right person?

```
Reachability_Points = email_points      (12 if email present, else 0)
                    + seniority_points  (C-Level/VP = 8, Head/Director = 6, others = 3)
```

Email carries the most weight because without it sales cannot act. Worked example — Company 011: email 12 + Head 6 = **18**. A no-email row keeps only seniority points and stays on the exception/Nurture path.

## Total and Band

```
Total_Score = Fit_Points + Intent_Points + Reachability_Points    (max 100)

Band = "Reject"   if Gate is false
       "Hot"      if Gate true and Total_Score >= 70 and email present
       "Nurture"  if Gate true and Total_Score >= 40 (and not Hot)
```

Why three subscores instead of one number: each answers a different sales question (right company / right time / contactable), and keeping them separate preserves explainability, QA, and weight tuning. Total_Score is the combined ranking column.

## Why_Now and Qualification Summary

```
Why_Now = sentence built from growth_signal + open_roles_count
          ("may need support in the next 90 days because ...")

Qualification Summary = Band + " - " + qualify_reason + " | Why now: " + Why_Now
Gate-false rows       = "Gate failed - not enriched."
```

Qualification Summary is a formula joining existing columns — not a separate AI agent. Sales reads action first, then why it fits, then why now.

## Power Automate routing logic

Input: JSON array of the 32 gated leads (company, contact, Band, Total_Score, Demo Email, Email Status, Why_Now, Reason).

```
HotCount = 0; NurtureCount = 0; ExceptionCount = 0

Loop 1 (route by Band), for each lead:
    if Band == "Hot":
        HotCount += 1
        send Hot alert email to sales (lead details + reason)
    else if Band == "Nurture":
        NurtureCount += 1        // counted, no email

Loop 2 (email quality), for each lead:
    if Email Status != "Verified (simulated)":
        ExceptionCount += 1

Send digest email: Exceptions · Hot · Nurture · Total processed
```

Verified run result: **Exceptions 2 · Hot 20 · Nurture 12 · Total 32**, all 20 Hot alerts delivered.
