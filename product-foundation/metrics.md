**Revision:** 6

# Metrics Plan: Local Deal Discovery

All targets are **starting guesses**, to be reset once real data exists. "Week 8" means eight weeks after a town opens.

**Town** means one operator's area: one town or neighbouring towns, plus the villages around them. A pilot area is one town.

### 1. North Star Metric

**Coupons redeemed per week, per town.** A coupon counts once, when the issuing shop confirms it at the counter.

It reflects value to both sides: a shopper went to a shop because of the product, and the shop can see it. Views, installs and claims can all rise while nobody visits. It misses visits where no coupon is shown, so it understates value. It is read with the share of active shops that got at least one redemption, so a few shops cannot carry the total.

**Week 8 target:** 25 a week, and at least 100 in total.

### 2. Metric Tree

**Visits**

| Input | Why it matters | Week 8 |
|---|---|---|
| Active shops (published a video in the last 7 days) | No fresh supply, no reason to watch | 20 |
| Weekly shoppers | The audience for every offer | 210 |
| Share of weekly shoppers who claim | Offers are worth acting on | 50% |
| Claims per claiming shopper per week | Depth of interest | 3 |
| Redemption rate | Intent turns into a visit | 8% |

210 shoppers × 50% × 3 claims × 8% = **25 redemptions a week**.

The claim figures are demanding and are the weakest part of this path. At 20% claiming 2 each, the same 25 redemptions would need about 780 weekly shoppers.

**Scale**

| Input | Why it matters | Month 6 |
|---|---|---|
| Weekly shoppers | Source of views | 1,800 |
| Qualified views per weekly shopper | Depth of viewing | 13 a week |
| Active shops | Supply at scale | 200 |
| Qualified views per active shop | Reach each shop gets | 500 a month |

1,800 × 13 × 4.3 weeks = about 100,000 qualified views a month = 200 shops × 500 views.

**Chain:** visits → shops see results and keep posting → **the town sustains itself**: enough shops stay active to justify running it.

### 3. Lifecycle Metric Definitions

| Term | Definition |
|---|---|
| Shopper | A person (counted by device until sign-up) who watched at least one video. "Weekly" means in the last 7 days |
| Nearby | In the town, or a village that shops there |
| Qualified view (proposed) | A full watch by a nearby shopper, counted once per shopper per video per day |
| Return | Watches at least one video on a later day |
| Redemption rate | Of coupons that were redeemed or have expired, the share redeemed. Expiry (proposed): 14 days, to cover a village visit |

Shopper measures are reported separately for **village and town** shoppers.

**Activation**

| Who | Activated when | Target |
|---|---|---|
| Shopper (Kavita, Sunita, Ankit) | Claims a first coupon within 7 days of first watching | 50% |
| Shop (Imran, Rajesh) | Gets a first redemption within 14 days of first video | 60% |

**Engagement**

| Metric | Definition | Target |
|---|---|---|
| Shopper | Watches at least one video in a week | See weekly shoppers above |
| Shop | Publishes at least one video in a week | 50% of signed-up shops at week 8 |

**Retention**

| Metric | Who is counted | Target |
|---|---|---|
| Shopper returns within 30 days | Those who first watched 30 or more days ago | 40% |
| Shopper returns within 7 days (early signal) | Those who first watched 7 or more days ago | 25% |
| Shop still publishing after 60 days | Those whose first video is 60 or more days old; not readable at week 8 | 60% |

Expected shape: a sharp early drop, then a flat line. A curve that keeps falling means no habit.

**Key funnels**
- Shopper: watched → claimed → redeemed
- Shop: signed up → verified → first video live → first redemption → still posting at week 8
- Videos: submitted → passed review → published. Rejections are counted by reason, including showing a person

### 4. Guardrail Metrics

Below 50 events, review each case instead of using a percentage.

| Guardrail | Limit |
|---|---|
| Valid coupons refused at the counter | Under 2% of attempts |
| Reports of wrong price, wrong offer or item not available | Under 2% of redemptions |
| Views rejected as suspect | Investigate above 5% |
| Redemptions by shop staff, or repeated by one shopper at one shop in a week | Investigate above 10% |
| Redemption uptime, confirmation time and video start time | 99.5% a month; 10 seconds; 2 seconds on 4G and 4 on slower networks, for 95% of plays |
| Videos that pass review published the day they arrive | At least 90% |
| Takedown and data deletion requests met within legal deadlines | 100% |
| Approved videos rechecked by the platform admin | At least 10% a week |
| Published videos found to show a person or break content rules | Zero; each one is reviewed |
| Reported videos (hidden automatically) restored or removed | Within 2 hours in working hours, otherwise by next morning |
| Videos hidden or removed wrongly | Investigate above 2% of reports, or any repeat |
| Unauthorised access to personal data | Zero |

### 5. Stakeholder Views

| Consumer | View | Key metrics | Decision it drives |
|---|---|---|---|
| Founder | Town health, weekly | North Star, both input tables, retention | What to fix. Open another town only when this one meets its month-6 volumes and half its shops post weekly |
| Platform admin | Safety queue, daily and on alert | Open reports, time to act, rule breaks by shop and operator | What to remove, whom to suspend, what rule to tighten |
| Local operator | Follow-up list, daily | New sign-ups, videos waiting, shops silent for 7 days, refused coupons | Whom to publish, visit or call today |

### 6. Measurement Cadence & Success Thresholds

The operator checks daily; the founder reviews weekly and decides at week 8.

| Week 8 measure | Working | Rethink |
|---|---|---|
| Shops signed up | 40 or more | Under 20 |
| Shops still posting weekly | 50% or more | Under 30% |
| Shoppers, total | 500 or more | Under 200 |
| 7-day shopper return | 25% or more | Under 15% |
| Coupons redeemed, total | 100 or more | Under 30 |
| Redemption rate | 8% or more | Under 3% |

**Rethink** if any two measures fall in that column. Otherwise continue and fix the weakest input. Month-6 volumes are not expected by week 8; review them at month 6, and rethink if qualified views are under half the target.

> **Instrumentation note:** This plan defines *what* to measure. Events and properties are defined per feature in `prd-framework` and audited by `prd-framework-review`.

## Revision Log

- rev 2 — Made both metric paths add up, set a weekly target and defined terms. See product-foundation/critique/metrics-critique.md
- rev 3 — Moved price and cost figures to go-to-market.
- rev 4 — Removed material deferred to go-to-market.
- rev 5 — Added trust and safety guardrails and the platform admin view.
- rev 6 — Added recheck, wrongful removal and access guardrails; tracked rejections.
