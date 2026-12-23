# Metrics Plan Critique — Head of Product Analytics
**Reviews:** product-foundation/metrics.md rev 4
**Overall:** PASS

| # | Criterion | Score | Notes |
|---|-----------|-------|-------|
| 1 | North Star Fitness | 4/5 | Shop-confirmed redemptions per week per town measures delivered value, has a weekly target and is read with the share of active shops redeeming. That share has no target or time window. |
| 2 | Metric Tree Coherence | 3/5 | Both paths multiply through correctly: 25 redemptions a week, about 780 shoppers in the weaker case, and about 100,000 qualified views a month across 200 shops. Two non-blocking tensions remain. (a) 210 weekly shoppers out of 500 total means 42% of everyone who ever watched is active in week 8. With steady sign-ups, about 34% of earlier shoppers must watch that week, which is high beside targets of 25% return in 7 days and 40% in 30 days. At 20% it would be about 150 weekly shoppers and 18 redemptions. (b) Month 6 needs 200 active shops and 1,800 weekly shoppers, against 20 active shops and 210 weekly shoppers at week 8. This jump is not called demanding, and there is no sign-up target on the way. |
| 3 | Definition Precision | 4/5 | Shopper, nearby, qualified view, return, redemption rate with expiry, retention cohorts, town and the village/town split are defined, and the demanding claim behaviour is stated openly. Polish: say which shops are old enough to count for 14-day activation, and what window counts as "still publishing" at day 60. |
| 4 | Guardrail Coverage | 4/5 | Refusals, mismatched or unavailable offers, suspect views, staff and repeat redemptions, service levels and legal deadlines are covered, with a minimum event count. Polish: repeat and staff checks would miss a burst of new devices redeeming at one shop. |
| 5 | Stakeholder Fit | 4/5 | Two readers, each with a clear decision, and rules for opening a town and for "Rethink". Polish: the week-8 table omits the North Star's 25 a week, so missing it does not affect the decision. |

## Required Actions (empty if PASS)
