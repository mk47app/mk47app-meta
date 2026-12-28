---
contract-version: "3"
skill: triage-item
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: mk47app/mk47app-meta
intake-digest: sha256:e507b8a461b5ace413465184b6fca2bd15e54e81748dea1c8fe2f8e567fe1f02
context-check: complete
role: product-manager
lane: ops
act: triage
actor: claude-code
actor-type: agent
on-behalf-of: kmanoj845
contributors: none
model: claude-sonnet-5-6
---

## intake

**Title:** [initiative] Operator creates an offer for a shop
**Labels:** `kind/initiative`, `attr/security`

Ask: The local operator can create an offer for a shop, saying what is being sold, at what price or discount, on what conditions and until when.

Problem: An offer with an unclear item, discount, conditions or validity leads to disputes at the counter, or a wasted trip.

Rules:
- An offer belongs to one shop.
- It names the item or items it applies to, and the price or discount.
- It states its conditions, start date and end date.
- It is short and plain enough for a shopper who prefers not to read much.
- A shopper can understand it without asking the shop.
- The operator creates it only with the shop's agreement.

Open questions:
- If the item runs out before the end date, is the offer "while stock lasts", or must the shop hold stock?

Comes next: showing the offer and claiming a coupon, then redemption. This piece alone gives shoppers nothing they can use.

Out of scope: shop sign-up, shop self-service, showing offers to shoppers, coupons, video, editing or withdrawing an offer, and deployment.

<!-- prayog-board: INIT-MK47APP-002 -->

## context

### objective
Objective: Record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour. Serves live offers per town and coupons redeemed per week.

### actors
People:
- Kavita, village shopper (primary shopper): decides from the offer whether the trip to town is worth it.
- Rajesh, established shop owner (primary shop): agrees to the offer and honours it.
- Deepak, local operator: creates it for the shop.

### facts
Facts:
- Offers must be truthful, with conditions visible (vision.md).
- Shops don't publish offers themselves at launch (vision.md, backlog.md).
- Kavita would not return after a refused coupon or a missing item (personas.md).
- Rajesh would stop if the discount ate his margin or redemption slowed his counter (personas.md).
- One test shop is preloaded.
- These personas are hypotheses; no one has been interviewed yet (personas.md).

### policies
Policies: Test data only; our staff see only what their role needs, and their actions are traceable.

### glossary
Glossary: Offer: what a shop promises on named items, with its price or discount, conditions and validity.

## context-check

| part | status |
|---|---|
| objective | given |
| actors | given |
| facts | given |
| policies | given |
| glossary | given |
