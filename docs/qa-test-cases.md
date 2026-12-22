# QA Test Cases

QA covered happy paths **and** failure paths. Principle: nothing silently dies — every lead lands in a band, and exceptions are counted and visible in the digest.

| # | Test case | Input / example | Expected | Actual | Result |
|---|---|---|---|---|---|
| 1 | Qualified, high score, email present → Hot | Company 011: fit_score 4, Total 87, demo email present | Band = Hot; Power Automate sends Hot alert | Hot; alert delivered in verified run | Pass |
| 2 | Qualified, mid score → Nurture | Gated lead with Total 40–69 | Band = Nurture; counted, no alert email | 12 Nurture counted, no alerts sent | Pass |
| 3 | Qualified, high score, **no email** → exception | Company 008: Total 65, no demo email (designed) | Stays Nurture (never Hot without email); counted in ExceptionCount | Nurture; 1 of 2 exceptions in digest | Pass |
| 4 | Second designed exception | Company 043: gated, no demo email | Same as #3 | Nurture; 2nd exception in digest | Pass |
| 5 | High score but **Gate false** → Reject | Company 044: Total 73, fit_score < 4 | Band = Reject; enrichment not run; score never overrides fit | Reject; "Gate failed – not enriched" | Pass |
| 6 | Gate threshold tuning | Gate at fit_score >= 3 | Gate should filter poor-fit rows | Nearly everything passed → tightened to >= 4; 32 pass / 18 fail | Pass after fix |
| 7 | Enrichment credit protection | Gate-false rows | No waterfall run, no credits spent | Waterfall runs on gated rows only | Pass |
| 8 | AI output format | Qualify column, all 50 rows | Every output matches `<score> \| <reason>` and parses into fit_score + qualify_reason | 50/50 parsed | Pass |
| 9 | Band distribution sanity | Full 50-row run | Bands sum to 50; Hot requires email | Hot 20 + Nurture 12 + Reject 18 = 50; all 20 Hot have emails | Pass |
| 10 | Power Automate counts reconcile | 32-lead JSON (20 Hot + 12 Nurture) | Digest: Hot 20, Nurture 12, Exceptions 2, Total 32 | Digest matched exactly; all 20 Hot alerts located | Pass |
| 11 | Nurture does not interrupt sales | Loop 1 false side (Band ≠ Hot → Nurture check) | Nurture increments counter only, sends no email | No Nurture emails sent | Pass |
| 12 | Inverted-condition guard | Condition operator check (Band **is equal to** Hot) | Hot side = alerts, false side = nurture count | Verified in run history; an inverted test run was identified and excluded as proof | Pass |

## Notes

- **Exceptions are a feature, not a failure:** Company 008 and Company 043 were deliberately left without emails to prove qualified-but-unreachable leads surface in the digest for follow-up instead of disappearing or being wrongly marked Hot.
- **Thresholds are tunable:** Gate (>= 4) and Hot (>= 70 + email) were set from testing and would be recalibrated against meeting/conversion outcomes by band in production.
- **Simulated data:** demo emails are simulated (`@companyXXX.example.com`); Email Status labels say "(simulated)" so no one mistakes them for verified addresses.
