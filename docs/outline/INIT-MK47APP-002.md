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

Every question below was answered by someone acting for the product manager (`acting`), not by the owner. Q13 to Q29 are carried from the readiness log (readiness Q1 to Q17) after the reshape; none was asked again.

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

**Success** (Q29, which replaces the list in Q3): 10 of the first 10 test offers can each be understood by a person who did not write it. Without asking anyone, they can correctly say the shop, items, price or discount, conditions, start and end dates, and whether the offer lasts while stock lasts or the shop holds the item until the end date. Checked before the offer-showing item starts and noted in this item's records.

**Guardrail** (Q11): no offer is longer than 40 words across all its parts. A longer offer is still recorded, and means the guardrail is not met (Q20).

**Limits of the check:**
- It relies on a copy of each offer's wording kept outside the product (Q5). It tests whether wording is understood, not whether the product recorded it correctly.
- It does not show that real shoppers understand or trust the offers, or that shops honour them.
- No reader is named yet, and a bot's reading does not count as this check.

**What is kept for the check** (Q12): a copy of each of the 10 offers' wording and what the reader said about it, in this item's records, seen by the reader and those with access to them. Test data only, with no real shop's or person's data. The reader is not named or described, and only their answers about the offer wording are noted. No retention period is set.

## states

**Offer states** (Q10), moved only by the dates. "Today" is the local date where the shop is (Q25):
- **not started:** before the start date.
- **running:** from the start date through the end date inclusive. It means only that today is within the dates, not that the item is in stock, the shop still agrees, or shoppers can see it.
- **ended:** after the end date.

**Rules for recording:**
- Items, price or discount, conditions, start date and end date are each stated, for one shop. A missing part means the offer is not recorded (Q6).
- When there are no special conditions, the offer says so truthfully; "no other conditions" is an example, not fixed wording (Q8).
- The offer states, as the shop agreed, either that it lasts while stock lasts or that the shop holds the item in stock until the end date. An offer that states neither is not recorded (Q9). A "while stock lasts" offer can still end in a wasted trip.
- The operator confirms the shop's agreement; who recorded the offer and when is kept (Q7).
- An end date before the start date, or already past when recording, means the offer is not recorded (Q10). No minimum or maximum validity is set.

**Rules carried from readiness:**
- The shop is a required part. If it is not stated, or the product does not know it, nothing is recorded and the operator is told so (Q27).
- What the operator states is kept as plain text, exactly as stated, and never acted on. A date that is not a real date counts as not stated (Q24).
- An identical offer stated in a new attempt is recorded separately, with its own agreement confirmation. One attempt sent more than once is recorded once (Q21).
- An attempt with no outcome within 10 seconds has failed and records nothing (Q22). The number is proposed and untested.
- Only recorded offers are traced: who and when. Refused or failed attempts are not kept (Q23).
- "Who recorded it" is the one test operator, never a real person's name. Test records are removed, outside the product, before real shops are used (Q26).
- One test operator is set up in advance. This is a decision, not a checked fact; until then every attempt is refused (Q28).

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

**Later:** showing offers to shoppers, coupon claiming and redemption, as the intake says they come next. Setting up who is a local operator (Q13).

## assumptions

The manifest lists every assumption carried into the PRD. None has been checked. How readiness closed each one is in Q14 to Q19 and Q28.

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
| C7 | asked | Q29 | 10 of 10 understood, stock statement included; guardrail in Q11 |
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

### Q13 — Should this item include a way to set up who is recognised as the local operator, or is that left out or moved to a later phase?

Carried from readiness Q1.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Cut: not this item, and not planned. One test operator is set up in advance, as the test shop is | Stays within the outline's scope and its 2 weeks | Nothing on record says real operators will need a way to be set up |
| B | Later: a later phase, named in the PRD's Later list. In this item one test operator is set up in advance, as the test shop is | Same work now as A, and the need stays on record before real operators use the product | Until that phase, no operator can be added or removed through the product |
| C | Bring in: this item also lets someone set up and remove local operators | The access rule covers how an operator is added, not only who is refused | Adds a role, a flow and its refusals to a 2-week item whose outline does not include them |

**Recommendation:** B — The job works in this item with one test operator, so C adds scope it does not need. B costs the same as A now but does not lose a need that comes back before real operators use the product.

**Answer (acting):** B — Later. Setting up who is a local operator is left to a later phase. In this item one test operator is set up in advance, as the test shop is. Anyone else who tries to record an offer is refused with MSG-07. Adding or removing operators is not part of this item, and no date is set for it. Assumption: that a test operator is set up in advance is inferred by analogy with the test shop, not stated in the intake.

### Q14 — How should the PRD close the assumption its shape depends on: that the offers shops make can be stated in these separate parts?

Carried from readiness Q2.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Accepted risk, judged on test offers only, as the PRD has it: false if 2 or more of the first 10 test offers do not fit without changing or leaving out what was agreed | Nothing changes in the PRD; the result is known within this item | Test offers can be written to fit, so real shops' offers could still fail unnoticed |
| B | Accepted risk, judged on test offers as in A, and again on the first 10 offers from real shops once real shops are used, with the same limit of 2 | Tests what is actually assumed, and keeps the outline's kill threshold as it is | The real answer comes only after this item; the second count is a proposed number, and a later item has to make it |
| C | Refuted: shops' offers do not fit these parts | Stops before 2 weeks are spent on the wrong shape | The item goes back to the outline for another shape, and nothing seen so far shows the assumption is false |

**Recommendation:** B — Only real offers can settle this, and B is the option that says when they will. The worst case in this item is small because no shopper sees an offer, so waiting for real offers costs less than stopping now.

**Answer (acting):** B. ASM-06 is accepted as a risk; it is not confirmed. It is shown false if 2 or more of the first 10 test offers cannot be stated in the parts without changing or leaving out what was agreed. Passing on test offers does not show that real shops' offers fit. Once real shops are used, in a later item, it is judged again on the first 10 offers from real shops, with the same limit of 2. That second count is a proposed number for the later item to confirm; it adds no work and no real shop data to this item. An offer that does not fit is never recorded in a changed form.

### Q15 — How should the PRD close the assumption that the operator's confirmation is enough to show that the shop agreed?

Carried from readiness Q3.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Overridden: decided, without a check, that the confirmation is enough for this item's test data only. Whether it is enough in a dispute stays to be settled before real shops are used | Nothing changes in the requirements; the decision claims no more than this item needs | The record shows only the operator's word, and a later item may need another form of agreement |
| B | Refuted: the confirmation is not enough, and the shop's own agreement has to be shown | A shop could not later say it never agreed | Changes what the outline decided is kept and gives the shop a part in the product, so the item goes back to the outline |
| C | Confirmed: a shop owner has been asked and accepts the operator's word as showing agreement | Closes the question for real shops too | True only if someone has asked, and the answer has to name who asked and the source |

**Recommendation:** A — No real shop is bound by these records, so the operator's word is enough for now, and nobody has asked a shop owner, so C cannot be claimed. B adds a part for the shop that the outline left outside the product.

**Answer (acting):** A. For this item, which holds test data only, the operator's confirmation is taken as showing that the shop agreed. This is a decision, not a checked fact: no shop owner has been asked. Whether it is enough in a dispute is not decided here, and is settled before real shops are used.

### Q16 — How should the PRD close three assumptions which say that some of its limits are provisional and were not set by the owner?

Carried from readiness Q4.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Confirmed, all three: the limits were proposed by a bot. They stand as written until the owner keeps or changes each one in the decision packet | Matches what the papers show; the work goes on | The PRD is built on limits the owner may still change, and changing one later means rework |
| B | Refuted: the owner set these limits | The limits would no longer be provisional | Nothing in the papers shows it; the outline says a bot answered |
| C | Confirmed as in A, but one or more of the limits is changed now: the success number, the date refusals, the kill number or the word limit, each on its own | Corrects a limit before more work rests on it | Changes what the outline decided, so the item goes back to the outline |

**Recommendation:** A — The outline records who gave these answers, so A only states what is already shown. It does not claim that the owner agrees, and no reason has appeared to change a limit now.

**Answer (acting):** A. The success number (10 of 10) and its timing (before the offer-showing item starts), the kill number (2 of 10), the 40-word guardrail and the two date refusals were proposed by a bot. The two date refusals are: end date before start date, and end date already past when recording. They stand as written until the owner keeps or changes each one in the decision packet.

### Q17 — How should the PRD close the two assumptions behind its reason to do this now: that later steps need a recorded offer, and that little harm follows if nothing ships?

Carried from readiness Q5.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | ASM-02 overridden: decided without a check that this item goes first, in the intake's order. ASM-03 confirmed: the rating is a judgement that nobody has measured | Keeps the reason as written and claims no more than is known | If a later step could start without this one, the order was a choice, not a need |
| B | ASM-02 refuted: a later step can start without a recorded offer, for example with made-up offers. ASM-03 confirmed as in A | Would let the later steps start sooner | Weakens the reason to do this item now, so the item goes back to the outline |
| C | ASM-02 overridden as in A. ASM-03 refuted: the harm if nothing ships has been measured | The priority would rest on a measured fact | Nothing in the papers shows a measurement, and the answer has to name who measured it and the source |

**Recommendation:** A — The intake's order is reason enough to go first, and no one has looked at whether a later step could start alone. B and C each need a finding that no paper shows.

**Answer (acting):** A. This item goes first because the intake puts showing the offer, claiming a coupon and redemption after it. That those steps cannot start without a recorded offer is a decision, not a checked fact. The low harm rating is a provisional judgement; nobody has measured it. This confirms only that the rating is unmeasured, not that the harm is low.

### Q18 — How should the PRD close its seven remaining assumptions about how shoppers and shops behave?

Carried from readiness Q6.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Accepted risk, all seven: each stays unproven, with the sign already written in the PRD that would show it false, looked for once real shoppers and shops are involved | The work goes on, and each belief keeps its own test | The problem itself stays unproven while 2 weeks are spent on it |
| B | Accepted risk for six. ASM-01 stays open: the product manager asks shoppers and a shop owner about it and brings the answer before the PRD is signed | Tests the problem before the PRD is signed | The PRD cannot be signed until real people have been asked |
| C | ASM-01 refuted: unclear offers do not cause disputes or wasted trips. The other six are accepted as in A | Stops work on a problem that does not exist | The item is re-scoped, and nothing in the papers shows this |

**Recommendation:** A — With test data only and no shopper seeing an offer, a wrong belief harms no one in this item, and the outline already chose not to hold the PRD for interviews. B is the safer choice if the owner is able to ask real people now.

**Answer (acting):** A. None of these seven is proven; no shopper or shop owner has been asked. Each is accepted as a risk, not confirmed, with the sign that would show it false: ASM-01: shoppers and a shop owner who are asked report no such trouble. ASM-04: a shopper cannot state an offer that passed the check. ASM-08: a shopper asks the shop whether there are other conditions. ASM-09: every shop asked can give the same stock promise. ASM-10: a shopper takes "while stock lasts" to promise that the item will be there. ASM-11: a shopper takes the offer to stop before the end date. ASM-13: a shopper does not finish reading an offer of 40 words or fewer. These signs are looked for once real shoppers and shops are involved, after this item. The test reader's result neither confirms nor closes any of them. If one proves false, the PRD's default if false applies; for ASM-01 the item is re-scoped. Condition given with the answer: if the rubric treats ASM-01 or ASM-09 as a checkable fact rather than a bet, say so and stop; do not relabel it to pass. (Judge's note, not part of the answer: the rubric does treat both as checkable facts, so this question does not settle them: Q7 asks them again and settles them.)

### Q19 — How should the PRD close the two assumptions that can be checked now by asking people: that unclear offers cause disputes or wasted trips, and that shops differ in the stock promise they can make?

Carried from readiness Q7.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Confirmed: people have been asked, and both hold | The problem and the stock rule rest on evidence | True only if someone has asked; the record has to name who and the source |
| B | Refuted: people have been asked, and one or both are false | Stops work on a wrong belief early | The item is re-scoped (ASM-01) or its stock rule changes (ASM-09), so it goes back to the outline |
| C | Overridden: decided to go on without asking. Both are recorded as decisions with no evidence, and the owner sees each one before the PRD is signed | Keeps the outline's choice to go on with an unproven problem; the owner can still ask people first | 2 weeks may be spent on a problem that is rare or absent |
| D | Left open: the product manager asks shoppers and a shop owner, and brings the answers before the PRD is signed | Tests the reason for the item before it is signed | Departs from the outline, which chose not to check first, and the PRD cannot be signed until people have been asked |

**Recommendation:** C — It matches the outline's choice to go on without checking first, and it says openly that there is no evidence. No paper supports A or B, and only a person can do what D asks.

**Answer (acting):** C. That unclear offers cause disputes or wasted trips (ASM-01), and that some shops cannot promise stock until the end date while others can (ASM-09), are decisions to go on without a check, not facts. Nobody has been asked and there is no evidence either way. If ASM-01 is false, the item is re-scoped. If ASM-09 is false, one stock promise could be required of every offer. The owner must see each one separately and accept or change it before the PRD is signed.

### Q20 — Is an offer longer than 40 words refused when the operator asks to record it, or recorded and only counted in the check?

Carried from readiness Q8.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Not refused: the offer is recorded, and the 40 words are only counted in the check of the first 10 test offers | Nobody has to cut an agreed condition to get an offer recorded, and the count shows whether offers really stay short | A long offer can be recorded, and it cannot be edited or withdrawn in this item |
| B | Refused: nothing is recorded, and the operator is told the limit and how many words the offer has | Every recorded offer is short | An operator may drop a condition to fit, so the record would not match what the shop agreed; it adds a refusal and a message based on an untested number |

**Recommendation:** A — A refusal could push the operator to leave out a condition, which is a worse failure than a long offer. It would also make the guardrail always pass, so it would stop showing whether offers are short.

**Answer (acting):** A. An offer longer than 40 words is still recorded. The 40 words are a guardrail: they are counted over the first 10 test offers, and any longer offer among those 10 means the guardrail is not met.

### Q21 — When the operator records, as a new attempt, an offer identical to one already recorded for that shop, is it recorded again or refused?

Carried from readiness Q9.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Recorded as a separate offer, with its own agreement confirmation, who and when | Adds no rule, refusal or message; each record is what the operator stated and confirmed | A copy made by mistake stays, and the item that shows offers has to deal with it |
| B | Refused: nothing is recorded, and the operator is told that the same offer is already recorded for this shop | No identical copies are kept | Adds a refusal and a message, and tells the operator about a recorded offer, which REQ-10 (requirement: no recorded offer is shown) now rules out |

**Recommendation:** A — No shopper sees offers in this item, so a copy misleads nobody yet, and no rule in the intake or outline forbids it. B needs an exception to the rule that recorded offers are not shown.

**Answer (acting):** A. If the operator states an offer identical to one already recorded and asks to record it as a new attempt, it is recorded as a separate offer with its own agreement confirmation, who and when. The operator must confirm the shop's agreement again for the new attempt. One attempt sent more than once is still recorded once. Accepted downside to keep visible: a mistaken copy cannot be withdrawn in this item, and the item that shows offers must decide how to handle identical ones.

### Q22 — How long may the operator wait for an outcome before the attempt to record an offer counts as failed?

Carried from readiness Q10.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | 10 seconds | The operator soon knows whether to try again | On a slow connection, an attempt that needed a little longer counts as failed and has to be made again |
| B | 30 seconds | Fewer slow attempts are counted as failed | The operator may wait half a minute only to be told to try again |

**Recommendation:** A — A failed attempt leaves nothing behind and can simply be made again, so a short limit costs little. The number is cheap to change once real waits can be measured.

**Answer (acting):** A. After asking to record an offer, the operator sees that it is being recorded for at most 10 seconds. If there is no outcome by then, the attempt has failed: nothing from it is recorded, then or later, and the operator is told to try again. The 10 seconds are a proposed number that has not been tested.

### Q23 — Which actions of the local operator are kept so that they can be traced: only offers that were recorded, or refused and failed attempts too?

Carried from readiness Q11.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Recorded offers only: who recorded each one and when | Keeps what the outline decided is kept, and nothing more about staff | A refused or failed attempt leaves no trace, including one without the shop's agreement; this reads the policy narrowly |
| B | Recorded offers, and also each refused or failed attempt: who, when and why it was not recorded, without the offer's wording | Covers every attempt, so repeated tries without agreement or by someone not allowed could be noticed | Keeps more about people than the outline decided, needs an answer for someone the product cannot identify, and nobody can view it in this item |

**Recommendation:** A — Recording is the only action that changes anything in this item, and A keeps exactly what the outline decided. The policy could be read as covering attempts too, so the owner should confirm this narrow reading.

**Answer (acting):** A. In this item the traceable staff action is recording an offer: who recorded it and when is kept with the offer. Attempts that were refused or failed are not kept. Whether they should be is settled before real staff and shops use the product. This is a narrow reading of the traceability policy; keep it visible for the owner. Whether attempts must be traced with real staff and shops is a security and privacy decision for the human.

### Q24 — How is what the operator states about an offer made safe when the product keeps it?

Carried from readiness Q12.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Kept as plain text exactly as stated and never acted on as an instruction. A date that is not a real date counts as not stated, so the offer is refused and the date is named as missing | Changes nothing the shop agreed, and works in any language | Odd characters are kept as they are, no upper length is set, and every later item that shows offers has to treat them as plain text too |
| B | As A, and an offer containing characters outside plain writing is refused, with a message naming the part | Less unusual text is kept | "Plain writing" has to be defined; a currency sign or a local language could be refused by mistake; adds a refusal and a message |

**Recommendation:** A — Never acting on the text is what makes it safe, and A does that without changing what the shop agreed. B could refuse honest offers and does not remove the need for A.

**Answer (acting):** A. What the operator states is kept as plain text, exactly as stated, and is never acted on as an instruction. A date that is not a real date counts as not stated: the offer is not recorded and the operator is told which date is missing. Any later item that shows an offer must treat it as plain text too; this item builds nothing for that. This does not set an upper length for a stated part.

### Q25 — Whose date counts as "today" when the product decides whether an offer is not started, running or ended, and whether its end date is already past?

Carried from readiness Q13.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | The local date where the shop is | An offer runs on the same days the shop honours it, wherever the operator is | The product has to know the local date at each shop |
| B | The local date where the operator is when recording, and where the shop is afterwards | The operator is never refused a date that is still today for them | Two meanings of "today": an offer could be recorded that has already ended at the shop |

**Recommendation:** A — The offer is honoured at the shop, so the shop's date is the one that matters to a shopper. B gives one word two meanings and could let an ended offer be recorded.

**Answer (acting):** A. "Today" is the local date where the shop is. It decides whether an offer is not started, running or ended, and whether its end date is already past when it is being recorded. An offer runs until the end of its end date at the shop.

### Q26 — Whose identity is kept as "who recorded it", and how long do the recorded test offers stay in the product?

Carried from readiness Q14.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Test identity only, and a limit: "who" is the one test operator and never a real person's name, and all recorded test offers are removed before real shops are used | "Not personal" becomes true, and no test offer is left among real ones | The record shows the test operator, not which real person was acting; someone has to do the removal |
| B | Test identity only, as in A, but with no limit set now: how long records stay is settled before real shops are used | Leaves the period to whoever prepares for real shops | How long the records stay remains unknown in this PRD |
| C | A real person's identity is kept: the record is personal data, and needs a reason for holding it and a period | Shows which real person acted | Goes against the policy of test data only, and needs a privacy decision by the human |

**Recommendation:** A — It follows the policy of test data only, and gives the records an end without adding anything to this item. How long real records are kept stays a separate decision for later.

**Answer (acting):** A. "Who recorded it" is the identity of the one test operator, never a real person's name, so the record holds no personal data. The recorded test offers are kept until real shops are to be used, and are removed before then. Removing them is not something the product does in this item. Keep visible for the owner: no one is named to do the removal; if more than one person uses the test identity the record will not show which of them acted; this must be decided again before real staff use the product. (Who answered: the decider bot handed this to the human as a privacy question; the human was shown it and asked the coordinator to decide, and the coordinator chose.)

### Q27 — What happens when the operator asks to record an offer without saying which shop it is for, or names a shop the product does not know?

Carried from readiness Q15.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | The shop is a required part. If it is not stated, nothing is recorded and MSG-02 (message: not recorded, names each missing part) names it. If the product does not know the shop, nothing is recorded and the operator is told so, and told to state a shop the product knows | No offer is recorded for the wrong shop or for none, and the rule still holds when there are more shops | The operator states a shop although only one exists now; adds one more case to a message |
| B | The operator does not state the shop. Every offer in this item belongs to the one preloaded test shop, and the operator sees which shop that is while stating the offer | One less thing to state, and the mistake cannot happen in this item | Holds only while there is one shop; the rule has to be added when a second one comes |

**Recommendation:** A — Which shop an offer belongs to is part of what the shop agreed, so it should be stated and checked like the other parts. B is simpler today but leaves out a rule that the next shop makes necessary.

**Answer (acting):** A. The shop is a required part of an offer. If the operator does not state it, nothing is recorded and the operator is told that the shop is missing. If the product does not know the shop, nothing is recorded, and the operator is told so and told to state a shop the product knows. In this item the only known shop is the preloaded test shop; no way of adding a shop is included. Limit: this does not catch naming a known but wrong shop.

### Q28 — How should the PRD close the assumption that one test operator is already set up before anyone uses this item?

Carried from readiness Q16.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Confirmed: someone has checked that a test operator is provided in advance, as the test shop is | The PRD stays as written and rests on a checked fact | True only if someone has checked; the record has to name who and the source, and no paper read here shows it |
| B | Refuted: no test operator is provided in advance, so this item has to include a way to set one up | The item does not depend on something nobody provides | Reopens Q1: adds a role, a flow and its refusals to a 2-week item, and the PRD goes back for revision |
| C | Overridden: decided, without a check, that one test operator is set up in advance outside the product, as the test shop is. The PRD says that no offer can be recorded until that is done | Keeps the scope chosen in Q1 and says openly that this is a decision, not a fact | No one is named to do it; if it is not done, the item cannot be used or tested |

**Recommendation:** C — Q1 already chose to rely on a test operator set up in advance, and no paper supports claiming A or B. C keeps that choice and makes the dependency visible to the owner.

**Answer (acting):** C. One test operator is set up in advance, outside this item, by analogy with the preloaded test shop. This is a decision, not a checked fact: the intake says only that one test shop is preloaded and says nothing about an operator. Until the test operator is set up, every attempt to record an offer is refused with MSG-07. No one is named to do it yet. Keep visible for the owner: who sets up the test operator, and by when.

### Q29 — Should the success check also require the reader to say which stock promise each test offer makes: while stock lasts, or held in stock until the end date?

Carried from readiness Q17.

| Option | Choice | Pros | Cons |
|---|---|---|---|
| A | Add it: the reader must also say which stock promise the offer makes; 10 of 10 stays | The check covers every required part that bears on the trip | Changes a success measure already carried from the outline, and the check could now fail on one more part |
| B | Leave it out: the check stays as written | Nothing in the outline or the PRD changes | The check can pass without showing that the stock promise can be read from the offer |

**Recommendation:** A — The stock promise decides whether a trip can be wasted, and the reader is already reading the same offer, so the product needs no extra work. It checks only that the promise can be read, not what a shopper expects from it, which stays an accepted risk.

**Answer (acting):** A. Success is that 10 of the first 10 test offers can each be understood by a person who did not write it: without asking anyone, they correctly say the shop, items, price or discount, conditions, start and end dates, and whether the offer lasts while stock lasts or the shop holds the item in stock until the end date. The number (10 of 10), the timing, the 40-word guardrail and the kill limit do not change. This checks only that the reader can tell which stock promise the offer makes. It does not show what a shopper expects from "while stock lasts" (ASM-10, the assumption that a shopper understands it), which stays an accepted risk.

Q4 and Q26 were answered by the coordinator after the human asked it to decide; all others by the decider bot.

## manifest

```json
{
 "id": "INIT-MK47APP-002",
 "status": "complete",
 "read": [
  "brief",
  ".prayog/programme.json",
  ".prayog/service-catalog-mk47app.yaml",
  "docs/readiness/INIT-MK47APP-002/questions.md",
  "docs/outline/INIT-MK47APP-002.md"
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
   "data": "each offer, the operator's confirmation that the shop agreed, and who recorded it (the one test operator's identity, never a real person's name) and when",
   "to": "the product's records, kept until real shops are to be used and removed before then",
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
   },
   {
    "what": "setting up who is a local operator (adding or removing operators)",
    "why": "one test operator is set up in advance in this item; no date is set",
    "settled_by": "Q13"
   }
  ]
 },
 "states": [
  {
   "name": "not started",
   "meaning": "today, the local date where the shop is, is before the start date",
   "mover": "the dates only",
   "settled_by": "Q10",
   "scope": [
    "SCP-01"
   ]
  },
  {
   "name": "running",
   "meaning": "today, the local date where the shop is, is from the start date through the end date inclusive",
   "mover": "the dates only",
   "settled_by": "Q10",
   "scope": [
    "SCP-01"
   ]
  },
  {
   "name": "ended",
   "meaning": "today, the local date where the shop is, is after the end date",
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
   "value": "10 of the first 10 test offers understood by a person who did not write it (shop, items, price or discount, conditions, start and end dates, and whether it lasts while stock lasts or the shop holds the item until the end date, without asking anyone), checked before the offer-showing item starts, noted in this item's records",
   "q": "Q29"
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
  },
  {
   "fact": "one test operator is set up in advance, outside this item; no one is named to do it",
   "evidence": "none"
  },
  {
   "fact": "40 words is short enough for a shopper",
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
   "q": "Q29"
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
  },
  {
   "id": "Q13",
   "targets": [
    "C12"
   ],
   "question": "Should this item include a way to set up who is recognised as the local operator, or is that left out or moved to a later phase?",
   "scenario": "The local operator, Deepak, asks to record an offer for the test shop. REQ-08 (requirement: anyone not recognised as the local operator is refused) needs the product to know who the operator is, but neither the intake nor the outline's scope says how a person becomes one. This surface was found while drafting, so the candidate cannot decide it alone; it is recorded as OPQ-01 (open question: how a person comes to be recognised as the local operator).",
   "example": "Setting up who is a local operator is left to a later phase. In this item one test operator is set up in advance, as the test shop is. Anyone else who tries to record an offer is refused with MSG-07 (message: this person cannot record an offer, and to ask the local operator to record it).",
   "options": [
    {
     "id": "A",
     "text": "Cut: not this item, and not planned. One test operator is set up in advance, as the test shop is",
     "pros": "Stays within the outline's scope and its 2 weeks",
     "cons": "Nothing on record says real operators will need a way to be set up"
    },
    {
     "id": "B",
     "text": "Later: a later phase, named in the PRD's Later list. In this item one test operator is set up in advance, as the test shop is",
     "pros": "Same work now as A, and the need stays on record before real operators use the product",
     "cons": "Until that phase, no operator can be added or removed through the product"
    },
    {
     "id": "C",
     "text": "Bring in: this item also lets someone set up and remove local operators",
     "pros": "The access rule covers how an operator is added, not only who is refused",
     "cons": "Adds a role, a flow and its refusals to a 2-week item whose outline does not include them"
    }
   ],
   "recommendation": "B — The job works in this item with one test operator, so C adds scope it does not need. B costs the same as A now but does not lose a need that comes back before real operators use the product.",
   "rests_on": "the outline's scope is SCP-01 to SCP-03 and names no operator set-up [observed: docs/outline/INIT-MK47APP-002.md, Q5]; staff see only what their role needs and their actions are traceable [observed: intake § Context, Policies]; one test shop is preloaded [observed: intake § Context, Facts]; only test data is used [observed: intake § Context, Policies]; the item is not released [observed: docs/outline/INIT-MK47APP-002.md, Q5]",
   "answer": "B — Later. Setting up who is a local operator is left to a later phase. In this item one test operator is set up in advance, as the test shop is. Anyone else who tries to record an offer is refused with MSG-07. Adding or removing operators is not part of this item, and no date is set for it. Assumption: that a test operator is set up in advance is inferred by analogy with the test shop, not stated in the intake.",
   "answered_by": "acting",
   "carried_from": "readiness Q1"
  },
  {
   "id": "Q14",
   "targets": [
    "C6"
   ],
   "question": "How should the PRD close the assumption its shape depends on: that the offers shops make can be stated in these separate parts?",
   "scenario": "Deepak, the local operator, agrees an offer with a shop and has to state it as items, price or discount, conditions, dates and a stock statement. This is ASM-06 (kill assumption: the offers shops make can be stated in these separate parts). It is assumed, not checked: no shop has been interviewed. If it is false, the product records something other than what the shop agreed. The PRD would show it false only from test offers, and the outline says test data cannot prove it for real shops.",
   "example": "ASM-06 is accepted as a risk. It is shown false if 2 or more of the first 10 test offers cannot be stated in the parts without changing or leaving out what was agreed, or if the same happens with 2 or more of the first 10 offers from real shops once real shops are used. An offer that does not fit is never recorded in a changed form.",
   "options": [
    {
     "id": "A",
     "text": "Accepted risk, judged on test offers only, as the PRD has it: false if 2 or more of the first 10 test offers do not fit without changing or leaving out what was agreed",
     "pros": "Nothing changes in the PRD; the result is known within this item",
     "cons": "Test offers can be written to fit, so real shops' offers could still fail unnoticed"
    },
    {
     "id": "B",
     "text": "Accepted risk, judged on test offers as in A, and again on the first 10 offers from real shops once real shops are used, with the same limit of 2",
     "pros": "Tests what is actually assumed, and keeps the outline's kill threshold as it is",
     "cons": "The real answer comes only after this item; the second count is a proposed number, and a later item has to make it"
    },
    {
     "id": "C",
     "text": "Refuted: shops' offers do not fit these parts",
     "pros": "Stops before 2 weeks are spent on the wrong shape",
     "cons": "The item goes back to the outline for another shape, and nothing seen so far shows the assumption is false"
    }
   ],
   "recommendation": "B — Only real offers can settle this, and B is the option that says when they will. The worst case in this item is small because no shopper sees an offer, so waiting for real offers costs less than stopping now.",
   "rests_on": "test data cannot prove that real shops' offers fit [observed: docs/outline/INIT-MK47APP-002.md, kill-assumption]; no one has been interviewed [observed: intake § Context, Facts]; only test data is used in this item [observed: intake § Context, Policies]; shoppers are not shown offers in this item [observed: intake, Out of scope]; the offers shops make can be stated in these separate parts [assumed: ASM-06]",
   "answer": "B. ASM-06 is accepted as a risk; it is not confirmed. It is shown false if 2 or more of the first 10 test offers cannot be stated in the parts without changing or leaving out what was agreed. Passing on test offers does not show that real shops' offers fit. Once real shops are used, in a later item, it is judged again on the first 10 offers from real shops, with the same limit of 2. That second count is a proposed number for the later item to confirm; it adds no work and no real shop data to this item. An offer that does not fit is never recorded in a changed form.",
   "answered_by": "acting",
   "carried_from": "readiness Q2"
  },
  {
   "id": "Q15",
   "targets": [
    "OBJ-02"
   ],
   "question": "How should the PRD close the assumption that the operator's confirmation is enough to show that the shop agreed?",
   "scenario": "Rajesh, the shop owner, agrees to an offer outside the product, and Deepak, the local operator, confirms it when recording. Under REQ-07 (requirement: no confirmation, no recording) that confirmation is the only sign of the shop's agreement. ASM-07 (assumption: the operator's confirmation is enough to show that the shop agreed) is assumed, not checked: no shop owner has been asked. The PRD already lists, for before real shops are used, whether the confirmation suffices in a dispute.",
   "example": "For this item, which holds test data only, the operator's confirmation is taken as showing that the shop agreed. This is a decision, not a checked fact. Whether it is enough in a dispute is settled before real shops are used.",
   "options": [
    {
     "id": "A",
     "text": "Overridden: decided, without a check, that the confirmation is enough for this item's test data only. Whether it is enough in a dispute stays to be settled before real shops are used",
     "pros": "Nothing changes in the requirements; the decision claims no more than this item needs",
     "cons": "The record shows only the operator's word, and a later item may need another form of agreement"
    },
    {
     "id": "B",
     "text": "Refuted: the confirmation is not enough, and the shop's own agreement has to be shown",
     "pros": "A shop could not later say it never agreed",
     "cons": "Changes what the outline decided is kept and gives the shop a part in the product, so the item goes back to the outline"
    },
    {
     "id": "C",
     "text": "Confirmed: a shop owner has been asked and accepts the operator's word as showing agreement",
     "pros": "Closes the question for real shops too",
     "cons": "True only if someone has asked, and the answer has to name who asked and the source"
    }
   ],
   "recommendation": "A — No real shop is bound by these records, so the operator's word is enough for now, and nobody has asked a shop owner, so C cannot be claimed. B adds a part for the shop that the outline left outside the product.",
   "rests_on": "only test data is used [observed: intake § Context, Policies]; the operator creates an offer only with the shop's agreement [observed: intake, Rules]; the shop agrees outside the product and receives nothing from it [observed: docs/outline/INIT-MK47APP-002.md, Q7]; no one has been interviewed [observed: intake § Context, Facts]",
   "answer": "A. For this item, which holds test data only, the operator's confirmation is taken as showing that the shop agreed. This is a decision, not a checked fact: no shop owner has been asked. Whether it is enough in a dispute is not decided here, and is settled before real shops are used.",
   "answered_by": "acting",
   "carried_from": "readiness Q3"
  },
  {
   "id": "Q16",
   "targets": [
    "C6",
    "C7"
   ],
   "question": "How should the PRD close three assumptions which say that some of its limits are provisional and were not set by the owner?",
   "scenario": "The PRD judges success, failure and offer length by numbers, and refuses some dates. Three entries mark these as provisional: ASM-05 (assumption: the success numbers, 10 of 10, and their timing are bot-proposed), ASM-12 (assumption: the two date refusals are a provisional product decision) and ASM-14 (assumption: the kill number, 2 of 10, and the 40-word guardrail are bot-proposed). The outline already shows this is so: those answers came from the decider bot. What stays open is whether the owner wants the same limits, which only the owner can say.",
   "example": "The success number (10 of 10) and its timing, the kill number (2 of 10), the 40-word guardrail and the two date refusals were proposed by a bot. They stand as written until the owner keeps or changes each one.",
   "options": [
    {
     "id": "A",
     "text": "Confirmed, all three: the limits were proposed by a bot. They stand as written until the owner keeps or changes each one in the decision packet",
     "pros": "Matches what the papers show; the work goes on",
     "cons": "The PRD is built on limits the owner may still change, and changing one later means rework"
    },
    {
     "id": "B",
     "text": "Refuted: the owner set these limits",
     "pros": "The limits would no longer be provisional",
     "cons": "Nothing in the papers shows it; the outline says a bot answered"
    },
    {
     "id": "C",
     "text": "Confirmed as in A, but one or more of the limits is changed now: the success number, the date refusals, the kill number or the word limit, each on its own",
     "pros": "Corrects a limit before more work rests on it",
     "cons": "Changes what the outline decided, so the item goes back to the outline"
    }
   ],
   "recommendation": "A — The outline records who gave these answers, so A only states what is already shown. It does not claim that the owner agrees, and no reason has appeared to change a limit now.",
   "rests_on": "the success numbers and their timing were proposed and answered by the decider bot [observed: docs/outline/INIT-MK47APP-002.md, Q3 and the note after Q12]; the date refusals were answered by the decider bot and are not in the intake [observed: docs/outline/INIT-MK47APP-002.md, Q10 and the note after Q12]; the kill and word numbers were proposed and answered by the decider bot [observed: docs/outline/INIT-MK47APP-002.md, Q11 and the note after Q12]",
   "answer": "A. The success number (10 of 10) and its timing (before the offer-showing item starts), the kill number (2 of 10), the 40-word guardrail and the two date refusals were proposed by a bot. The two date refusals are: end date before start date, and end date already past when recording. They stand as written until the owner keeps or changes each one in the decision packet.",
   "answered_by": "acting",
   "carried_from": "readiness Q4"
  },
  {
   "id": "Q17",
   "targets": [
    "C2"
   ],
   "question": "How should the PRD close the two assumptions behind its reason to do this now: that later steps need a recorded offer, and that little harm follows if nothing ships?",
   "scenario": "The PRD says this item comes first because showing the offer, claiming a coupon and redemption follow it. ASM-02 (assumption: the later steps cannot start without a recorded offer) is not checked: the intake gives the order, not that nothing else could start. ASM-03 (assumption: the low harm rating if nothing ships is a provisional judgement, not a measured fact) only says how sure the rating is, and the outline says the same.",
   "example": "This item goes first because the intake puts showing the offer, claiming a coupon and redemption after it. That those steps cannot start without a recorded offer is a decision, not a checked fact. The low harm rating is a judgement; nobody has measured it.",
   "options": [
    {
     "id": "A",
     "text": "ASM-02 overridden: decided without a check that this item goes first, in the intake's order. ASM-03 confirmed: the rating is a judgement that nobody has measured",
     "pros": "Keeps the reason as written and claims no more than is known",
     "cons": "If a later step could start without this one, the order was a choice, not a need"
    },
    {
     "id": "B",
     "text": "ASM-02 refuted: a later step can start without a recorded offer, for example with made-up offers. ASM-03 confirmed as in A",
     "pros": "Would let the later steps start sooner",
     "cons": "Weakens the reason to do this item now, so the item goes back to the outline"
    },
    {
     "id": "C",
     "text": "ASM-02 overridden as in A. ASM-03 refuted: the harm if nothing ships has been measured",
     "pros": "The priority would rest on a measured fact",
     "cons": "Nothing in the papers shows a measurement, and the answer has to name who measured it and the source"
    }
   ],
   "recommendation": "A — The intake's order is reason enough to go first, and no one has looked at whether a later step could start alone. B and C each need a finding that no paper shows.",
   "rests_on": "showing the offer and claiming a coupon come next, then redemption [observed: intake, Comes next]; the low rating is recorded as a provisional judgement, not a measured fact [observed: docs/outline/INIT-MK47APP-002.md, Q2]; no date or event is given for this item [observed: docs/outline/INIT-MK47APP-002.md, Q2]; the later steps cannot start without a recorded offer [assumed: ASM-02]",
   "answer": "A. This item goes first because the intake puts showing the offer, claiming a coupon and redemption after it. That those steps cannot start without a recorded offer is a decision, not a checked fact. The low harm rating is a provisional judgement; nobody has measured it. This confirms only that the rating is unmeasured, not that the harm is low.",
   "answered_by": "acting",
   "carried_from": "readiness Q5"
  },
  {
   "id": "Q18",
   "targets": [
    "C11",
    "C7"
   ],
   "question": "How should the PRD close its seven remaining assumptions about how shoppers and shops behave?",
   "scenario": "Kavita, the shopper, and Rajesh, the shop owner, have not been asked anything, and no shopper sees an offer in this item. All seven are assumed: ASM-01 (assumption: unclear offers cause disputes or wasted trips), ASM-04 (assumption: a reader who did not write the offer is a fair stand-in for a shopper), ASM-08 (assumption: a shopper reads \"no other conditions\" as there being none), ASM-09 (assumption: some shops cannot promise stock until the end date while others can), ASM-10 (assumption: a shopper understands \"while stock lasts\"), ASM-11 (assumption: a shopper reads the end date as including that day) and ASM-13 (assumption: 40 words is short enough). ASM-01 weighs most: if it is false, the item is re-scoped.",
   "example": "None of these seven is proven. Each is accepted as a risk with the sign that would show it false: ASM-01 if shoppers and a shop owner who are asked report no such trouble; ASM-04 if a shopper cannot state an offer that passed the check; ASM-08 if a shopper asks the shop whether there are other conditions; ASM-09 if every shop asked can give the same stock promise; ASM-10 if a shopper takes \"while stock lasts\" to promise the item; ASM-11 if a shopper takes the offer to stop before the end date; ASM-13 if a shopper does not finish reading an offer of 40 words or fewer. These are looked for once real shoppers and shops are involved.",
   "options": [
    {
     "id": "A",
     "text": "Accepted risk, all seven: each stays unproven, with the sign already written in the PRD that would show it false, looked for once real shoppers and shops are involved",
     "pros": "The work goes on, and each belief keeps its own test",
     "cons": "The problem itself stays unproven while 2 weeks are spent on it"
    },
    {
     "id": "B",
     "text": "Accepted risk for six. ASM-01 stays open: the product manager asks shoppers and a shop owner about it and brings the answer before the PRD is signed",
     "pros": "Tests the problem before the PRD is signed",
     "cons": "The PRD cannot be signed until real people have been asked"
    },
    {
     "id": "C",
     "text": "ASM-01 refuted: unclear offers do not cause disputes or wasted trips. The other six are accepted as in A",
     "pros": "Stops work on a problem that does not exist",
     "cons": "The item is re-scoped, and nothing in the papers shows this"
    }
   ],
   "recommendation": "A — With test data only and no shopper seeing an offer, a wrong belief harms no one in this item, and the outline already chose not to hold the PRD for interviews. B is the safer choice if the owner is able to ask real people now.",
   "rests_on": "no one has been interviewed [observed: intake § Context, Facts]; only test data is used [observed: intake § Context, Policies]; shoppers are not shown offers in this item [observed: intake, Out of scope]; asking shoppers and a shop owner before the PRD is signed was offered and not chosen [observed: docs/outline/INIT-MK47APP-002.md, Q1]",
   "answer": "A. None of these seven is proven; no shopper or shop owner has been asked. Each is accepted as a risk, not confirmed, with the sign that would show it false: ASM-01: shoppers and a shop owner who are asked report no such trouble. ASM-04: a shopper cannot state an offer that passed the check. ASM-08: a shopper asks the shop whether there are other conditions. ASM-09: every shop asked can give the same stock promise. ASM-10: a shopper takes \"while stock lasts\" to promise that the item will be there. ASM-11: a shopper takes the offer to stop before the end date. ASM-13: a shopper does not finish reading an offer of 40 words or fewer. These signs are looked for once real shoppers and shops are involved, after this item. The test reader's result neither confirms nor closes any of them. If one proves false, the PRD's default if false applies; for ASM-01 the item is re-scoped. Condition given with the answer: if the rubric treats ASM-01 or ASM-09 as a checkable fact rather than a bet, say so and stop; do not relabel it to pass. (Judge's note, not part of the answer: the rubric does treat both as checkable facts, so this question does not settle them: Q7 asks them again and settles them.)",
   "answered_by": "acting",
   "carried_from": "readiness Q6"
  },
  {
   "id": "Q19",
   "targets": [
    "C11",
    "C8"
   ],
   "question": "How should the PRD close the two assumptions that can be checked now by asking people: that unclear offers cause disputes or wasted trips, and that shops differ in the stock promise they can make?",
   "scenario": "ASM-01 (assumption: unclear offers cause disputes or wasted trips) and ASM-09 (assumption: some shops cannot promise stock until the end date while others can) are written as beliefs only real use can settle. The PRD's own sign for each is what people say when asked, so the product manager could check both now by asking shoppers and a shop owner. That makes them checkable facts, which cannot be closed as an accepted risk. Nobody has asked. If ASM-01 is false, the item is re-scoped; if ASM-09 is false, one stock promise could be required of every offer.",
   "example": "That unclear offers cause disputes or wasted trips, and that shops differ in the stock promise they can make, are decisions to go on without a check, not facts. Nobody has been asked. If the first is false, the item is re-scoped; if the second is false, one stock promise could be required of every offer.",
   "options": [
    {
     "id": "A",
     "text": "Confirmed: people have been asked, and both hold",
     "pros": "The problem and the stock rule rest on evidence",
     "cons": "True only if someone has asked; the record has to name who and the source"
    },
    {
     "id": "B",
     "text": "Refuted: people have been asked, and one or both are false",
     "pros": "Stops work on a wrong belief early",
     "cons": "The item is re-scoped (ASM-01) or its stock rule changes (ASM-09), so it goes back to the outline"
    },
    {
     "id": "C",
     "text": "Overridden: decided to go on without asking. Both are recorded as decisions with no evidence, and the owner sees each one before the PRD is signed",
     "pros": "Keeps the outline's choice to go on with an unproven problem; the owner can still ask people first",
     "cons": "2 weeks may be spent on a problem that is rare or absent"
    },
    {
     "id": "D",
     "text": "Left open: the product manager asks shoppers and a shop owner, and brings the answers before the PRD is signed",
     "pros": "Tests the reason for the item before it is signed",
     "cons": "Departs from the outline, which chose not to check first, and the PRD cannot be signed until people have been asked"
    }
   ],
   "recommendation": "C — It matches the outline's choice to go on without checking first, and it says openly that there is no evidence. No paper supports A or B, and only a person can do what D asks.",
   "rests_on": "no one has been interviewed [observed: intake § Context, Facts]; asking shoppers and a shop owner before the PRD is signed was offered and not chosen [observed: docs/outline/INIT-MK47APP-002.md, Q1]; only test data is used [observed: intake § Context, Policies]; shoppers are not shown offers in this item [observed: intake, Out of scope]",
   "answer": "C. That unclear offers cause disputes or wasted trips (ASM-01), and that some shops cannot promise stock until the end date while others can (ASM-09), are decisions to go on without a check, not facts. Nobody has been asked and there is no evidence either way. If ASM-01 is false, the item is re-scoped. If ASM-09 is false, one stock promise could be required of every offer. The owner must see each one separately and accept or change it before the PRD is signed.",
   "answered_by": "acting",
   "carried_from": "readiness Q7"
  },
  {
   "id": "Q20",
   "targets": [
    "C7",
    "OBJ-04"
   ],
   "question": "Is an offer longer than 40 words refused when the operator asks to record it, or recorded and only counted in the check?",
   "scenario": "Deepak, the local operator, states an offer with several conditions and it comes to more than 40 words across its parts. The outline sets 40 words as a guardrail over the first 10 test offers; it does not say whether the product refuses a longer one. That is OPQ-02 (open question: is an offer longer than 40 words refused?). Whether 40 is the right number is ASM-13 (assumption: 40 words is short enough), which is untested.",
   "example": "An offer longer than 40 words is still recorded. The 40 words are a guardrail: they are counted over the first 10 test offers, and any longer offer means the guardrail is not met.",
   "options": [
    {
     "id": "A",
     "text": "Not refused: the offer is recorded, and the 40 words are only counted in the check of the first 10 test offers",
     "pros": "Nobody has to cut an agreed condition to get an offer recorded, and the count shows whether offers really stay short",
     "cons": "A long offer can be recorded, and it cannot be edited or withdrawn in this item"
    },
    {
     "id": "B",
     "text": "Refused: nothing is recorded, and the operator is told the limit and how many words the offer has",
     "pros": "Every recorded offer is short",
     "cons": "An operator may drop a condition to fit, so the record would not match what the shop agreed; it adds a refusal and a message based on an untested number"
    }
   ],
   "recommendation": "A — A refusal could push the operator to leave out a condition, which is a worse failure than a long offer. It would also make the guardrail always pass, so it would stop showing whether offers are short.",
   "rests_on": "40 words is a guardrail counted with the success check [observed: docs/outline/INIT-MK47APP-002.md, Q11]; leaving out what was agreed counts as a failure of the shape [observed: docs/outline/INIT-MK47APP-002.md, Q11]; offers must be truthful, with conditions visible [observed: intake § Context, Facts]; 40 words is short enough for a shopper [assumed: ASM-13]",
   "answer": "A. An offer longer than 40 words is still recorded. The 40 words are a guardrail: they are counted over the first 10 test offers, and any longer offer among those 10 means the guardrail is not met.",
   "answered_by": "acting",
   "carried_from": "readiness Q8"
  },
  {
   "id": "Q21",
   "targets": [
    "C9"
   ],
   "question": "When the operator records, as a new attempt, an offer identical to one already recorded for that shop, is it recorded again or refused?",
   "scenario": "Deepak, the local operator, records an offer, sees MSG-01 (message: the offer was recorded), and later states the same offer again, perhaps because he forgot. REQ-06 (requirement: one attempt sent more than once is recorded once) does not cover this, because it is a new attempt. That is OPQ-03 (open question: what happens to an identical offer in a new attempt?). He cannot look up what is recorded, and cannot withdraw a copy in this item.",
   "example": "If the operator states an offer identical to one already recorded and asks to record it as a new attempt, it is recorded as a separate offer with its own agreement confirmation, who and when. One attempt sent more than once is still recorded once.",
   "options": [
    {
     "id": "A",
     "text": "Recorded as a separate offer, with its own agreement confirmation, who and when",
     "pros": "Adds no rule, refusal or message; each record is what the operator stated and confirmed",
     "cons": "A copy made by mistake stays, and the item that shows offers has to deal with it"
    },
    {
     "id": "B",
     "text": "Refused: nothing is recorded, and the operator is told that the same offer is already recorded for this shop",
     "pros": "No identical copies are kept",
     "cons": "Adds a refusal and a message, and tells the operator about a recorded offer, which REQ-10 (requirement: no recorded offer is shown) now rules out"
    }
   ],
   "recommendation": "A — No shopper sees offers in this item, so a copy misleads nobody yet, and no rule in the intake or outline forbids it. B needs an exception to the rule that recorded offers are not shown.",
   "rests_on": "shoppers are not shown offers in this item [observed: intake, Out of scope]; reading a recorded offer back is out of scope [observed: docs/outline/INIT-MK47APP-002.md, non-goals]; the intake's rules do not mention identical offers [observed: intake, Rules]; only test data is used [observed: intake § Context, Policies]",
   "answer": "A. If the operator states an offer identical to one already recorded and asks to record it as a new attempt, it is recorded as a separate offer with its own agreement confirmation, who and when. The operator must confirm the shop's agreement again for the new attempt. One attempt sent more than once is still recorded once. Accepted downside to keep visible: a mistaken copy cannot be withdrawn in this item, and the item that shows offers must decide how to handle identical ones.",
   "answered_by": "acting",
   "carried_from": "readiness Q9"
  },
  {
   "id": "Q22",
   "targets": [
    "C9"
   ],
   "question": "How long may the operator wait for an outcome before the attempt to record an offer counts as failed?",
   "scenario": "Deepak, the local operator, has asked to record an offer and sees MSG-04 (message: the offer is being recorded, wait). REQ-04 (requirement: a visible wait with a limit) needs a duration, and no paper gives one. That is OPQ-04 (open question: how long may the operator wait?). Once the limit passes, he sees MSG-05 (message: not recorded, try again), and nothing from that attempt may be recorded later. Either number is a proposal: nothing has been built, so no wait has been measured.",
   "example": "After asking to record an offer, the operator sees that it is being recorded for at most 10 seconds. If there is no outcome by then, the attempt has failed: nothing from it is recorded, then or later, and the operator is told to try again. The 10 seconds are a proposed number that has not been tested.",
   "options": [
    {
     "id": "A",
     "text": "10 seconds",
     "pros": "The operator soon knows whether to try again",
     "cons": "On a slow connection, an attempt that needed a little longer counts as failed and has to be made again"
    },
    {
     "id": "B",
     "text": "30 seconds",
     "pros": "Fewer slow attempts are counted as failed",
     "cons": "The operator may wait half a minute only to be told to try again"
    }
   ],
   "recommendation": "A — A failed attempt leaves nothing behind and can simply be made again, so a short limit costs little. The number is cheap to change once real waits can be measured.",
   "rests_on": "an attempt that passes the limit records nothing, then or later, and can be tried again [observed: docs/prd/INIT-MK47APP-002/1.md, REQ-05 and JRN-03]; no duration is given in the intake or the outline [observed: docs/intake/INIT-MK47APP-002.md and docs/outline/INIT-MK47APP-002.md]; the product's services are planned, not live [observed: .prayog/programme.json]",
   "answer": "A. After asking to record an offer, the operator sees that it is being recorded for at most 10 seconds. If there is no outcome by then, the attempt has failed: nothing from it is recorded, then or later, and the operator is told to try again. The 10 seconds are a proposed number that has not been tested.",
   "answered_by": "acting",
   "carried_from": "readiness Q10"
  },
  {
   "id": "Q23",
   "targets": [
    "C4"
   ],
   "question": "Which actions of the local operator are kept so that they can be traced: only offers that were recorded, or refused and failed attempts too?",
   "scenario": "Deepak, the local operator, records an offer, or tries to and is refused or fails. The intake's policy says staff actions are traceable, without saying which. REQ-09 (requirement: who recorded an offer and when is kept) covers recorded offers only. That is OPQ-05 (open question: which staff actions are kept as traceable?).",
   "example": "In this item the traceable staff action is recording an offer: who recorded it and when is kept with the offer. Attempts that were refused or failed are not kept. Whether they should be is settled before real staff and shops use the product.",
   "options": [
    {
     "id": "A",
     "text": "Recorded offers only: who recorded each one and when",
     "pros": "Keeps what the outline decided is kept, and nothing more about staff",
     "cons": "A refused or failed attempt leaves no trace, including one without the shop's agreement; this reads the policy narrowly"
    },
    {
     "id": "B",
     "text": "Recorded offers, and also each refused or failed attempt: who, when and why it was not recorded, without the offer's wording",
     "pros": "Covers every attempt, so repeated tries without agreement or by someone not allowed could be noticed",
     "cons": "Keeps more about people than the outline decided, needs an answer for someone the product cannot identify, and nobody can view it in this item"
    }
   ],
   "recommendation": "A — Recording is the only action that changes anything in this item, and A keeps exactly what the outline decided. The policy could be read as covering attempts too, so the owner should confirm this narrow reading.",
   "rests_on": "what is kept is the offer, the agreement confirmation, who and when [observed: docs/outline/INIT-MK47APP-002.md, Q7]; staff actions are traceable, with no list of which [observed: intake § Context, Policies]; nobody views action records through the product in this item [observed: docs/outline/INIT-MK47APP-002.md, Q7]; only test data is used [observed: intake § Context, Policies]",
   "answer": "A. In this item the traceable staff action is recording an offer: who recorded it and when is kept with the offer. Attempts that were refused or failed are not kept. Whether they should be is settled before real staff and shops use the product. This is a narrow reading of the traceability policy; keep it visible for the owner. Whether attempts must be traced with real staff and shops is a security and privacy decision for the human.",
   "answered_by": "acting",
   "carried_from": "readiness Q11"
  },
  {
   "id": "Q24",
   "targets": [
    "C4"
   ],
   "question": "How is what the operator states about an offer made safe when the product keeps it?",
   "scenario": "Deepak, the local operator, states the items, price or discount, conditions, dates and stock statement, and the product keeps them. Anything a person states could contain text that a computer would act on, or a date that does not exist, and a later item will show these offers to shoppers. The outline does not cover this. It is OPQ-06 (open question: how is what the operator states made safe when stored?).",
   "example": "What the operator states is kept as plain text, exactly as stated, and is never acted on as an instruction. A date that is not a real date counts as not stated: the offer is not recorded and the operator is told which date is missing. Any later item that shows an offer treats it as plain text too.",
   "options": [
    {
     "id": "A",
     "text": "Kept as plain text exactly as stated and never acted on as an instruction. A date that is not a real date counts as not stated, so the offer is refused and the date is named as missing",
     "pros": "Changes nothing the shop agreed, and works in any language",
     "cons": "Odd characters are kept as they are, no upper length is set, and every later item that shows offers has to treat them as plain text too"
    },
    {
     "id": "B",
     "text": "As A, and an offer containing characters outside plain writing is refused, with a message naming the part",
     "pros": "Less unusual text is kept",
     "cons": "\"Plain writing\" has to be defined; a currency sign or a local language could be refused by mistake; adds a refusal and a message"
    }
   ],
   "recommendation": "A — Never acting on the text is what makes it safe, and A does that without changing what the shop agreed. B could refuse honest offers and does not remove the need for A.",
   "rests_on": "no part is changed from what was stated [observed: docs/prd/INIT-MK47APP-002/1.md, CTR-01]; changing what was agreed counts as a failure of the shape [observed: docs/outline/INIT-MK47APP-002.md, Q11]; showing offers to shoppers comes in a later item [observed: intake, Comes next]; an offer with a missing part is not recorded [observed: docs/outline/INIT-MK47APP-002.md, Q6]",
   "answer": "A. What the operator states is kept as plain text, exactly as stated, and is never acted on as an instruction. A date that is not a real date counts as not stated: the offer is not recorded and the operator is told which date is missing. Any later item that shows an offer must treat it as plain text too; this item builds nothing for that. This does not set an upper length for a stated part.",
   "answered_by": "acting",
   "carried_from": "readiness Q12"
  },
  {
   "id": "Q25",
   "targets": [
    "C8"
   ],
   "question": "Whose date counts as \"today\" when the product decides whether an offer is not started, running or ended, and whether its end date is already past?",
   "scenario": "Deepak, the local operator, records an offer close to midnight, or from a place where the date differs from the shop's. \"Today\" decides two things: STA-01 (state: not started), STA-02 (state: running) and STA-03 (state: ended), and the refusal in REQ-03 (requirement: an end date already past is refused). The outline settles the states by date but not whose date. That is OPQ-07 (open question: whose \"today\" is used?).",
   "example": "\"Today\" is the local date where the shop is. It decides whether an offer is not started, running or ended, and whether its end date is already past when it is being recorded. An offer runs until the end of its end date at the shop.",
   "options": [
    {
     "id": "A",
     "text": "The local date where the shop is",
     "pros": "An offer runs on the same days the shop honours it, wherever the operator is",
     "cons": "The product has to know the local date at each shop"
    },
    {
     "id": "B",
     "text": "The local date where the operator is when recording, and where the shop is afterwards",
     "pros": "The operator is never refused a date that is still today for them",
     "cons": "Two meanings of \"today\": an offer could be recorded that has already ended at the shop"
    }
   ],
   "recommendation": "A — The offer is honoured at the shop, so the shop's date is the one that matters to a shopper. B gives one word two meanings and could let an ended offer be recorded.",
   "rests_on": "an offer belongs to one shop [observed: intake, Rules]; the shop honours the offer [observed: intake § Context, People]; an offer runs through its end date inclusive, and only the dates move it [observed: docs/outline/INIT-MK47APP-002.md, Q10]",
   "answer": "A. \"Today\" is the local date where the shop is. It decides whether an offer is not started, running or ended, and whether its end date is already past when it is being recorded. An offer runs until the end of its end date at the shop.",
   "answered_by": "acting",
   "carried_from": "readiness Q13"
  },
  {
   "id": "Q26",
   "targets": [
    "C4"
   ],
   "question": "Whose identity is kept as \"who recorded it\", and how long do the recorded test offers stay in the product?",
   "scenario": "Deepak, the local operator, records an offer, and the product keeps who did it and when. The PRD calls this record \"not personal: test data only\", but who recorded an offer is personal data if it names a real person. It also sets no period for keeping the records. PDC-07 (decision: the offer, the agreement confirmation, who and when are kept) settles neither point. The copies kept outside the product for the success check are not part of this question; the outline settled those.",
   "example": "\"Who recorded it\" is the identity of the one test operator, never a real person's name, so the record holds no personal data. The recorded test offers are kept until real shops are to be used, and are removed before then. Removing them is not something the product does in this item.",
   "options": [
    {
     "id": "A",
     "text": "Test identity only, and a limit: \"who\" is the one test operator and never a real person's name, and all recorded test offers are removed before real shops are used",
     "pros": "\"Not personal\" becomes true, and no test offer is left among real ones",
     "cons": "The record shows the test operator, not which real person was acting; someone has to do the removal"
    },
    {
     "id": "B",
     "text": "Test identity only, as in A, but with no limit set now: how long records stay is settled before real shops are used",
     "pros": "Leaves the period to whoever prepares for real shops",
     "cons": "How long the records stay remains unknown in this PRD"
    },
    {
     "id": "C",
     "text": "A real person's identity is kept: the record is personal data, and needs a reason for holding it and a period",
     "pros": "Shows which real person acted",
     "cons": "Goes against the policy of test data only, and needs a privacy decision by the human"
    }
   ],
   "recommendation": "A — It follows the policy of test data only, and gives the records an end without adding anything to this item. How long real records are kept stays a separate decision for later.",
   "rests_on": "only test data is used [observed: intake § Context, Policies]; one test operator is set up in advance in this item [observed: Q1]; how long records are kept is to be settled before real shops are used [observed: docs/outline/INIT-MK47APP-002.md, assumptions]; withdrawing an offer is out of scope [observed: intake, Out of scope]",
   "answer": "A. \"Who recorded it\" is the identity of the one test operator, never a real person's name, so the record holds no personal data. The recorded test offers are kept until real shops are to be used, and are removed before then. Removing them is not something the product does in this item. Keep visible for the owner: no one is named to do the removal; if more than one person uses the test identity the record will not show which of them acted; this must be decided again before real staff use the product. (Who answered: the decider bot handed this to the human as a privacy question; the human was shown it and asked the coordinator to decide, and the coordinator chose.)",
   "answered_by": "acting",
   "carried_from": "readiness Q14"
  },
  {
   "id": "Q27",
   "targets": [
    "OBJ-01"
   ],
   "question": "What happens when the operator asks to record an offer without saying which shop it is for, or names a shop the product does not know?",
   "scenario": "Deepak, the local operator, states every part of an offer but not the shop, or gets the shop wrong. An offer belongs to one shop, yet REQ-01 (requirement: an offer with every required part is recorded) does not list the shop among the required parts, and REQ-02 (requirement: a missing part is refused) does not mention it. One test shop is preloaded and no shop can be added in this item. No open question in the PRD covers this case.",
   "example": "The shop is a required part of an offer. If the operator does not state it, nothing is recorded and the operator is told that the shop is missing. If the product does not know the shop, nothing is recorded, and the operator is told so and told to state a shop the product knows.",
   "options": [
    {
     "id": "A",
     "text": "The shop is a required part. If it is not stated, nothing is recorded and MSG-02 (message: not recorded, names each missing part) names it. If the product does not know the shop, nothing is recorded and the operator is told so, and told to state a shop the product knows",
     "pros": "No offer is recorded for the wrong shop or for none, and the rule still holds when there are more shops",
     "cons": "The operator states a shop although only one exists now; adds one more case to a message"
    },
    {
     "id": "B",
     "text": "The operator does not state the shop. Every offer in this item belongs to the one preloaded test shop, and the operator sees which shop that is while stating the offer",
     "pros": "One less thing to state, and the mistake cannot happen in this item",
     "cons": "Holds only while there is one shop; the rule has to be added when a second one comes"
    }
   ],
   "recommendation": "A — Which shop an offer belongs to is part of what the shop agreed, so it should be stated and checked like the other parts. B is simpler today but leaves out a rule that the next shop makes necessary.",
   "rests_on": "an offer belongs to one shop [observed: intake, Rules]; one test shop is preloaded [observed: intake § Context, Facts]; shop sign-up is out of scope [observed: intake, Out of scope]; the shop is among what is kept with an offer but not among the required parts [observed: docs/prd/INIT-MK47APP-002/1.md, CTR-01 and REQ-01]",
   "answer": "A. The shop is a required part of an offer. If the operator does not state it, nothing is recorded and the operator is told that the shop is missing. If the product does not know the shop, nothing is recorded, and the operator is told so and told to state a shop the product knows. In this item the only known shop is the preloaded test shop; no way of adding a shop is included. Limit: this does not catch naming a known but wrong shop.",
   "answered_by": "acting",
   "carried_from": "readiness Q15"
  },
  {
   "id": "Q28",
   "targets": [
    "C4"
   ],
   "question": "How should the PRD close the assumption that one test operator is already set up before anyone uses this item?",
   "scenario": "Deepak, the local operator, asks to record an offer for the test shop. Under REQ-08 (requirement: anyone not recognised as the local operator is refused), the product must already recognise him. Q1 moved setting up operators to a later phase and relied on one test operator being set up in advance. ASM-15 (assumption: a test operator is set up in advance) records that this was inferred from the preloaded test shop. The intake does not say it, and nobody has checked it. If it is false, every attempt is refused and no offer can be recorded.",
   "example": "One test operator is set up in advance, outside the product, as the test shop is. This is a decision, not a checked fact: the intake mentions only the test shop. Until it is done, every attempt to record an offer is refused with MSG-07 (message: this person cannot record an offer, and to ask the local operator to record it). No one is named to do it yet.",
   "options": [
    {
     "id": "A",
     "text": "Confirmed: someone has checked that a test operator is provided in advance, as the test shop is",
     "pros": "The PRD stays as written and rests on a checked fact",
     "cons": "True only if someone has checked; the record has to name who and the source, and no paper read here shows it"
    },
    {
     "id": "B",
     "text": "Refuted: no test operator is provided in advance, so this item has to include a way to set one up",
     "pros": "The item does not depend on something nobody provides",
     "cons": "Reopens Q1: adds a role, a flow and its refusals to a 2-week item, and the PRD goes back for revision"
    },
    {
     "id": "C",
     "text": "Overridden: decided, without a check, that one test operator is set up in advance outside the product, as the test shop is. The PRD says that no offer can be recorded until that is done",
     "pros": "Keeps the scope chosen in Q1 and says openly that this is a decision, not a fact",
     "cons": "No one is named to do it; if it is not done, the item cannot be used or tested"
    }
   ],
   "recommendation": "C — Q1 already chose to rely on a test operator set up in advance, and no paper supports claiming A or B. C keeps that choice and makes the dependency visible to the owner.",
   "rests_on": "setting up operators was moved to a later phase, with one test operator set up in advance [observed: Q1]; the intake says one test shop is preloaded and does not mention a test operator [observed: intake § Context, Facts]; the product's services are planned, not live [observed: .prayog/programme.json]; only test data is used [observed: intake § Context, Policies]",
   "answer": "C. One test operator is set up in advance, outside this item, by analogy with the preloaded test shop. This is a decision, not a checked fact: the intake says only that one test shop is preloaded and says nothing about an operator. Until the test operator is set up, every attempt to record an offer is refused with MSG-07. No one is named to do it yet. Keep visible for the owner: who sets up the test operator, and by when.",
   "answered_by": "acting",
   "carried_from": "readiness Q16"
  },
  {
   "id": "Q29",
   "targets": [
    "C7"
   ],
   "question": "Should the success check also require the reader to say which stock promise each test offer makes: while stock lasts, or held in stock until the end date?",
   "scenario": "Deepak, the local operator, records an offer with its stock statement, which is a required part. The success check in PDC-03 (decision: the success measure, 10 of 10) asks a reader for the shop, items, price or discount, conditions, and start and end dates, but not the stock statement. So all 10 offers could pass while the reader cannot tell which promise any of them makes. The success measure was answered before the stock statement was decided, and no later question revisited the list. This came from the red team's attack on candidate 1.",
   "example": "Success is that 10 of the first 10 test offers can each be understood by a person who did not write it: without asking anyone, they correctly say the shop, items, price or discount, conditions, start and end dates, and whether the offer lasts while stock lasts or the shop holds the item until the end date.",
   "options": [
    {
     "id": "A",
     "text": "Add it: the reader must also say which stock promise the offer makes; 10 of 10 stays",
     "pros": "The check covers every required part that bears on the trip",
     "cons": "Changes a success measure already carried from the outline, and the check could now fail on one more part"
    },
    {
     "id": "B",
     "text": "Leave it out: the check stays as written",
     "pros": "Nothing in the outline or the PRD changes",
     "cons": "The check can pass without showing that the stock promise can be read from the offer"
    }
   ],
   "recommendation": "A — The stock promise decides whether a trip can be wasted, and the reader is already reading the same offer, so the product needs no extra work. It checks only that the promise can be read, not what a shopper expects from it, which stays an accepted risk.",
   "rests_on": "the success check lists no stock statement [observed: docs/outline/INIT-MK47APP-002.md, Q3]; an offer that states neither stock promise is not recorded, and the statement must be understood without asking the shop [observed: docs/outline/INIT-MK47APP-002.md, Q9]; a shopper understands what \"while stock lasts\" means for the trip [assumed: ASM-10]",
   "answer": "A. Success is that 10 of the first 10 test offers can each be understood by a person who did not write it: without asking anyone, they correctly say the shop, items, price or discount, conditions, start and end dates, and whether the offer lasts while stock lasts or the shop holds the item in stock until the end date. The number (10 of 10), the timing, the 40-word guardrail and the kill limit do not change. This checks only that the reader can tell which stock promise the offer makes. It does not show what a shopper expects from \"while stock lasts\" (ASM-10, the assumption that a shopper understands it), which stays an accepted risk.",
   "answered_by": "acting",
   "carried_from": "readiness Q17"
  }
 ],
 "handoff": {
  "stage": "write-outline",
  "outcome": "pass"
 }
}
```
