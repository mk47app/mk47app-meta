**Revision:** 3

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

**Money**

| Input | Why it matters | Month 6 |
|---|---|---|
| Weekly shoppers | Source of views | 1,800 |
| Billable views per weekly shopper | Depth of viewing | 13 a week |
| Paying shops | Who is charged | 200 |
| Billable views per paying shop | Their spending limits must allow it | 500 a month |

1,800 × 13 × 4.3 weeks = about 100,000 billable views a month = 200 shops × 500 views.

**Chain:** visits → shops keep posting and paying → **the town pays for itself**, meaning view fees cover the operator and running costs. Price, cost and break-even volume are settled at go-to-market; the month-6 volumes are to be rechecked then.

### 3. Lifecycle Metric Definitions

| Term | Definition |
|---|---|
| Shopper | A person (counted by device until sign-up) who watched at least one video. "Weekly" means in the last 7 days |
| Nearby | In the town, or a village that shops there |
| Billable view (proposed) | A full watch by a nearby shopper, counted once per shopper per video per day |
| Return | Watches at least one video on a later day |
| Redemption rate | Of coupons that were redeemed or have expired, the share redeemed. Expiry (proposed): 14 days, to cover a village visit |
| Paying shop | Charged at least once in the last 30 days |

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
| Shop still paying after 60 days | Those first charged 60 or more days ago; not readable at week 8 | 60% |

Expected shape: a sharp early drop, then a flat line. A curve that keeps falling means no habit.

**Key funnels**
- Shopper: watched → claimed → redeemed
- Shop: signed up → first video live → first redemption → still posting at week 8

### 4. Guardrail Metrics

Below 50 events, review each case instead of using a percentage.

| Guardrail | Limit |
|---|---|
| Valid coupons refused at the counter | Under 2% of attempts |
| Reports of wrong price, wrong offer or item not available | Under 2% of redemptions |
| Views rejected as suspect | Investigate above 5% |
| Redemptions by shop staff, or repeated by one shopper at one shop in a week | Investigate above 10% |
| Shop's cost per redemption | Track; limit set with pricing |
| Shop charged beyond its limit | Zero |
| Redemption uptime, confirmation time and video start time | Within the vision's interim targets |
| Videos published the day they arrive | At least 90% |
| Takedown and data deletion requests met within legal deadlines | 100% |

### 5. Stakeholder Views

| Consumer | View | Key metrics | Decision it drives |
|---|---|---|---|
| Founder | Town health, weekly | North Star, both input tables, retention, revenue against cost | What to fix. Open another town only when this one covers its cost and half its shops post weekly |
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

**Rethink** if any two measures fall in that column. Otherwise continue and fix the weakest input. **The town is not expected to pay for itself by week 8**; review at month 6, and rethink if fees cover under half the cost.

> **Instrumentation note:** This plan defines *what* to measure. Events and properties are defined per feature in `prd-framework` and audited by `prd-framework-review`.

## Revision Log

- rev 2 — Made both metric paths add up, set a weekly target and defined terms. See product-foundation/critique/metrics-critique.md
- rev 3 — Moved price and cost figures to go-to-market.
