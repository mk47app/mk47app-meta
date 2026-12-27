---
contract-version: "3"
skill: write-outline
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: mk47app/mk47app-meta
role: product-manager
lane: pm
act: author
actor: claude-code
actor-type: agent
on-behalf-of: kmanoj845
contributors: none
model: claude-sonnet-5-6
---

# Outline — INIT-MK47APP-002: Operator creates an offer for a shop

Every question below was answered by someone acting for the product manager (`acting`), not by the owner.

## job

Record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour (the intake's words).

**Problem.** An offer with an unclear item, discount, conditions or validity leads to disputes at the counter, or a wasted trip. Evidence is assumed (Q1): how often it happens and what people do today are not known, and no one has been interviewed. The cost is a dispute or a wasted trip.

**Shapes considered** (Q6): stated part by part (chosen); one short offer in the operator's own words; no build.

## actors

- **Deepak, local operator:** records the offer for a shop. The only actor who acts in the product.
- **Rajesh, shop owner:** agrees to the offer outside the product and honours it. Receives nothing from the product.
- **Kavita, village shopper:** the offer is written so she can understand it. Sees nothing in this item.

These personas are hypotheses.

## outcome

A shopper can understand and trust a recorded offer enough to visit the shop, and the shop will honour it. This item alone gives shoppers nothing they can use. It serves live offers per town and coupons redeemed per week, which are not counted here. What any shape keeps: OBJ-01 to OBJ-05.

## why-now

No date or event is given (Q2). It is done now because it comes before showing the offer, claiming a coupon and redemption. If nothing ships, the immediate harm is low (a provisional judgement): shoppers lose nothing they have today, but the local operator cannot create an offer for a shop.

## non-goals

Shop sign-up, shop self-service, showing offers to shoppers, coupons, video, editing or withdrawing an offer, deployment, and reading a recorded offer back (Q5).

## adjacent

None. There is no live PRD.

## kill-assumption

Fails if 2 or more of the first 10 test offers cannot be stated in the separate parts without changing or leaving out what was agreed, because the product would then record something other than the shop's offer (Q11). A single misfit does not fail the shape, but does not permit recording that offer in a changed form. The main claim (the problem) is assumed. Whether real shops' offers fit the parts is assumed, and test data cannot prove it.

## success-measure

**Success** (Q3): 10 of the first 10 test offers can each be understood by a person who did not write it. Without asking anyone, they can correctly say the shop, items, price or discount, conditions, and start and end dates. Checked before the offer-showing item starts and noted in this item's records.

**Guardrail** (Q11): no offer is longer than 40 words across all its parts.

**Limits of the check:**
- It relies on a copy of each offer's wording kept outside the product (Q5). It tests whether wording is understood, not whether the product recorded it correctly.
- It does not show that real shoppers understand or trust the offers, or that shops honour them.
- No reader is named yet, and a bot's reading does not count as this check.

**What is kept for the check** (Q12): a copy of each of the 10 offers' wording and what the reader said about it, in this item's records, seen by the reader and those with access to them. Test data only, with no real shop's or person's data. The reader is not named or described, and only their answers about the offer wording are noted. No retention period is set.

## states

**Offer states** (Q10), moved only by the dates:
- **not started:** before the start date.
- **running:** from the start date through the end date inclusive. It means only that today is within the dates, not that the item is in stock, the shop still agrees, or shoppers can see it.
- **ended:** after the end date.

**Rules for recording:**
- Items, price or discount, conditions, start date and end date are each stated, for one shop. A missing part means the offer is not recorded (Q6).
- When there are no special conditions, the offer says so truthfully; "no other conditions" is an example, not fixed wording (Q8).
- The offer states, as the shop agreed, either that it lasts while stock lasts or that the shop holds the item in stock until the end date. An offer that states neither is not recorded (Q9). A "while stock lasts" offer can still end in a wasted trip.
- The operator confirms the shop's agreement; who recorded the offer and when is kept (Q7).
- An end date before the start date, or already past when recording, means the offer is not recorded (Q10). No minimum or maximum validity is set.

**Lifecycle** (Q10): create is in. Change is out. Retire is in only as ending by the end date; withdrawing is out. Loss of what the offer depends on (agreement taken back, item runs out) is out: the record stays unchanged and this is handled outside the product.

## budget

2 weeks in total (Q4). No date is set. A statement of worth, not an estimate.

## scope

**Intent:** the local operator can record a clear, shop-agreed offer (Q5).

**In:** SCP-01, SCP-02, SCP-03. SCP-03 is the access and traceability policy; it does not add an ability to read offers back.

**Out:**
- Shop sign-up: one test shop is preloaded.
- Shop self-service: shops do not publish offers themselves at launch.
- Video: an offer's required parts do not need it.
- Editing or withdrawing an offer: offers are not yet shown to shoppers.
- Deployment: test data only; the item is not released.

**Later:** showing offers to shoppers, coupon claiming and redemption, as the intake says they come next.

## assumptions

The manifest lists every assumption carried into the PRD. None has been checked.

**To settle beyond this item:**
- The intake raised "while stock lasts" as the human's own question. The answer (Q9) is `acting` and needs their confirmation.
- Before real shops are used: whether the operator's confirmation suffices in a dispute, and how long records are kept (Q7).
- The item that shows offers needs a way to stop an offer the shop can no longer honour (Q10).
- A person who did not write the test offers has to be named for the success check (Q3).

## challenge

| Check | Verdict | Question | Evidence |
|---|---|---|---|
| C1 | settled | - | One job, in the intake's words |
| C2 | asked | Q2 | No date or event given |
| C3 | asked | Q6 | Stated part by part chosen over own words and no build |
| C4 | asked | Q7 | Offer, agreement confirmation, who and when are kept; Q12 covers the copies used for the success check |
| C5 | settled | - | No live PRD |
| C6 | asked | Q11 | 2 or more of 10 misfits |
| C7 | asked | Q3 | 10 of 10 understood; guardrail in Q11 |
| C8 | asked | Q10 | not started, running, ended; Q8 and Q9 settle what an offer states |
| C9 | asked | Q10 | Create in; change out; ends by date |
| C10 | asked | Q4 | 2 weeks |
| C11 | asked | Q1 | Assumed |
| C12 | asked | Q5 | SCP-01 to SCP-03 |

## questions

### Q1 — How should the outline record the evidence for the problem, that unclear offers lead to disputes at the counter or wasted trips?

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Assumed: go on with the problem as stated; frequency and today's workaround are recorded as not known, and the cost as the intake words it | Honest about what is known; no delay | The item may solve something that happens rarely |
| B | Observed: you have seen such disputes or wasted trips yourself, and the outline records that as your own observation | Gives the problem a first-hand source | Only true if you have seen it; how often it happens is still unmeasured |
| C | Check first: shoppers and a shop owner are asked about it before the PRD gate, owned by the product manager; if they report no such trouble, the item is re-scoped | Tests the problem before the PRD is signed | Holds the PRD gate until real people have been asked, which the team's bots cannot do |

**Recommendation:** A — nothing supplied shows the problem has been seen, so A records it truthfully; C can only be done by a person, and this piece gives shoppers nothing to use yet

**Answer (acting):** A. Problem evidence is assumed. An offer with an unclear item, discount, conditions or validity is believed to lead to disputes at the counter or a wasted trip; how often, and what people do today, are not known, and no one has been interviewed.

### Q2 — What should the outline record as the reason to do this now, and as the harm if nothing ships?

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | No trigger: go on because this comes first; if nothing ships, the harm is low: shoppers lose nothing they have today, but the local operator cannot create an offer and the later steps have none to work with | Claims no urgency that the intake does not give | Nothing fixes a date by which it is needed |
| B | The trigger is launch: offers must be able to be created by then, since shops do not publish them themselves at launch; if nothing ships, the harm is high | Ties the item to an event | The intake gives no launch date and does not say this item is timed to it |

**Recommendation:** A — the intake names what follows this item but no date or event, and says this piece alone gives shoppers nothing they can use, so calling the harm high would overstate it

**Answer (acting):** A. No date or event behind this item is given. It is done now because it comes before showing the offer, claiming a coupon and redemption. If nothing ships, the immediate harm is low: shoppers lose nothing they have today, but the local operator cannot create an offer for a shop. Assumption: those later steps cannot start without a recorded offer. The low rating is a provisional judgement, not a measured fact.

### Q3 — What should be counted to say that this item succeeded, with what threshold and over what period?

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Clear offers: for the first 10 test offers, a person who did not write each one can say, without asking anyone, the shop, items, price or discount, conditions and start and end dates; 10 of 10, checked before the offer-showing item starts, noted in this item's records | Counts understanding, which is what the intake asks for | Needs a person to read them, and that person is only a stand-in for a shopper |
| B | Complete offers: every offer recorded has items, price or discount, conditions, start date, end date and the shop's agreement; 10 of 10 over the same period | Simple to check, with no reader needed | A complete offer can still be impossible to understand |
| C | The intake's wider measures: live offers per town and coupons redeemed per week, with targets set when offers are shown and redeemed | Uses the numbers the intake names | This item cannot be judged by them when it ships |

**Recommendation:** A — it tests whether an offer can be understood, which completeness alone does not show, and can be checked on test data before any shopper-facing step exists

**Answer (acting):** A. Success is that 10 of the first 10 test offers can each be understood by a person who did not write it: without asking anyone, they can correctly say the shop, items, price or discount, conditions, and start and end dates. Checked before the offer-showing item starts and noted in this item's records. Live offers per town and coupons redeemed per week are served later and not counted for this item. This does not show that real shoppers understand or trust the offers, or that shops honour them.

### Q4 — How many weeks in total is offer creation by the local operator worth?

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | 2 weeks | Room for the offer rules and the staff access and traceability policy, while staying a small first step | Two weeks spent on something shoppers cannot use yet |
| B | 1 week | Reaches showing and claiming sooner | Little room for anything beyond the plainest way to record an offer |
| C | 4 weeks | Room to take more care over how an offer is worded and checked | A large share of time for a step that gives shoppers nothing on its own |

**Recommendation:** A — a narrow piece that still carries the rules on clear offers, shop agreement and traceable staff actions; one week leaves little room and four is more than it seems to merit

**Answer (acting):** A. This item is worth 2 weeks in total. No date is set. This is a statement of worth, not an estimate.

### Q5 — Which scope should offer creation take on within its 2 weeks?

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | SCP-01 to SCP-03 plus SCP-04: staff whose role needs it can read a recorded offer back as recorded | The success check can read the offers actually recorded | Adds one ability the intake's ask does not name |
| B | SCP-01 to SCP-03 only | Stays strictly with what the intake asks | The success check would have to rely on a copy kept outside the product |
| C | A, plus showing offers to shoppers now | Gives shoppers something in this item | Goes against the intake's exclusion, and is unlikely to fit what 2 weeks is meant to buy |

**Recommendation:** A — it adds only what is needed to check the success measure on real recorded test offers

**Answer (acting):** B, SCP-01 to SCP-03 only. The intent is that the local operator can record a clear, shop-agreed offer. In scope are SCP-01 to SCP-03. Showing offers, coupon claiming and redemption come later. Shop sign-up, shop self-service, video, editing or withdrawing an offer, and deployment are out.

### Q6 — Which shape should the item take for the local operator to record an offer?

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Part by part: the operator states items, price or discount, conditions, start date and end date each on its own, and the offer is not recorded while one is missing | A required part cannot be left out | Stating every part does not make the wording clear, and an unusual offer may fit the parts awkwardly |
| B | Own words: the operator writes one short offer that must contain every part | Can express any offer as one short message | Nothing ensures that every part is there; it depends on the operator's care |
| C | No build: offers are agreed and kept outside the product | Takes none of the 2 weeks | The local operator still cannot create an offer, and the later steps get none from the product |

**Recommendation:** A — the problem starts with an unclear or missing item, discount, condition or validity, and A rules out the missing ones; B leaves that to care alone, and C does not do what was asked

**Answer (acting):** A. The local operator states each part of an offer separately: items, price or discount, conditions, start date and end date, for one shop and with the shop's agreement. An offer with a part missing is not recorded. Plain, short wording is still required.

### Q7 — What should the product keep when the local operator records an offer, and who should see it?

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Keep the offer, the operator's confirmation that the shop agreed, and who recorded it and when | Each offer shows that the operator declared the shop's agreement, and who declared it | The confirmation is the operator's word, not the shop's own |
| B | Keep the offer and who recorded it and when; the shop's agreement is not recorded | Less for the operator to state | If a shop later disputes an offer, nothing shows that agreement was confirmed |

**Recommendation:** A — an offer may be created only with the shop's agreement and the shop is expected to honour it, so the record should show that agreement was confirmed

**Answer (acting):** A. The product keeps each offer, the operator's confirmation that the shop agreed to it, and who recorded it and when. Without that confirmation an offer is not recorded. The shop gives its agreement outside the product and receives nothing from it. Shoppers receive nothing. All data is test data.

### Q8 — What should the local operator record when an offer has no special conditions?

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | The operator says so explicitly, for example "no other conditions"; the conditions part is never left empty | A forgotten condition and no condition cannot be confused, and the shopper is told there are none | The operator has one more thing to state |
| B | The conditions part may be left empty, and empty means there are none | Shorter to record and to read | A forgotten condition looks the same as none, and the shopper may still ask the shop |

**Recommendation:** A — it keeps the rule that a missing part stops the offer being recorded, and answers the shopper's question without a visit or a call

**Answer (acting):** A. Every offer states its conditions. When there are none beyond its items, price or discount and dates, the offer says so, for example "no other conditions". An offer whose conditions are left empty is not recorded.

### Q9 — If an item runs out before the offer's end date, what has the offer promised?

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Each offer states one of the two, as the shop agrees: while stock lasts, or the item is held in stock until the end date | The shop promises only what it can, and the shopper is told which promise it is | For a while-stock-lasts offer, a shopper can still make a wasted trip |
| B | Every offer requires the shop to have the item until the end date | One clear promise, with no offer that ends early | A shop may refuse such offers or fail to keep the promise |
| C | Every offer is while stock lasts, and says so | Easy for a shop to honour | No shopper can ever rely on the item being there |

**Recommendation:** A — the offer must be truthful and agreed by the shop, and shops may differ in what they can promise

**Answer (acting):** A. Each offer states, as the shop has agreed, either that it lasts while stock lasts or that the shop holds the item in stock until the end date. An offer that states neither is not recorded. The statement must be plain enough for a shopper to understand without asking the shop.

### Q10 — Which states can a recorded offer be in, and what happens to it after the local operator records it?

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | By its dates an offer is not started, running or ended, and nobody moves it by hand; an offer whose end date is before its start date, or already past, is not recorded | Says when an offer holds, and stops impossible or dead offers | An offer that has stopped being true still counts as running until its end date |
| B | The only state is recorded; the same two date refusals apply; retiring is left to the item that shows offers | Defines nothing that no step uses yet | The next item has to define when an offer is running |
| C | As A, but no date is refused | No rule beyond what the intake states | An offer that could never be used can be recorded |

**Recommendation:** A — the next steps need to know whether an offer is running, the required dates settle it with no extra action, and refusing impossible dates prevents an offer that could only mislead

**Answer (acting):** A. A recorded offer is not started before its start date, running from its start date through its end date inclusive, and ended after that. Only the dates move it. An offer whose end date is before its start date, or already past when it is being recorded, is not recorded. It cannot be changed or withdrawn in this item. If the shop takes back its agreement or the item runs out, the record stays unchanged and this is handled outside the product.

### Q11 — What result should show that stating offers part by part has failed, and what limit should hold while chasing the success measure?

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Fails if 2 or more of the 10 cannot be stated in the parts without changing or leaving out what was agreed; guardrail: no offer is longer than 40 words across all its parts | Tolerates one odd case while still testing the shape, and keeps offers short | Both numbers are untested |
| B | Fails if even 1 of the 10 cannot be stated that way; guardrail: 30 words | Stricter on truth and shortness | One unusual offer ends the shape, and 30 words may be too tight |
| C | Fails if 3 or more of the 10 cannot be stated that way; guardrail: 60 words | More room for varied offers | Accepts that about a fifth may not fit, and allows longer reading |

**Recommendation:** A — the guardrail stops the success check being passed by adding explanation; one exception in ten shows a case to handle, while two or more puts the shape in doubt

**Answer (acting):** A. The shape fails if 2 or more of the first 10 test offers cannot be stated in the separate parts without changing or leaving out what was agreed, because the product would then record something other than the shop's offer. The guardrail is that no offer is longer than 40 words across all its parts. Both are counted with the success check.

### Q12 — What should be kept of the test offers' wording copied outside the product for the success check, and who sees it?

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Keep the copies of the 10 offers and what the reader said in this item's records, seen by the reader and whoever has access to those records | The success, misfit and word counts can be checked again later | More is kept than the counts alone |
| B | Show the copies to the reader, note only the counts in this item's records, and do not keep the copies | Keeps as little as possible | Nobody can check the counts afterwards |

**Recommendation:** A — the counts decide whether the shape failed, so someone else should be able to check them; the copies hold test data only

**Answer (acting):** A, with a limit. For the success check, a copy of each of the first 10 test offers' wording and what the reader said about it are kept in this item's records, seen by the reader and those with access to the records. They hold test data only, with no real shop's or person's data. The reader is not named or described, and only their answers about the offer wording are noted.

Q4 was answered by the coordinator after the human asked it to decide; all others by the decider bot.

## manifest

```json
{
 "id": "INIT-MK47APP-002",
 "status": "complete",
 "read": [
  "brief",
  ".prayog/programme.json",
  ".prayog/service-catalog-mk47app.yaml"
 ],
 "jobs": [
  {
   "name": "Record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour",
   "actor": "village shopper and shop owner; the local operator records the offer"
  }
 ],
 "objective": {
  "outcome": "A shopper can understand and trust a recorded offer enough to visit the shop, and the shop will honour it",
  "measure": "Test offers a non-author reader can state correctly without asking anyone",
  "must_hold": [
   {
    "id": "OBJ-01",
    "line": "An offer with a required part missing is not recorded"
   },
   {
    "id": "OBJ-02",
    "line": "The operator creates an offer only with the shop's agreement"
   },
   {
    "id": "OBJ-03",
    "line": "Offers are truthful, with conditions visible"
   },
   {
    "id": "OBJ-04",
    "line": "An offer is short and plain, and a shopper can understand it without asking the shop"
   },
   {
    "id": "OBJ-05",
    "line": "Test data only; staff see only what their role needs, and their actions are traceable"
   }
  ],
  "first_release_must": [
   "SCP-01",
   "SCP-02",
   "SCP-03"
  ],
  "may_flex": [],
  "serves": {
   "programme": "live offers per town and coupons redeemed per week",
   "jobs": [
    "Record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour"
   ]
  }
 },
 "shapes": [
  {
   "name": "stated part by part",
   "jobs": [
    "Record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour"
   ],
   "verdict": "chosen",
   "q": "Q6",
   "scope": [
    "SCP-01",
    "SCP-02",
    "SCP-03"
   ]
  },
  {
   "name": "one short offer in the operator's own words",
   "jobs": [
    "Record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour"
   ],
   "verdict": "not-chosen"
  },
  {
   "name": "no-build",
   "jobs": [],
   "verdict": "not-chosen"
  }
 ],
 "adjacent": [],
 "exposures": [],
 "data_flows": [
  {
   "data": "each offer, the operator's confirmation that the shop agreed, and who recorded it and when",
   "to": "the product's records",
   "who_can_see": "nobody through the product in this item",
   "q": "Q7"
  },
  {
   "data": "a copy of each of the first 10 test offers' wording and what the reader said about it (test data only; the reader is not named or described)",
   "to": "this item's records, outside the product",
   "who_can_see": "the reader and those with access to the records",
   "q": "Q12"
  }
 ],
 "problem": {
  "frequency": "not known",
  "cost": "disputes at the counter, or a wasted trip",
  "source": "the intake; no one has been interviewed",
  "evidence": "assumed",
  "workaround": "not known",
  "settled_by": "Q1"
 },
 "why_now": {
  "trigger": "",
  "settled_by": "Q2"
 },
 "budget": {
  "weeks": 2,
  "q": "Q4"
 },
 "scope": {
  "intent": "The local operator can record a clear, shop-agreed offer",
  "q": "Q5",
  "in": [
   {
    "id": "SCP-01",
    "what": "The operator records an offer for one shop, part by part, in short plain words",
    "settled_by": "Q5"
   },
   {
    "id": "SCP-02",
    "what": "An offer is recorded only with the shop's agreement, confirmed by the operator",
    "settled_by": "Q5"
   },
   {
    "id": "SCP-03",
    "what": "The access and traceability policy: staff see only what their role needs, and their actions are traceable",
    "settled_by": "Q5"
   }
  ],
  "out": [
   {
    "what": "shop sign-up",
    "why": "one test shop is preloaded",
    "settled_by": "Q5"
   },
   {
    "what": "shop self-service",
    "why": "shops do not publish offers themselves at launch",
    "settled_by": "Q5"
   },
   {
    "what": "video",
    "why": "an offer's required parts do not need it",
    "settled_by": "Q5"
   },
   {
    "what": "editing or withdrawing an offer",
    "why": "offers are not yet shown to shoppers",
    "settled_by": "Q5"
   },
   {
    "what": "deployment",
    "why": "test data only; the item is not released",
    "settled_by": "Q5"
   }
  ],
  "later": [
   {
    "what": "showing offers to shoppers",
    "why": "the intake says it comes next",
    "settled_by": "Q5"
   },
   {
    "what": "coupon claiming",
    "why": "the intake says it comes next",
    "settled_by": "Q5"
   },
   {
    "what": "redemption",
    "why": "the intake says it follows claiming",
    "settled_by": "Q5"
   }
  ]
 },
 "states": [
  {
   "name": "not started",
   "meaning": "today is before the start date",
   "mover": "the dates only",
   "settled_by": "Q10",
   "scope": [
    "SCP-01"
   ]
  },
  {
   "name": "running",
   "meaning": "today is from the start date through the end date inclusive",
   "mover": "the dates only",
   "settled_by": "Q10",
   "scope": [
    "SCP-01"
   ]
  },
  {
   "name": "ended",
   "meaning": "today is after the end date",
   "mover": "the dates only",
   "settled_by": "Q10",
   "scope": [
    "SCP-01"
   ]
  }
 ],
 "lifecycle": {
  "entity": "offer",
  "stages": {
   "create": {
    "scope": "in",
    "q": "Q10",
    "scp": [
     "SCP-01",
     "SCP-02"
    ]
   },
   "change": {
    "scope": "out",
    "why": "editing is out of scope",
    "q": "Q10"
   },
   "retire": {
    "scope": "in",
    "q": "Q10",
    "scp": [
     "SCP-01"
    ]
   },
   "dependency-lost": {
    "scope": "out",
    "why": "the record stays unchanged; handled outside the product",
    "q": "Q10"
   }
  }
 },
 "thresholds": [
  {
   "for": "success",
   "value": "10 of the first 10 test offers understood by a person who did not write it (shop, items, price or discount, conditions, start and end dates, without asking anyone), checked before the offer-showing item starts, noted in this item's records",
   "q": "Q3"
  },
  {
   "for": "kill",
   "value": "2 or more of the first 10 test offers cannot be stated in the parts without changing or leaving out what was agreed, counted with the success check",
   "behaviour": "the product records something other than the shop's offer",
   "q": "Q11"
  },
  {
   "for": "guardrail",
   "value": "no offer longer than 40 words across all its parts, over the first 10 test offers",
   "q": "Q11"
  }
 ],
 "assumptions": [
  {
   "fact": "unclear offers do cause disputes or wasted trips",
   "evidence": "assumed",
   "of": "problem"
  },
  {
   "fact": "unclear offers lead to disputes or wasted trips",
   "evidence": "assumed",
   "of": "problem"
  },
  {
   "fact": "the later steps cannot start without a recorded offer",
   "evidence": "assumed"
  },
  {
   "fact": "the low harm rating if nothing ships is a provisional judgement, not a measured fact",
   "evidence": "assumed"
  },
  {
   "fact": "a reader who did not write the offer is a fair stand-in for a shopper",
   "evidence": "assumed"
  },
  {
   "fact": "the success numbers (10 of 10) and timing (before the offer-showing item starts) are bot-proposed",
   "evidence": "assumed"
  },
  {
   "fact": "the offers shops make can be stated in these separate parts",
   "evidence": "assumed"
  },
  {
   "fact": "the operator's confirmation is enough to show that the shop agreed",
   "evidence": "assumed"
  },
  {
   "fact": "a shopper reads an explicit \"no other conditions\" as there being none",
   "evidence": "assumed"
  },
  {
   "fact": "some shops cannot promise stock until the end date while others can",
   "evidence": "assumed"
  },
  {
   "fact": "a shopper understands what \"while stock lasts\" means for the trip",
   "evidence": "assumed"
  },
  {
   "fact": "a shopper reads the end date as including that day",
   "evidence": "assumed"
  },
  {
   "fact": "the two date refusals are a provisional product decision",
   "evidence": "assumed"
  },
  {
   "fact": "40 words is short enough for such a shopper",
   "evidence": "assumed"
  },
  {
   "fact": "the kill number (2 of 10) and the guardrail number (40 words) are bot-proposed",
   "evidence": "assumed"
  }
 ],
 "parked": [],
 "challenge": {
  "C1": {
   "verdict": "settled"
  },
  "C2": {
   "verdict": "asked",
   "q": "Q2"
  },
  "C3": {
   "verdict": "asked",
   "q": "Q6"
  },
  "C4": {
   "verdict": "asked",
   "q": "Q7"
  },
  "C5": {
   "verdict": "settled"
  },
  "C6": {
   "verdict": "asked",
   "q": "Q11"
  },
  "C7": {
   "verdict": "asked",
   "q": "Q3"
  },
  "C8": {
   "verdict": "asked",
   "q": "Q10"
  },
  "C9": {
   "verdict": "asked",
   "q": "Q10"
  },
  "C10": {
   "verdict": "asked",
   "q": "Q4"
  },
  "C11": {
   "verdict": "asked",
   "q": "Q1"
  },
  "C12": {
   "verdict": "asked",
   "q": "Q5"
  }
 },
 "questions": [
  {
   "id": "Q1",
   "targets": [
    "C11"
   ],
   "question": "How should the outline record the evidence for the problem, that unclear offers lead to disputes at the counter or wasted trips?",
   "scenario": "The intake states the problem but gives no frequency, cost figure, source or account of what people do today, and says no one has been interviewed. If the problem is taken as assumed, it stays an assumption that only real use or interviews can test.",
   "example": "Problem evidence is assumed. An offer with an unclear item, discount, conditions or validity is believed to lead to disputes at the counter or a wasted trip; how often, and what people do today, are not known, and no one has been interviewed.",
   "options": [
    {
     "id": "A",
     "text": "Assumed: go on with the problem as stated; frequency and today's workaround are recorded as not known, and the cost as the intake words it",
     "pros": "Honest about what is known; no delay",
     "cons": "The item may solve something that happens rarely"
    },
    {
     "id": "B",
     "text": "Observed: you have seen such disputes or wasted trips yourself, and the outline records that as your own observation",
     "pros": "Gives the problem a first-hand source",
     "cons": "Only true if you have seen it; how often it happens is still unmeasured"
    },
    {
     "id": "C",
     "text": "Check first: shoppers and a shop owner are asked about it before the PRD gate, owned by the product manager; if they report no such trouble, the item is re-scoped",
     "pros": "Tests the problem before the PRD is signed",
     "cons": "Holds the PRD gate until real people have been asked, which the team's bots cannot do"
    }
   ],
   "recommendation": "A — nothing supplied shows the problem has been seen, so A records it truthfully; C can only be done by a person, and this piece gives shoppers nothing to use yet",
   "rests_on": "no one has been interviewed and the personas are hypotheses [observed: intake § Context, Facts]; the intake gives no frequency, source or current workaround [observed: docs/intake/INIT-MK47APP-002.md]; unclear offers do cause disputes or wasted trips [assumed]",
   "answer": "A. Problem evidence is assumed. An offer with an unclear item, discount, conditions or validity is believed to lead to disputes at the counter or a wasted trip; how often, and what people do today, are not known, and no one has been interviewed.",
   "answered_by": "acting"
  },
  {
   "id": "Q2",
   "targets": [
    "C2"
   ],
   "question": "What should the outline record as the reason to do this now, and as the harm if nothing ships?",
   "scenario": "The intake gives no date or event that makes offer creation urgent. It says that showing the offer, claiming a coupon and redemption come next. That those steps cannot start without a recorded offer is an assumption.",
   "example": "There is no date or event behind this item. It is done now because it comes before showing the offer, claiming a coupon and redemption. If nothing ships, the harm is low: shoppers lose nothing they have today, but the local operator cannot create an offer for a shop.",
   "options": [
    {
     "id": "A",
     "text": "No trigger: go on because this comes first; if nothing ships, the harm is low: shoppers lose nothing they have today, but the local operator cannot create an offer and the later steps have none to work with",
     "pros": "Claims no urgency that the intake does not give",
     "cons": "Nothing fixes a date by which it is needed"
    },
    {
     "id": "B",
     "text": "The trigger is launch: offers must be able to be created by then, since shops do not publish them themselves at launch; if nothing ships, the harm is high",
     "pros": "Ties the item to an event",
     "cons": "The intake gives no launch date and does not say this item is timed to it"
    }
   ],
   "recommendation": "A — the intake names what follows this item but no date or event, and says this piece alone gives shoppers nothing they can use, so calling the harm high would overstate it",
   "rests_on": "showing the offer, claiming a coupon and then redemption come next [observed: intake, Comes next]; this piece alone gives shoppers nothing they can use [observed: intake, Comes next]; the intake gives no date or event for this item [observed: docs/intake/INIT-MK47APP-002.md]; the later steps cannot start without a recorded offer [assumed]",
   "answer": "A. No date or event behind this item is given. It is done now because it comes before showing the offer, claiming a coupon and redemption. If nothing ships, the immediate harm is low: shoppers lose nothing they have today, but the local operator cannot create an offer for a shop. Assumption: those later steps cannot start without a recorded offer. The low rating is a provisional judgement, not a measured fact.",
   "answered_by": "acting"
  },
  {
   "id": "Q3",
   "targets": [
    "C7"
   ],
   "question": "What should be counted to say that this item succeeded, with what threshold and over what period?",
   "scenario": "The intake wants offers a shopper can understand and a shop will honour, and names live offers per town and coupons redeemed per week. Offers are not shown to shoppers in this item, so neither number can move yet. The numbers in option A are a proposal, not from the intake, and assume that a reader who did not write an offer can stand in for a shopper.",
   "example": "Success is that 10 of the first 10 test offers can each be understood by a person who did not write it: the shop, items, price or discount, conditions and start and end dates, without asking anyone. It is checked before the offer-showing item starts and noted in this item's records. Live offers per town and coupons redeemed per week are served later and are not counted for this item.",
   "options": [
    {
     "id": "A",
     "text": "Clear offers: for the first 10 test offers, a person who did not write each one can say, without asking anyone, the shop, items, price or discount, conditions and start and end dates; 10 of 10, checked before the offer-showing item starts, noted in this item's records",
     "pros": "Counts understanding, which is what the intake asks for",
     "cons": "Needs a person to read them, and that person is only a stand-in for a shopper"
    },
    {
     "id": "B",
     "text": "Complete offers: every offer recorded has items, price or discount, conditions, start date, end date and the shop's agreement; 10 of 10 over the same period",
     "pros": "Simple to check, with no reader needed",
     "cons": "A complete offer can still be impossible to understand"
    },
    {
     "id": "C",
     "text": "The intake's wider measures: live offers per town and coupons redeemed per week, with targets set when offers are shown and redeemed",
     "pros": "Uses the numbers the intake names",
     "cons": "This item cannot be judged by them when it ships"
    }
   ],
   "recommendation": "A — it tests whether an offer can be understood, which completeness alone does not show, and can be checked on test data before any shopper-facing step exists",
   "rests_on": "showing offers to shoppers is out of scope [observed: intake, Out of scope]; a shopper must understand an offer without asking the shop [observed: intake, Rules]; only test data is allowed [observed: intake § Context, Policies]; a reader who did not write the offer is a fair stand-in for a shopper [assumed]",
   "answer": "A. Success is that 10 of the first 10 test offers can each be understood by a person who did not write it: without asking anyone, they can correctly say the shop, items, price or discount, conditions, and start and end dates. Checked before the offer-showing item starts and noted in this item's records. Live offers per town and coupons redeemed per week are served later and not counted for this item. This does not show that real shoppers understand or trust the offers, or that shops honour them.",
   "answered_by": "acting"
  },
  {
   "id": "Q4",
   "targets": [
    "C10"
   ],
   "question": "How many weeks in total is offer creation by the local operator worth?",
   "scenario": "This is a statement of worth, not an estimate, set before the shape is chosen. Candidate shapes, none chosen: each part stated separately; one short offer in the operator's own words containing every part; no build. The intake gives no number of weeks or date.",
   "example": "This item is worth 2 weeks in total. No date is set. This is a statement of worth, not an estimate.",
   "options": [
    {
     "id": "A",
     "text": "2 weeks",
     "pros": "Room for the offer rules and the staff access and traceability policy, while staying a small first step",
     "cons": "Two weeks spent on something shoppers cannot use yet"
    },
    {
     "id": "B",
     "text": "1 week",
     "pros": "Reaches showing and claiming sooner",
     "cons": "Little room for anything beyond the plainest way to record an offer"
    },
    {
     "id": "C",
     "text": "4 weeks",
     "pros": "Room to take more care over how an offer is worded and checked",
     "cons": "A large share of time for a step that gives shoppers nothing on its own"
    }
   ],
   "recommendation": "A — a narrow piece that still carries the rules on clear offers, shop agreement and traceable staff actions; one week leaves little room and four is more than it seems to merit",
   "rests_on": "showing offers, coupons, editing, withdrawing and deployment are out of scope [observed: intake, Out of scope]; staff access must be limited to what the role needs and actions must be traceable [observed: intake § Context, Policies]; this piece alone gives shoppers nothing they can use [observed: intake, Comes next]",
   "answer": "A. This item is worth 2 weeks in total. No date is set. This is a statement of worth, not an estimate.",
   "answered_by": "acting"
  },
  {
   "id": "Q5",
   "targets": [
    "C12"
   ],
   "question": "Which scope should offer creation take on within its 2 weeks?",
   "scenario": "The intake lists rules and exclusions but does not say whether a recorded offer can be read back, or which exclusions merely wait. Read-back is not in the intake's ask; it was raised because the success check needs a second person to read each offer. Common to A and B: SCP-01 the operator creates an offer for one shop; SCP-02 only with the shop's agreement; SCP-03 the staff access and traceability policy. Under A or B, showing offers, coupon claiming and redemption are later; shop sign-up, shop self-service, video, editing or withdrawing, and deployment are out.",
   "example": "The intent is that the local operator can record a clear, shop-agreed offer. In scope are SCP-01 to SCP-04. Showing offers, coupon claiming and redemption come later. Shop sign-up, shop self-service, video, editing or withdrawing an offer, and deployment are out.",
   "options": [
    {
     "id": "A",
     "text": "SCP-01 to SCP-03 plus SCP-04: staff whose role needs it can read a recorded offer back as recorded",
     "pros": "The success check can read the offers actually recorded",
     "cons": "Adds one ability the intake's ask does not name"
    },
    {
     "id": "B",
     "text": "SCP-01 to SCP-03 only",
     "pros": "Stays strictly with what the intake asks",
     "cons": "The success check would have to rely on a copy kept outside the product"
    },
    {
     "id": "C",
     "text": "A, plus showing offers to shoppers now",
     "pros": "Gives shoppers something in this item",
     "cons": "Goes against the intake's exclusion, and is unlikely to fit what 2 weeks is meant to buy"
    }
   ],
   "recommendation": "A — it adds only what is needed to check the success measure on real recorded test offers",
   "rests_on": "the intake asks for creation of an offer and excludes showing, editing and the other items listed [observed: intake, Ask and Out of scope]; the success check needs a person who did not write an offer to read it [observed: Q3]; with offers not shown to shoppers, a wrong test offer reaches no shopper [observed: intake, Out of scope]",
   "answer": "B, SCP-01 to SCP-03 only. The intent is that the local operator can record a clear, shop-agreed offer. In scope are SCP-01 to SCP-03. Showing offers, coupon claiming and redemption come later. Shop sign-up, shop self-service, video, editing or withdrawing an offer, and deployment are out.",
   "answered_by": "acting"
  },
  {
   "id": "Q6",
   "targets": [
    "C3"
   ],
   "question": "Which shape should the item take for the local operator to record an offer?",
   "scenario": "The job is the intake's: record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour. More than one shape could do it, and the intake does not choose between them.",
   "example": "The local operator states each part of an offer separately: the items, the price or discount, the conditions, the start date and the end date, for one shop and with the shop's agreement. An offer with a part missing is not recorded. Plain, short wording is still required of what the operator states.",
   "options": [
    {
     "id": "A",
     "text": "Part by part: the operator states items, price or discount, conditions, start date and end date each on its own, and the offer is not recorded while one is missing",
     "pros": "A required part cannot be left out",
     "cons": "Stating every part does not make the wording clear, and an unusual offer may fit the parts awkwardly"
    },
    {
     "id": "B",
     "text": "Own words: the operator writes one short offer that must contain every part",
     "pros": "Can express any offer as one short message",
     "cons": "Nothing ensures that every part is there; it depends on the operator's care"
    },
    {
     "id": "C",
     "text": "No build: offers are agreed and kept outside the product",
     "pros": "Takes none of the 2 weeks",
     "cons": "The local operator still cannot create an offer, and the later steps get none from the product"
    }
   ],
   "recommendation": "A — the problem starts with an unclear or missing item, discount, condition or validity, and A rules out the missing ones; B leaves that to care alone, and C does not do what was asked",
   "rests_on": "an offer must name its items and price or discount and state its conditions, start date and end date [observed: intake, Rules]; unclear offers lead to disputes or wasted trips [assumed]; the offers shops make can be stated in these separate parts [assumed]",
   "answer": "A. The local operator states each part of an offer separately: items, price or discount, conditions, start date and end date, for one shop and with the shop's agreement. An offer with a part missing is not recorded. Plain, short wording is still required.",
   "answered_by": "acting"
  },
  {
   "id": "Q7",
   "targets": [
    "C4"
   ],
   "question": "What should the product keep when the local operator records an offer, and who should see it?",
   "scenario": "The operator records an offer only with the shop's agreement, and staff actions must be traceable. The intake does not say whether the agreement itself is recorded. Reading offers back is out, so in both options nobody views offers or action records through the product, and shops and shoppers receive nothing from it.",
   "example": "The product keeps each offer, the operator's confirmation that the shop agreed to it, and who recorded it and when. Without that confirmation an offer is not recorded. The shop gives its agreement outside the product and receives nothing from it. Shoppers receive nothing. Nobody views offers or action records through the product in this item. All data is test data.",
   "options": [
    {
     "id": "A",
     "text": "Keep the offer, the operator's confirmation that the shop agreed, and who recorded it and when",
     "pros": "Each offer shows that the operator declared the shop's agreement, and who declared it",
     "cons": "The confirmation is the operator's word, not the shop's own"
    },
    {
     "id": "B",
     "text": "Keep the offer and who recorded it and when; the shop's agreement is not recorded",
     "pros": "Less for the operator to state",
     "cons": "If a shop later disputes an offer, nothing shows that agreement was confirmed"
    }
   ],
   "recommendation": "A — an offer may be created only with the shop's agreement and the shop is expected to honour it, so the record should show that agreement was confirmed",
   "rests_on": "the operator creates an offer only with the shop's agreement [observed: intake, Rules]; staff actions must be traceable and only test data is used [observed: intake § Context, Policies]; shop sign-up and self-service are out, so the shop agrees outside the product [observed: intake, Out of scope]; the operator's confirmation is enough to show that the shop agreed [assumed]",
   "answer": "A. The product keeps each offer, the operator's confirmation that the shop agreed to it, and who recorded it and when. Without that confirmation an offer is not recorded. The shop gives its agreement outside the product and receives nothing from it. Shoppers receive nothing. All data is test data.",
   "answered_by": "acting"
  },
  {
   "id": "Q8",
   "targets": [
    "C8"
   ],
   "question": "What should the local operator record when an offer has no special conditions?",
   "scenario": "An offer states its conditions and is not recorded while a part is missing. The intake does not say what happens when there are none.",
   "example": "Every offer states its conditions. When there are none beyond its items, price or discount and dates, the offer says so, for example \"no other conditions\". An offer whose conditions are left empty is not recorded.",
   "options": [
    {
     "id": "A",
     "text": "The operator says so explicitly, for example \"no other conditions\"; the conditions part is never left empty",
     "pros": "A forgotten condition and no condition cannot be confused, and the shopper is told there are none",
     "cons": "The operator has one more thing to state"
    },
    {
     "id": "B",
     "text": "The conditions part may be left empty, and empty means there are none",
     "pros": "Shorter to record and to read",
     "cons": "A forgotten condition looks the same as none, and the shopper may still ask the shop"
    }
   ],
   "recommendation": "A — it keeps the rule that a missing part stops the offer being recorded, and answers the shopper's question without a visit or a call",
   "rests_on": "an offer states its conditions and a shopper can understand it without asking the shop [observed: intake, Rules]; an offer with a part missing is not recorded [observed: Q6]; a shopper reads an explicit \"no other conditions\" as there being none [assumed]",
   "answer": "A. Every offer states its conditions. When there are none beyond its items, price or discount and dates, the offer says so, for example \"no other conditions\". An offer whose conditions are left empty is not recorded.",
   "answered_by": "acting"
  },
  {
   "id": "Q9",
   "targets": [
    "C8"
   ],
   "question": "If an item runs out before the offer's end date, what has the offer promised?",
   "scenario": "A shop agrees an offer that runs to an end date, and a shopper travels to town after the item has sold out. The intake leaves open whether the offer is \"while stock lasts\" or the shop must hold stock.",
   "example": "Each offer states, as the shop has agreed, either that it lasts while stock lasts or that the shop holds the item in stock until the end date. An offer that states neither is not recorded. The statement must be plain enough for a shopper to understand without asking the shop.",
   "options": [
    {
     "id": "A",
     "text": "Each offer states one of the two, as the shop agrees: while stock lasts, or the item is held in stock until the end date",
     "pros": "The shop promises only what it can, and the shopper is told which promise it is",
     "cons": "For a while-stock-lasts offer, a shopper can still make a wasted trip"
    },
    {
     "id": "B",
     "text": "Every offer requires the shop to have the item until the end date",
     "pros": "One clear promise, with no offer that ends early",
     "cons": "A shop may refuse such offers or fail to keep the promise"
    },
    {
     "id": "C",
     "text": "Every offer is while stock lasts, and says so",
     "pros": "Easy for a shop to honour",
     "cons": "No shopper can ever rely on the item being there"
    }
   ],
   "recommendation": "A — the offer must be truthful and agreed by the shop, and shops may differ in what they can promise",
   "rests_on": "the shopper persona would not return after a missing item, and the personas are unvalidated hypotheses [observed: intake § Context, Facts]; the operator creates an offer only with the shop's agreement [observed: intake, Rules]; some shops cannot promise stock until the end date while others can [assumed]; a shopper understands what \"while stock lasts\" means for the trip [assumed]",
   "answer": "A. Each offer states, as the shop has agreed, either that it lasts while stock lasts or that the shop holds the item in stock until the end date. An offer that states neither is not recorded. The statement must be plain enough for a shopper to understand without asking the shop.",
   "answered_by": "acting"
  },
  {
   "id": "Q10",
   "targets": [
    "C8",
    "C9"
   ],
   "question": "Which states can a recorded offer be in, and what happens to it after the local operator records it?",
   "scenario": "Editing and withdrawing are out, and no shopper sees an offer. The intake gives start and end dates but names no states and does not say whether impossible dates are refused. In every choice an offer runs through its end date; create is in scope; change and withdrawing are out; loss of what the offer depends on is out.",
   "example": "A recorded offer is not started before its start date, running from its start date through its end date, and ended after that. Only the dates move it. An offer whose end date is before its start date or already past is not recorded. It cannot be changed or withdrawn in this item. If the shop takes back its agreement or the item runs out, the record stays unchanged and this is handled outside the product.",
   "options": [
    {
     "id": "A",
     "text": "By its dates an offer is not started, running or ended, and nobody moves it by hand; an offer whose end date is before its start date, or already past, is not recorded",
     "pros": "Says when an offer holds, and stops impossible or dead offers",
     "cons": "An offer that has stopped being true still counts as running until its end date"
    },
    {
     "id": "B",
     "text": "The only state is recorded; the same two date refusals apply; retiring is left to the item that shows offers",
     "pros": "Defines nothing that no step uses yet",
     "cons": "The next item has to define when an offer is running"
    },
    {
     "id": "C",
     "text": "As A, but no date is refused",
     "pros": "No rule beyond what the intake states",
     "cons": "An offer that could never be used can be recorded"
    }
   ],
   "recommendation": "A — the next steps need to know whether an offer is running, the required dates settle it with no extra action, and refusing impossible dates prevents an offer that could only mislead",
   "rests_on": "an offer states a start date and an end date [observed: intake, Rules]; editing or withdrawing an offer is out of scope [observed: intake, Out of scope]; a shopper reads the end date as including that day [assumed]; no real shop or shopper relies on these records while only test data is used [observed: intake § Context, Policies]",
   "answer": "A. A recorded offer is not started before its start date, running from its start date through its end date inclusive, and ended after that. Only the dates move it. An offer whose end date is before its start date, or already past when it is being recorded, is not recorded. It cannot be changed or withdrawn in this item. If the shop takes back its agreement or the item runs out, the record stays unchanged and this is handled outside the product.",
   "answered_by": "acting"
  },
  {
   "id": "Q11",
   "targets": [
    "C6",
    "C7"
   ],
   "question": "What result should show that stating offers part by part has failed, and what limit should hold while chasing the success measure?",
   "scenario": "The item could pass its success check while the separate parts distort what a shop agreed, or while offers grow too long to read. Whether real shops' offers fit these parts is assumed, and test data cannot prove it. The numbers are a proposal, not from the intake. Every choice counts the same first 10 test offers as the success check.",
   "example": "The shape fails if 2 or more of the first 10 test offers cannot be stated in the separate parts without changing or leaving out what was agreed, because the product would then record something other than the shop's offer. The guardrail is that no offer is longer than 40 words across all its parts. Both are counted with the success check and noted in this item's records.",
   "options": [
    {
     "id": "A",
     "text": "Fails if 2 or more of the 10 cannot be stated in the parts without changing or leaving out what was agreed; guardrail: no offer is longer than 40 words across all its parts",
     "pros": "Tolerates one odd case while still testing the shape, and keeps offers short",
     "cons": "Both numbers are untested"
    },
    {
     "id": "B",
     "text": "Fails if even 1 of the 10 cannot be stated that way; guardrail: 30 words",
     "pros": "Stricter on truth and shortness",
     "cons": "One unusual offer ends the shape, and 30 words may be too tight"
    },
    {
     "id": "C",
     "text": "Fails if 3 or more of the 10 cannot be stated that way; guardrail: 60 words",
     "pros": "More room for varied offers",
     "cons": "Accepts that about a fifth may not fit, and allows longer reading"
    }
   ],
   "recommendation": "A — the guardrail stops the success check being passed by adding explanation; one exception in ten shows a case to handle, while two or more puts the shape in doubt",
   "rests_on": "the offer is stated part by part [observed: Q6]; an offer must be short and plain enough for a shopper who prefers not to read much [observed: intake, Rules]; the offers shops make can be stated in these separate parts [assumed]; 40 words is short enough for such a shopper [assumed]",
   "answer": "A. The shape fails if 2 or more of the first 10 test offers cannot be stated in the separate parts without changing or leaving out what was agreed, because the product would then record something other than the shop's offer. The guardrail is that no offer is longer than 40 words across all its parts. Both are counted with the success check.",
   "answered_by": "acting"
  },
  {
   "id": "Q12",
   "targets": [
    "C4"
   ],
   "question": "What should be kept of the test offers' wording copied outside the product for the success check, and who sees it?",
   "scenario": "Offers cannot be read back from the product, so the check reads a copy of each test offer's wording kept outside it. A person who did not write the offer reads it, and the result is noted in this item's records. No earlier answer says whether the copies themselves are kept.",
   "example": "For the success check, a copy of each of the first 10 test offers' wording and what the reader said are kept in this item's records, seen by the reader and those with access to the records. They hold test data only, with no real shop's or person's data.",
   "options": [
    {
     "id": "A",
     "text": "Keep the copies of the 10 offers and what the reader said in this item's records, seen by the reader and whoever has access to those records",
     "pros": "The success, misfit and word counts can be checked again later",
     "cons": "More is kept than the counts alone"
    },
    {
     "id": "B",
     "text": "Show the copies to the reader, note only the counts in this item's records, and do not keep the copies",
     "pros": "Keeps as little as possible",
     "cons": "Nobody can check the counts afterwards"
    }
   ],
   "recommendation": "A — the counts decide whether the shape failed, so someone else should be able to check them; the copies hold test data only",
   "rests_on": "offers cannot be read back from the product [observed: Q5]; the result is noted in this item's records [observed: Q3]; only test data is used [observed: intake § Context, Policies]",
   "answer": "A, with a limit. For the success check, a copy of each of the first 10 test offers' wording and what the reader said about it are kept in this item's records, seen by the reader and those with access to the records. They hold test data only, with no real shop's or person's data. The reader is not named or described, and only their answers about the offer wording are noted.",
   "answered_by": "acting"
  }
 ],
 "handoff": {
  "stage": "write-outline",
  "outcome": "pass"
 }
}
```
