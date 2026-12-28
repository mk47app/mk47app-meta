---
contract-version: "3"
skill: write-prd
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
supersedes: null
---

# PRD — INIT-MK47APP-002: Operator creates an offer for a shop

## summary

- Job: record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour.
- Shape: the local operator states the offer part by part, so that a required part cannot be left out. 2 weeks in total.
- An offer is recorded only with the shop's agreement, confirmed by the operator. Nothing is shown to shoppers or read back.
- No live PRD is changed. Supersedes nothing.
- The problem is assumed, not observed. Whether real shops' offers fit the parts is a kill assumption (ASM-06), accepted as a risk with ASM-04, ASM-08, ASM-10, ASM-11 and ASM-13.
- Questions were answered by someone acting for the product manager. The decision packet records the owner adopting those answers, and two added rules, by general go-ahead, not one at a time.
- ASM-01 and ASM-09 were decided without asking anyone; the owner accepts or changes each before signing.
- ASM-15: a test operator set up in advance is a decision, not a checked fact. No one is named to set it up.
- Added from the packet: a changed part needs the shop's agreement confirmed again (PDC-33), and none of the first 10 test offers may state an agreed term changed or left out (PDC-34).

## intent

An offer with an unclear item, discount, conditions or validity leads to disputes at the counter, or a wasted trip. This is assumed (ASM-01).

**Today:** what people do instead is not known. No one has been interviewed.

**After:** the local operator can record a clear, shop-agreed offer. This item alone gives shoppers nothing they can use. Showing the offer, claiming a coupon and redemption come next.

## job

**Job:** record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour.

**Problem evidence:** status **assumed**. How often it happens is not known. The cost is disputes at the counter, or a wasted trip. The source is the intake; no one has been interviewed. Today's workaround is not known.

**Shapes considered:**

| Shape | Verdict |
|---|---|
| Stated part by part | chosen: a required part cannot be left out |
| One short offer in the operator's own words | not chosen: nothing ensures every part is there |
| No build | not chosen: the operator still could not create an offer |

**Objective**

- Outcome: A shopper can understand and trust a recorded offer enough to visit the shop, and the shop will honour it.
- Measure: Test offers a non-author reader can state correctly without asking anyone.
- What any shape keeps:
  - OBJ-01: An offer with a required part missing is not recorded.
  - OBJ-02: The operator creates an offer only with the shop's agreement.
  - OBJ-03: Offers are truthful, with conditions visible.
  - OBJ-04: An offer is short and plain, and a shopper can understand it without asking the shop.
  - OBJ-05: Test data only; staff see only what their role needs, and their actions are traceable.
- First release must have SCP-01, SCP-02 and SCP-03. Nothing may flex.
- Serves: live offers per town and coupons redeemed per week. Neither is counted by this item.

## why-now

No date or event is given. It is done now because it comes before showing the offer, claiming a coupon and redemption. If nothing ships, the immediate harm is low (a provisional judgement): shoppers lose nothing they have today, but the local operator cannot create an offer for a shop.

This item goes first because the intake puts showing the offer, claiming a coupon and redemption after it. That those steps cannot start without a recorded offer is a decision, not a checked fact (ASM-02). The low harm rating is a provisional judgement that nobody has measured (ASM-03).

## success-measure

**Success:** 10 of the first 10 test offers can each be understood by a person who did not write it. Without asking anyone, they correctly say the shop, items, price or discount, conditions, start and end dates, and whether the offer lasts while stock lasts or the shop holds the item in stock until the end date. Checked before the offer-showing item starts and noted in this item's records.

**Guardrail:** no offer is longer than 40 words across all its parts, over the same first 10 test offers.

**Second guardrail:** 0 of the first 10 test offers state an agreed term changed or left out. The agreed terms of each offer are written down before it is stated, and the copy of the offer kept outside the product is compared with them.

**Kill:** the shape fails if 2 or more of the first 10 test offers cannot be stated in the separate parts without changing or leaving out what was agreed, because the product would then record something other than the shop's offer. A single misfit does not fail the shape, but does not permit recording that offer in a changed form. Passing on test offers does not show that real shops' offers fit: once real shops are used, in a later item, ASM-06 is judged again on their first 10 offers with the same limit of 2 (a proposed number for that item to confirm; it adds no work and no real shop data here).

**Who set the limits:** a bot proposed the success number and its timing, the kill number, the 40-word guardrail and the two date refusals. They stand as written until the owner keeps or changes each one.

**Limits of the check:**

- It relies on a copy of each offer's wording kept outside the product. It tests whether wording is understood, not whether the product recorded it correctly.
- It does not show that real shoppers understand or trust the offers, or that shops honour them.
- It checks that the reader can tell which stock promise an offer makes, not what a shopper expects from "while stock lasts" (ASM-10, an accepted risk).
- No reader is named yet, and a bot's reading does not count as this check.

## actors

| Actor | Part in this item |
|---|---|
| Local operator (Deepak) | Records the offer for a shop. The only actor who acts in the product. In this item one test operator is set up in advance and is the only one recognised. |
| Shop owner (Rajesh) | Agrees to the offer outside the product and honours it. Receives nothing from the product. For this item's test data, the operator's confirmation is taken as showing that the shop agreed; this is a decision, not a checked fact (ASM-07). |
| Village shopper (Kavita) | The offer is written so that she can understand it. Sees nothing in this item. |
| Test reader (not named) | A person who did not write a test offer, who reads a copy of it outside the product for the success check. |
| Anyone who is not the local operator | Cannot record an offer. |

The three named personas are hypotheses.

## capabilities

| CAP | Capability | Journeys |
|---|---|---|
| CAP-01 | Record one shop's offer, part by part, in short plain words | JRN-01, JRN-02, JRN-03 |
| CAP-02 | Record an offer only with the shop's agreement | JRN-01, JRN-02 |
| CAP-03 | Limit recording to the role that needs it, and keep staff actions traceable | JRN-01, JRN-04 |

## requirements

| REQ | CAP | Condition / event | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | The local operator asks to record an offer with every required part stated, a shop the product knows, the shop's agreement confirmed for this attempt and acceptable dates. The required parts are: the shop; items; price or discount; conditions; start date; end date; and whether it lasts while stock lasts or the shop holds the item in stock until the end date | The offer is recorded for that shop with the parts exactly as stated, as STA-01 or STA-02 by its dates; the operator sees MSG-01. It is recorded however many words it has, and an offer identical to one already recorded for that shop is recorded as a separate offer with its own agreement confirmation, who and when | a test |
| REQ-02 | CAP-01 | The operator asks to record an offer with any required part missing, including the shop, nothing stated at all, empty conditions, neither or both of the two stock statements, or a date that is not a real date | Nothing is recorded; the operator sees MSG-02 | a test |
| REQ-11 | CAP-01 | The operator asks to record an offer for a shop the product does not know. In this item the only known shop is the preloaded test shop | Nothing is recorded; the operator sees MSG-08 | a test |
| REQ-03 | CAP-01 | The end date is before the start date, or already past when the offer is being recorded, by the local date where the shop is | Nothing is recorded; the operator sees MSG-03 | a test |
| REQ-04 | CAP-01 | The operator has asked to record an offer and the outcome is not yet known | The operator sees MSG-04 until the outcome is known, for no longer than 10 seconds (a proposed number that has not been tested); after that the attempt has failed (REQ-05) | a test |
| REQ-05 | CAP-01 | The attempt cannot be completed: the offer cannot be kept, only some of the offer, the agreement confirmation, who and when can be kept, or no outcome is reached within 10 seconds | Nothing from that attempt is recorded, then or later; the operator sees MSG-05 | a test |
| REQ-06 | CAP-01 | One attempt to record is sent more than once | The offer is recorded once; the operator sees MSG-01 | a test |
| REQ-07 | CAP-02 | The operator asks to record an offer without confirming that the shop agreed to it. A confirmation counts only for the parts as they stand when it is given: if any part is changed afterwards, the operator has not confirmed until they confirm again | Nothing is recorded; the operator sees MSG-06 | a test |
| REQ-08 | CAP-03 | A person who is not recognised as the local operator, including one the product cannot identify, tries to record an offer | Nothing is recorded; the person sees MSG-07 | a test |
| REQ-09 | CAP-03 | An offer is recorded | Who recorded it and when is kept with the offer and the agreement confirmation; "who" is the identity of the one test operator, never a real person's name. Refused and failed attempts are not kept | a test |
| REQ-10 | CAP-03 | Any person uses the product after offers have been recorded | No recorded offer and no record of who did what is shown to them through the product | an inspection |

More than three requirements per capability on average: CAP-01 carries each way one recording can end, and a missing part and an unknown shop have different triggers.

## journeys

| JRN | Steps | CAPs |
|---|---|---|
| JRN-01 | 1. The operator states the shop, the items, price or discount, conditions, start date, end date and the stock statement; they see each part as they state it. When there are no special conditions they say so truthfully. 2. The operator confirms that the shop agreed; they see the confirmation as given. 3. The operator asks to record the offer; they see MSG-04. 4. The offer is recorded as STA-01 or STA-02 by its dates, with who and when; they see MSG-01. 5. If that same attempt is sent more than once, the offer is still recorded once; they see MSG-01. | CAP-01, CAP-02, CAP-03 |
| JRN-02 | 1. The operator asks to record an offer with a part missing, an unknown shop, unacceptable dates or no agreement confirmation, which includes a part changed since the confirmation was given and not confirmed again; they see MSG-04. 2. The operator sees MSG-02, MSG-03, MSG-06 or MSG-08 for each thing wrong; nothing is recorded. 3. The operator corrects it with what the shop agreed, confirms the shop's agreement again if any part changed, and asks again; they see MSG-04, then MSG-01. | CAP-01, CAP-02 |
| JRN-03 | 1. The operator asks to record a complete offer; they see MSG-04. 2. The attempt cannot be completed, or 10 seconds pass; they see MSG-05 and nothing is recorded. 3. The operator tries again; they see MSG-04, then MSG-01 or MSG-05. | CAP-01 |
| JRN-04 | 1. A person who is not the local operator tries to record an offer. 2. They see MSG-07; nothing is recorded. | CAP-03 |

How a recording is described to the operator does not include reading a recorded offer back.

## negative-paths

| REQ | Condition | Required behaviour | Why it matters |
|---|---|---|---|
| REQ-02 | Empty or missing: a required part is not stated (CAP-01) | Refused, naming the missing parts | A missing part is where the dispute or wasted trip starts |
| REQ-11 | Error: the product does not know the shop (CAP-01) | Refused, saying to state a shop the product knows | No offer is recorded against a shop that is not there; naming a known but wrong shop is not caught |
| REQ-03 | Error: the dates cannot be true (CAP-01) | Refused | An offer that could never be used would only mislead |
| REQ-04 | Waiting (CAP-01) | A visible waiting state, with a bound after which it is failure | The operator must not be left guessing whether it was recorded |
| REQ-05 | Unavailable or partial: the offer cannot be kept whole (CAP-01, CAP-03) | Nothing recorded; the operator is told | Half an offer, or an offer with no agreement or author, cannot be trusted |
| REQ-06 | Repeat: one attempt sent twice (CAP-01) | Recorded once | One attempt is one statement and one confirmation; a second copy would be a record the operator did not ask for. A new attempt with an identical offer is a different case (REQ-01) |
| REQ-07 | No agreement confirmation, or a part changed since it was given (CAP-02) | Refused | An offer the shop did not agree to will not be honoured |
| REQ-08 | Unauthorized (CAP-02, CAP-03) | Refused | Only the operator may declare a shop's agreement |

## contracts

No new boundary between services or external systems: the only parties are the local operator and the product. The shop agrees outside the product and receives nothing from it, and the success check's copies are kept by hand outside it. What is kept, and that it is kept whole, once and as stated, is in REQ-01, REQ-05, REQ-06 and REQ-09. Which services hold the record is for the impact map.

## nfr

| Area | Statement |
|---|---|
| Security | Only the local operator can record an offer (REQ-08). Every part the operator states is untrusted input that is stored: it is kept as plain text exactly as stated and is never acted on as an instruction, and a date that is not a real date counts as not stated (REQ-02). No upper length is set for a part. Any later item that shows an offer treats it as plain text too; this item builds nothing for that. |
| Reliability | All of an offer or none of it (REQ-05); one attempt records once (REQ-06). |
| Performance | The operator has an outcome within 10 seconds (REQ-04, REQ-05), a proposed number that has not been tested. |
| Observability | The traceable staff action in this item is recording an offer: who recorded it and when is kept (REQ-09). Refused and failed attempts are not kept; whether they should be is settled before real staff and shops use the product. |
| Privacy | Test data only, with no real shop's or person's data. Data flows are below. |
| Migration / compatibility | N/A: there is no earlier offer record. |
| Rollback | N/A: the item is not released and holds test data only. |
| Operations | N/A: deployment is out of scope. |

**Data flows**

| Data | From | To | Who can see it | How long | Basis |
|---|---|---|---|---|---|
| Each offer, the operator's confirmation that the shop agreed, and who recorded it and when | the local operator | the product's records | nobody through the product in this item | until real shops are to be used; removed before then, not by the product in this item | not personal: test data only, and "who" is the test operator, never a real person's name |
| A copy of each of the first 10 test offers' wording, its agreed terms written down before it is stated, and what the reader said about it; the reader is not named or described, and only their answers about the offer wording are noted | the local operator and the test reader | this item's records, outside the product | the reader and those with access to the records | no period set | not personal: test data only |

## constraints

- **Budget:** 2 weeks in total. No date is set. It is a statement of worth, not an estimate.
- Test data only. One test shop is preloaded and no shop can be added.
- One test operator is set up in advance, outside this item, by analogy with the preloaded test shop. This is a decision, not a checked fact: the intake says only that one test shop is preloaded and says nothing about an operator. Until the test operator is set up, every attempt to record an offer is refused with MSG-07. No one is named to do it yet (ASM-15).
- "Today" is the local date where the shop is.
- Staff see only what their role needs, and their actions are traceable.
- An offer belongs to one shop and is short and plain. Plain words and truthfulness rest on the operator and the shop; the product does not judge them.
- The item is not released.

## non-goals

**Won't**

| What | Why |
|---|---|
| shop sign-up | one test shop is preloaded |
| shop self-service | shops do not publish offers themselves at launch |
| video | an offer's required parts do not need it |
| editing or withdrawing an offer | offers are not yet shown to shoppers |
| deployment | test data only; the item is not released |
| reading a recorded offer back | the scope is what the intake asks; the success check uses a copy kept outside the product (PDC-05) |

**Later**

| What | Why |
|---|---|
| showing offers to shoppers | the intake says it comes next |
| coupon claiming | the intake says it comes next |
| redemption | the intake says it follows claiming |
| setting up who is a local operator (adding or removing operators) | the job works in this item with one test operator set up in advance; no date is set |

**Adjacent live PRDs:** none. There is no live PRD.

**Discovered:** setting up who is a local operator. The job needs the product to recognise the operator, and drafting found that no scope item set that up. The outline now names it as later (PDC-14): no operator is added or removed through the product in this item.

**To settle beyond this item**

- The "while stock lasts" question was the human's own. Its answer was given by someone acting and needs their confirmation.
- Before real shops are used: whether the operator's confirmation suffices in a dispute; how long real records are kept; and the recorded test offers are removed. No one is named to remove them.
- Before real staff use the product: if more than one person uses the test identity the record does not show which of them acted, so identity is decided again.
- Before real staff and shops use the product: whether refused and failed attempts must be traced. This is a security and privacy decision for the human; keeping recordings only is a narrow reading of the traceability policy.
- The item that shows offers needs a way to stop an offer the shop can no longer honour, has to decide how to handle identical offers (a mistaken copy cannot be withdrawn in this item), and treats what was stated as plain text.
- A person who did not write the test offers has to be named for the success check.
- Who sets up the test operator, and by when. No one is named.

## assumptions

No shopper or shop owner has been asked anything. ASM-01 to ASM-15 carry the outline's words; ASM-15 was first raised in readiness. ASM-03, ASM-05, ASM-12 and ASM-14 are confirmed only as to where a judgement or a limit came from.

| ASM | Assumption | Evidence | Depends | Default if false | Confirm by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | unclear offers do cause disputes or wasted trips (also: unclear offers lead to disputes or wasted trips) | assumed | REQ-02 | The item is re-scoped | PM, readiness | overridden: Decided to go on without asking anyone; no evidence either way (PDC-20). The owner accepts or changes this before signing |
| ASM-02 | the later steps cannot start without a recorded offer | assumed | REQ-01 | The reason to do it now is reconsidered | PM, readiness | overridden: Decided without a check that this item goes first, in the intake's order (PDC-18) |
| ASM-03 | the low harm rating if nothing ships is a provisional judgement, not a measured fact | observed | REQ-01 | The priority is reconsidered | PM, readiness | confirmed: Confirms only that the rating is unmeasured, not that the harm is low. Checked by the decider bot (an agent acting for the product manager) reading the papers, no person; source: the outline's answer on the reason to do this now, with product-foundation/personas.md line 4 as the decider bot cites it (PDC-18) |
| ASM-04 | a reader who did not write the offer is a fair stand-in for a shopper | assumed | REQ-01 | The success check is repeated with shoppers | PM, release | accepted-risk: Unproven; the test reader's result does not close it (PDC-19). Shown false if a shopper cannot state an offer that passed the check |
| ASM-05 | the success numbers (10 of 10) and timing (before the offer-showing item starts) are bot-proposed | observed | REQ-01 | The owner sets other numbers | PM, readiness | confirmed: Checked by the decider bot (an agent acting for the product manager), 2026-12-27; source: the outline's answers marked acting on the success measure, the offer states and the failure limit, compared with the intake. Not a human and not independent: the decider bot authored those answers. Confirms only where the limits came from (PDC-17) |
| ASM-06 | the offers shops make can be stated in these separate parts (**kill**) | assumed | REQ-01, REQ-02 | The shape fails | PM, release | accepted-risk: Not confirmed. Shown false if 2 or more of the first 10 test offers do not fit, and judged again on the first 10 real shops' offers in a later item with the same limit (PDC-15). Shown false if 2 or more of the first 10 test offers, or of the first 10 offers from real shops once used, cannot be stated in the parts without changing or leaving out what was agreed |
| ASM-07 | the operator's confirmation is enough to show that the shop agreed | assumed | REQ-07 | Another form of the shop's agreement is needed before real shops are used | PM, readiness | overridden: Decided for this item's test data only; no shop owner has been asked; a dispute is not decided (PDC-16) |
| ASM-08 | a shopper reads an explicit "no other conditions" as there being none | assumed | REQ-01, REQ-02 | The wording for no conditions is changed | PM, release | accepted-risk: Unproven; the test reader's result does not close it (PDC-19). Shown false if a shopper asks the shop whether there are other conditions |
| ASM-09 | some shops cannot promise stock until the end date while others can | assumed | REQ-01 | One stock promise could be required of every offer | PM, readiness | overridden: Decided to go on without asking anyone; no evidence either way (PDC-21). The owner accepts or changes this before signing |
| ASM-10 | a shopper understands what "while stock lasts" means for the trip | assumed | REQ-01 | The stock statement is reworded | PM, release | accepted-risk: Unproven; the test reader's result does not close it (PDC-19). Shown false if a shopper takes it to promise that the item will be there |
| ASM-11 | a shopper reads the end date as including that day | assumed | REQ-03 | The offer's wording states that the end date is included | PM, release | accepted-risk: Unproven; the test reader's result does not close it (PDC-19). Shown false if a shopper takes the offer to stop before the end date |
| ASM-12 | the two date refusals are a provisional product decision | observed | REQ-03 | The refusals are changed | PM, readiness | confirmed: Checked by the decider bot (an agent acting for the product manager), 2026-12-27; source: the outline's answers marked acting on the success measure, the offer states and the failure limit, compared with the intake. Not a human and not independent: the decider bot authored those answers. Confirms only where the limits came from (PDC-17) |
| ASM-13 | 40 words is short enough for such a shopper (also: 40 words is short enough for a shopper) | assumed | REQ-01 | A lower limit is set | PM, release | accepted-risk: Unproven; the test reader's result does not close it (PDC-19). Shown false if a shopper does not finish reading an offer of 40 words or fewer |
| ASM-14 | the kill number (2 of 10) and the guardrail number (40 words) are bot-proposed | observed | REQ-01 | The owner sets other numbers | PM, readiness | confirmed: Checked by the decider bot (an agent acting for the product manager), 2026-12-27; source: the outline's answers marked acting on the success measure, the offer states and the failure limit, compared with the intake. Not a human and not independent: the decider bot authored those answers. Confirms only where the limits came from (PDC-17) |
| ASM-15 | one test operator is set up in advance, outside this item; no one is named to do it (inferred by analogy with the preloaded test shop, not stated in the intake) | none | REQ-08 | Setting up an operator has to be decided for this item | PM, readiness | overridden: One test operator is set up in advance, outside this item, by analogy with the preloaded test shop. This is a decision, not a checked fact: the intake says only that one test shop is preloaded and says nothing about an operator. Until the test operator is set up, every attempt to record an offer is refused with MSG-07. No one is named to do it yet. (PDC-30) |

## decisions

Outline, readiness and promote answers were given by someone acting for the product manager, not by the owner. The readiness answers were carried into the outline, which is the source named for them below. The budget answer and the answer on the operator's identity and test records were chosen by the coordinator after the human asked it to decide; the other outline answers by the decider bot. The decision packet, resolved later, records the owner adopting recommendations by general go-ahead; its entries say they were not put to the owner separately. PDC-33 and PDC-34 come from it.

| PDC | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|
| PDC-01 | Problem evidence | assumed; observed; check first | assumed | Nothing supplied shows the problem has been seen | outline, "evidence for the problem" |
| PDC-02 | Why now | no trigger; launch | no trigger, low harm | The intake names what follows but no date or event | outline, "reason to do this now" |
| PDC-03 | Success measure | clear offers; complete offers; wider measures | clear offers, 10 of 10 | It tests whether an offer can be understood, which completeness alone does not | outline, "counted to say that this item succeeded" |
| PDC-04 | Budget | 2, 1 or 4 weeks | 2 weeks | A narrow piece that still carries the offer, agreement and traceability rules | outline, "weeks in total" |
| PDC-05 | Scope | with read-back; without; with showing offers | SCP-01 to SCP-03, without read-back | It stays with what the intake asks | outline, "which scope" |
| PDC-06 | Shape | part by part; own words; no build | part by part | It rules out a missing part | outline, "which shape" |
| PDC-07 | What is kept on recording | with the agreement confirmation; without | offer, confirmation, who and when | The record should show that agreement was confirmed | outline, "what should the product keep" |
| PDC-08 | No special conditions | say so; leave empty | say so | A forgotten condition and no condition cannot be confused | outline, "no special conditions" |
| PDC-09 | Stock promise | one of two; always held; always while stock lasts | one of the two, as the shop agrees | Shops may differ in what they can promise | outline, "item runs out" |
| PDC-10 | Offer states | dated states; recorded only; no date refused | not started, running, ended, moved by dates only; impossible or past dates refused | Says when an offer holds and stops impossible offers | outline, "states can a recorded offer be in" |
| PDC-11 | Offer lifecycle | same question | create in; change out; ends by date; loss of what it depends on out | Editing and withdrawing are out, and no shopper sees an offer | outline, "states can a recorded offer be in" |
| PDC-12 | Kill and guardrail | 2 of 10 and 40 words; 1 and 30; 3 and 60 | 2 of 10 and 40 words | One exception shows a case to handle, two or more puts the shape in doubt | outline, "failed, and what limit" |
| PDC-13 | Copies for the success check | keep; do not keep | keep, with no reader named or described | The counts should be checkable by someone else | outline, "kept of the test offers' wording" |
| PDC-14 | Setting up a local operator | cut; later; bring-in | later: one test operator is set up in advance; anyone else is refused | The job works with one test operator, and later keeps the need on record | outline, "set up who is recognised as the local operator" (carried from readiness) |
| PDC-15 | Offers fitting the parts (ASM-06) | accepted on test offers; also on real shops' offers; refuted | accepted risk, judged on test offers and again on real shops' offers | Only real offers can settle it, and no shopper sees an offer in this item | outline, "offers shops make can be stated in these separate parts" (carried from readiness) |
| PDC-16 | The operator's word for agreement (ASM-07) | enough for test data; not enough; confirmed by an owner | taken as enough for test data only; a dispute not decided | No real shop is bound by these records | outline, "operator's confirmation is enough to show that the shop agreed" (carried from readiness) |
| PDC-17 | Limits a bot proposed (ASM-05, ASM-12, ASM-14) | confirmed as bot-proposed; set by the owner; change one now | bot-proposed; they stand until the owner keeps or changes each | It matches what the papers show and claims no agreement by the owner | outline, "limits are provisional and were not set by the owner" (carried from readiness) |
| PDC-18 | Reason to do this now (ASM-02, ASM-03) | go first by decision; a later step can start alone; harm measured | this item goes first, unchecked; the harm rating is unmeasured | The intake's order is reason enough, and nobody has looked at another order | outline, "two assumptions behind its reason to do this now" (carried from readiness) |
| PDC-19 | Beliefs only real use tests (ASM-04, ASM-08, ASM-10, ASM-11, ASM-13) | accept; keep one open; refute one | accepted as risks, each with its sign | With test data only and no shopper seeing an offer, a wrong belief harms no one in this item | outline, "seven remaining assumptions about how shoppers and shops behave" (carried from readiness) |
| PDC-20 | Go on without checking that unclear offers cause harm (ASM-01) | confirmed; refuted; go on without asking; ask first | go on without asking; the owner accepts or changes it | It keeps the outline's choice and says openly there is no evidence | outline, "two assumptions that can be checked now by asking people" (carried from readiness) |
| PDC-21 | Go on without checking that shops differ on stock promises (ASM-09) | confirmed; refuted; go on without asking; ask first | go on without asking; the owner accepts or changes it | It keeps the outline's choice and says openly there is no evidence | outline, "two assumptions that can be checked now by asking people" (carried from readiness) |
| PDC-22 | An offer over 40 words | record and count; refuse | recorded; the words are only counted, and any longer offer in the first 10 means the guardrail is not met | A refusal could push the operator to leave out a condition | outline, "offer longer than 40 words refused" (carried from readiness) |
| PDC-23 | An identical offer in a new attempt | separate offer; refused | a separate offer, with agreement confirmed again | It adds no rule or message, and no shopper sees offers yet; a mistaken copy cannot be withdrawn | outline, "offer identical to one already recorded" (carried from readiness) |
| PDC-24 | How long the operator waits | 10 seconds; 30 seconds | 10 seconds, untested | A failed attempt leaves nothing behind and can be made again | outline, "how long may the operator wait" (carried from readiness) |
| PDC-25 | Which staff actions are traced | recordings only; also refused and failed attempts | recordings only | Recording is the only action that changes anything; a narrow reading the owner should see | outline, "actions of the local operator are kept so that they can be traced" (carried from readiness) |
| PDC-26 | Making stated text safe | plain text never acted on; also refuse odd characters | plain text exactly as stated, never acted on; an unreal date is not stated | It is safe without changing what the shop agreed | outline, "what the operator states about an offer made safe" (carried from readiness) |
| PDC-27 | Whose date is today | the shop's; the operator's when recording | the local date where the shop is | The offer is honoured at the shop | outline, "whose date counts as today" (carried from readiness) |
| PDC-28 | Operator identity and test records | test identity with a limit; no limit; real identity | the test operator only; test offers removed before real shops, not by the product | It keeps to test data and gives the records an end without adding work | outline, "whose identity is kept, and how long do the test offers stay" (carried from readiness) |
| PDC-29 | No shop stated, or an unknown shop | required and checked; fixed to the test shop | the shop is a required part; an unknown shop is refused | Which shop is part of what was agreed; naming a known but wrong shop is not caught | outline, "without saying which shop, or names a shop the product does not know" (carried from readiness) |
| PDC-30 | A test operator set up in advance (ASM-15) | checked; refuted; decided without a check | decided without a check: one test operator is set up in advance, outside this item | It keeps the scope chosen for operator set-up and says openly that this is a decision, not a fact | outline, "one test operator is already set up" (carried from readiness) |
| PDC-31 | Stock statement in the success check | add it; leave it out | the reader also says which stock promise each offer makes; 10 of 10, the timing, the guardrail and the kill limit do not change | The stock promise decides whether a trip can be wasted, and the reader already reads the same offer | outline, "require the reader to say which stock promise" (carried from readiness) |
| PDC-32 | Which candidate becomes the live PRD | promote it as it stands; send it back to add a rule that a changed part is confirmed again | candidate 1 | It passed every readiness row and the red team recorded no rival. The gap known at promotion, a part changed after the shop's agreement is confirmed, is closed by PDC-33 | promote, "promote candidate 1 to the live PRD" |
| PDC-33 | A part changed after the shop's agreement is confirmed | add the rule; keep the text and accept the gap | the confirmation counts only for the parts as they stand when given; after a change the operator confirms again | The offer is created only with the shop's agreement (OBJ-02), and no requirement stated this | owner, "a part changed after the shop's agreement is confirmed" (decision packet; adopted by general go-ahead, not put separately) |
| PDC-34 | A second guardrail against changed or dropped terms | add it; keep the 40-word guardrail alone | keep the 40-word guardrail and add: 0 of the first 10 test offers state an agreed term changed or left out | A word limit cannot see a dropped condition | owner, "does the guardrail catch the harm this shape can cause" (decision packet; adopted by general go-ahead, not put separately) |

**Challenge**

| Check | Verdict |
|---|---|
| C1 | settled |
| C2 | asked |
| C3 | asked |
| C4 | asked |
| C5 | settled |
| C6 | asked |
| C7 | asked |
| C8 | asked |
| C9 | asked |
| C10 | asked |
| C11 | asked |
| C12 | asked |

## seams

N/A: where the work lands is decided by the impact map, not by this PRD. There is no logical boundary to name (see contracts).

## open-questions

None. The seven found while drafting were settled in readiness (PDC-14 and PDC-22 to PDC-27).

## states

| STA | State | Meaning | Who moves it | Settled by |
|---|---|---|---|---|
| STA-01 | not started | today, the local date where the shop is, is before the start date | the dates only | PDC-10 |
| STA-02 | running | today is from the start date through the end date inclusive; it does not mean the item is in stock, the shop still agrees, or shoppers can see it | the dates only | PDC-10 |
| STA-03 | ended | today is after the end date | the dates only | PDC-10 |

"Today" is the local date where the shop is, and an offer runs until the end of its end date there. A new offer is recorded as STA-01 or STA-02 only; it reaches STA-03 as time passes. No minimum or maximum validity is set. A "while stock lasts" offer can still end in a wasted trip.

**Lifecycle of an offer**

| Stage | Scope |
|---|---|
| create | in |
| change | out: editing is out of scope |
| retire | in, only as ending by the end date; withdrawing is out |
| dependency lost (agreement taken back, item runs out) | out: the record stays unchanged; handled outside the product |

## messages

| MSG | When it shows | What it tells the person | REQ |
|---|---|---|---|
| MSG-01 | The offer is recorded | Says the offer was recorded and that nothing more is needed for it | REQ-01 |
| MSG-02 | A required part is missing, or a date is not a real date | Says the offer was not recorded, names each missing part, including the shop or a date, and says to state it as the shop agreed | REQ-02 |
| MSG-03 | The dates cannot be true | Says the offer was not recorded, says whether the end date is before the start date or already past, and says to give the dates the shop agreed | REQ-03 |
| MSG-04 | Waiting for the outcome | Says the offer is being recorded and to wait | REQ-04 |
| MSG-05 | The attempt could not be completed | Says the offer was not recorded and to try again | REQ-05 |
| MSG-06 | No agreement confirmation | Says the offer was not recorded and to confirm the shop's agreement, once the shop has given it | REQ-07 |
| MSG-07 | Not the local operator | Says this person cannot record an offer and to ask the local operator to record it | REQ-08 |
| MSG-08 | The product does not know the shop | Says the offer was not recorded because the shop is not known, and says to state a shop the product knows | REQ-11 |

## manifest

```json
{
  "id": "INIT-MK47APP-002",
  "candidate": null,
  "supersedes": null,
  "read": [
    "brief",
    "docs/outline/INIT-MK47APP-002.md",
    ".prayog/service-catalog-mk47app.yaml",
    ".claude/skills/write-prd/SKILL.md",
    ".claude/skills/write-prd/references/prd-schema.md",
    "prayog-skills/references/prompt-architecture.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/sources.md",
    "prayog-skills/references/objective.md",
    "prayog-skills/references/assumptions.md",
    "prayog-skills/references/ids.md",
    "prayog-skills/delivery-contract.yaml",
    "docs/prd/INIT-MK47APP-002/1.md",
    "docs/prd/INIT-MK47APP-002/2.md",
    "docs/readiness/INIT-MK47APP-002/questions.md",
    "docs/readiness/INIT-MK47APP-002/report.md",
    "docs/readiness/INIT-MK47APP-002/decisions.md",
    "docs/readiness/INIT-MK47APP-002/evaluation.md",
    "prayog-skills/references/decision-packet.md"
  ],
  "sources": [
    {
      "artifact": "outline",
      "repo": "mk47app/mk47app-meta",
      "path": "docs/outline/INIT-MK47APP-002.md",
      "commit": "46dfa7e4e0f187bbb71801d594c6ec8a3100cafe",
      "status": "unsigned"
    },
    {
      "artifact": "prd-candidate",
      "repo": "mk47app/mk47app-meta",
      "path": "docs/prd/INIT-MK47APP-002/1.md",
      "commit": "bae1c4d0220af45d40c3d9f52cdb6bd13092baf8",
      "status": "unsigned"
    },
    {
      "artifact": "readiness-report",
      "repo": "mk47app/mk47app-meta",
      "path": "docs/readiness/INIT-MK47APP-002/report.md",
      "commit": "a2f52f5c4044a5c6365eac31eba558b7cb261329",
      "status": "unsigned"
    },
    {
      "artifact": "evaluation",
      "repo": "mk47app/mk47app-meta",
      "path": "docs/readiness/INIT-MK47APP-002/evaluation.md",
      "commit": "bae1c4d0220af45d40c3d9f52cdb6bd13092baf8",
      "status": "unsigned"
    },
    {
      "artifact": "decision-packet",
      "repo": "mk47app/mk47app-meta",
      "path": "docs/readiness/INIT-MK47APP-002/decisions.md",
      "commit": "48d8b1a2daf7e34f370564e16c21ae7408041472",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "outline",
      "what": "the outline is on the lane branch, not the integration branch",
      "effect": "the PRD rests on an unsigned outline"
    },
    {
      "source": "outline",
      "what": "every outline question was answered by someone acting for the product manager, not by the owner",
      "effect": "the owner may change any of them"
    },
    {
      "source": "assumption",
      "ref": "ASM-04",
      "what": "accepted without a check",
      "effect": "a shopper may not understand an offer that passed the check",
      "accepted_by": "acting (for the product manager, not the owner)"
    },
    {
      "source": "assumption",
      "ref": "ASM-06",
      "what": "accepted without a check",
      "effect": "real shops' offers may not fit the parts, and the shape would fail",
      "accepted_by": "acting (for the product manager, not the owner)"
    },
    {
      "source": "assumption",
      "ref": "ASM-08",
      "what": "accepted without a check",
      "effect": "a shopper may still ask the shop about conditions",
      "accepted_by": "acting (for the product manager, not the owner)"
    },
    {
      "source": "assumption",
      "ref": "ASM-10",
      "what": "accepted without a check",
      "effect": "a shopper may expect the item to be there and make a wasted trip",
      "accepted_by": "acting (for the product manager, not the owner)"
    },
    {
      "source": "assumption",
      "ref": "ASM-11",
      "what": "accepted without a check",
      "effect": "a shopper may think the offer stops before its end date",
      "accepted_by": "acting (for the product manager, not the owner)"
    },
    {
      "source": "assumption",
      "ref": "ASM-13",
      "what": "accepted without a check",
      "effect": "an offer within the limit may still be too long to finish",
      "accepted_by": "acting (for the product manager, not the owner)"
    },
    {
      "source": "assumption",
      "ref": "ASM-01",
      "what": "decided to go on without asking anyone; the owner must accept or change it before signing",
      "effect": "if false, the item is re-scoped"
    },
    {
      "source": "assumption",
      "ref": "ASM-09",
      "what": "decided to go on without asking anyone; the owner must accept or change it before signing",
      "effect": "if false, one stock promise could be required of every offer"
    },
    {
      "source": "assumption",
      "ref": "ASM-15",
      "what": "decided without a check that a test operator is set up in advance; no one is named to do it",
      "effect": "until the test operator is set up, every attempt to record an offer is refused"
    },
    {
      "source": "outline",
      "what": "every readiness question was answered by someone acting for the product manager, not by the owner",
      "effect": "the owner may change any of them"
    },
    {
      "source": "outline",
      "what": "the outline's own check fails with borrowed-answer: its read list names the outline file it amended",
      "effect": "the outline does not pass its check as it stands"
    },
    {
      "source": "prd-candidate",
      "what": "the promoted candidate is on the lane branch, not the integration branch",
      "effect": "an unsigned draft is promoted; the owner has not approved it"
    },
    {
      "source": "readiness-report",
      "what": "the readiness report is on the lane branch, not the integration branch",
      "effect": "the handover this PRD rests on is unsigned"
    },
    {
      "source": "evaluation",
      "what": "the evaluation is on the lane branch, and its promote question was answered by someone acting for the product manager, not by the owner",
      "effect": "that answer is not the owner's approval; the decision packet (Q50) records a later confirmation, see the decision-packet callout"
    },
    {
      "source": "promote",
      "ref": "Q18 A",
      "what": "the gap known at promotion is closed: REQ-07 requires the shop's agreement to be confirmed again after any part changes (PDC-33)",
      "effect": "a changed offer is not recorded on an earlier confirmation"
    },
    {
      "source": "decision-packet",
      "what": "the packet records its answers, including the promotion, as the owner's on general replies; entries were not put to the owner one at a time, and the promotion reply asks someone else to decide",
      "effect": "the owner may not have seen each entry, including ASM-01 and ASM-09; the signer should check them"
    }
  ],
  "outline_questions": [
    "Q1",
    "Q2",
    "Q3",
    "Q4",
    "Q5",
    "Q6",
    "Q7",
    "Q8",
    "Q9",
    "Q10",
    "Q11",
    "Q12",
    "Q13",
    "Q14",
    "Q15",
    "Q16",
    "Q17",
    "Q18",
    "Q19",
    "Q20",
    "Q21",
    "Q22",
    "Q23",
    "Q24",
    "Q25",
    "Q26",
    "Q27",
    "Q28",
    "Q29"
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
  "ids": {
    "caps": [
      {
        "id": "CAP-01",
        "journeys": [
          "JRN-01",
          "JRN-02",
          "JRN-03"
        ],
        "scope": [
          "SCP-01"
        ]
      },
      {
        "id": "CAP-02",
        "journeys": [
          "JRN-01",
          "JRN-02"
        ],
        "scope": [
          "SCP-02"
        ]
      },
      {
        "id": "CAP-03",
        "journeys": [
          "JRN-01",
          "JRN-04"
        ],
        "scope": [
          "SCP-03"
        ]
      }
    ],
    "reqs": [
      {
        "id": "REQ-01",
        "cap": "CAP-01",
        "evidence": "a test",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-02",
        "cap": "CAP-01",
        "evidence": "a test",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-11",
        "cap": "CAP-01",
        "evidence": "a test",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-03",
        "cap": "CAP-01",
        "evidence": "a test",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-04",
        "cap": "CAP-01",
        "evidence": "a test",
        "journeys": [
          "JRN-01",
          "JRN-03"
        ]
      },
      {
        "id": "REQ-05",
        "cap": "CAP-01",
        "evidence": "a test",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-06",
        "cap": "CAP-01",
        "evidence": "a test",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-07",
        "cap": "CAP-02",
        "evidence": "a test",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-08",
        "cap": "CAP-03",
        "evidence": "a test",
        "journeys": [
          "JRN-04"
        ]
      },
      {
        "id": "REQ-09",
        "cap": "CAP-03",
        "evidence": "a test",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-10",
        "cap": "CAP-03",
        "evidence": "an inspection",
        "journeys": [
          "JRN-01"
        ]
      }
    ],
    "journeys": [
      "JRN-01",
      "JRN-02",
      "JRN-03",
      "JRN-04"
    ],
    "contracts": [],
    "open_questions": [],
    "states": [
      {
        "id": "STA-01",
        "name": "not started",
        "meaning": "today, the local date where the shop is, is before the start date",
        "mover": "the dates only",
        "decision": "PDC-10"
      },
      {
        "id": "STA-02",
        "name": "running",
        "meaning": "today is from the start date through the end date inclusive",
        "mover": "the dates only",
        "decision": "PDC-10"
      },
      {
        "id": "STA-03",
        "name": "ended",
        "meaning": "today is after the end date",
        "mover": "the dates only",
        "decision": "PDC-10"
      }
    ],
    "messages": [
      {
        "id": "MSG-01",
        "req": "REQ-01",
        "text": "Says the offer was recorded and that nothing more is needed for it"
      },
      {
        "id": "MSG-02",
        "req": "REQ-02",
        "text": "Says the offer was not recorded, names each missing part, including the shop or a date, and says to state it as the shop agreed"
      },
      {
        "id": "MSG-03",
        "req": "REQ-03",
        "text": "Says the offer was not recorded, says whether the end date is before the start date or already past, and says to give the dates the shop agreed"
      },
      {
        "id": "MSG-04",
        "req": "REQ-04",
        "text": "Says the offer is being recorded and to wait"
      },
      {
        "id": "MSG-05",
        "req": "REQ-05",
        "text": "Says the offer was not recorded and to try again"
      },
      {
        "id": "MSG-06",
        "req": "REQ-07",
        "text": "Says the offer was not recorded and to confirm the shop's agreement, once the shop has given it"
      },
      {
        "id": "MSG-07",
        "req": "REQ-08",
        "text": "Says this person cannot record an offer and to ask the local operator to record it"
      },
      {
        "id": "MSG-08",
        "req": "REQ-11",
        "text": "Says the offer was not recorded because the shop is not known, and says to state a shop the product knows"
      }
    ]
  },
  "problem": {
    "frequency": "not known",
    "cost": "disputes at the counter, or a wasted trip",
    "source": "the intake; no one has been interviewed",
    "evidence": "assumed",
    "workaround": "not known"
  },
  "budget": {
    "weeks": 2,
    "decision": "PDC-04"
  },
  "scope": {
    "phase": 1,
    "in": [
      {
        "id": "SCP-01",
        "what": "The operator records an offer for one shop, part by part, in short plain words"
      },
      {
        "id": "SCP-02",
        "what": "An offer is recorded only with the shop's agreement, confirmed by the operator"
      },
      {
        "id": "SCP-03",
        "what": "The access and traceability policy: staff see only what their role needs, and their actions are traceable"
      }
    ],
    "wont": [
      {
        "what": "shop sign-up",
        "why": "one test shop is preloaded"
      },
      {
        "what": "shop self-service",
        "why": "shops do not publish offers themselves at launch"
      },
      {
        "what": "video",
        "why": "an offer's required parts do not need it"
      },
      {
        "what": "editing or withdrawing an offer",
        "why": "offers are not yet shown to shoppers"
      },
      {
        "what": "deployment",
        "why": "test data only; the item is not released"
      },
      {
        "what": "reading a recorded offer back",
        "why": "the scope is what the intake asks; the success check uses a copy kept outside the product",
        "decision": "PDC-05"
      }
    ],
    "later": [
      {
        "what": "showing offers to shoppers",
        "why": "the intake says it comes next"
      },
      {
        "what": "coupon claiming",
        "why": "the intake says it comes next"
      },
      {
        "what": "redemption",
        "why": "the intake says it follows claiming"
      },
      {
        "what": "setting up who is a local operator (adding or removing operators)",
        "why": "the job works in this item with one test operator set up in advance; no date is set",
        "decision": "PDC-14"
      }
    ],
    "discovered": [
      {
        "what": "setting up who is a local operator",
        "choice": "later",
        "decision": "PDC-14"
      }
    ]
  },
  "lifecycle": {
    "entity": "offer",
    "stages": {
      "create": {
        "scope": "in",
        "decision": "PDC-11"
      },
      "change": {
        "scope": "out",
        "why": "editing is out of scope",
        "decision": "PDC-11"
      },
      "retire": {
        "scope": "in",
        "decision": "PDC-11"
      },
      "dependency-lost": {
        "scope": "out",
        "why": "the record stays unchanged; handled outside the product",
        "decision": "PDC-11"
      }
    }
  },
  "negative_paths": {
    "CAP-01": {
      "error": "REQ-03",
      "empty": "REQ-02",
      "unavailable": "REQ-05",
      "waiting": {
        "req": "REQ-04",
        "bound": "10 s"
      },
      "repeat": "REQ-06",
      "unauthorized": "REQ-08",
      "partial": "REQ-05"
    },
    "CAP-02": {
      "error": "REQ-07",
      "empty": "REQ-07",
      "unavailable": "n/a: the shop agrees outside the product; nothing is reached for it",
      "waiting": "n/a: the confirmation is stated by the operator; nothing is waited for",
      "repeat": "n/a: the confirmation is part of one recording, whose repeat is CAP-01's",
      "unauthorized": "REQ-08",
      "partial": "n/a: the confirmation is given or it is not"
    },
    "CAP-03": {
      "error": "REQ-05",
      "empty": "n/a: the operator states nothing for this capability",
      "unavailable": "REQ-08",
      "waiting": "n/a: it adds no wait of its own",
      "repeat": "n/a: a refused try records nothing however often it is made",
      "unauthorized": "REQ-08",
      "partial": "REQ-05"
    }
  },
  "success": {
    "counted_by": "actor",
    "counted": "test offers whose shop, items, price or discount, conditions, start and end dates, and whether the offer lasts while stock lasts or the shop holds the item in stock until the end date, a person who did not write them states correctly without asking anyone",
    "threshold": "10 of 10",
    "window": "the first 10 test offers, checked before the offer-showing item starts",
    "lands_in": "pm-notes",
    "guardrail": {
      "counted": "words across all parts of each offer",
      "threshold": "no offer longer than 40 words",
      "window": "the first 10 test offers"
    },
    "second_guardrail": {
      "counted": "test offers that state an agreed term changed or left out, comparing the copy kept outside the product with the agreed terms written down before stating",
      "threshold": "0 of 10",
      "window": "the first 10 test offers"
    }
  },
  "data_flows": [
    {
      "data": "each offer, the operator's confirmation that the shop agreed, and who recorded it and when",
      "from": "the local operator",
      "to": "the product's records",
      "who_can_see": "nobody through the product in this item",
      "retention": "until real shops are to be used; removed before then, not by the product in this item",
      "basis": "not-personal",
      "decision": "PDC-28"
    },
    {
      "data": "a copy of each of the first 10 test offers' wording, its agreed terms written down before it is stated, and what the reader said about it (test data only; the reader is not named or described)",
      "from": "the local operator and the test reader",
      "to": "this item's records, outside the product",
      "who_can_see": "the reader and those with access to the records",
      "retention": "no period set",
      "basis": "not-personal",
      "decision": "PDC-13"
    }
  ],
  "untrusted_input": [
    {
      "input": "the offer's parts as the operator states them",
      "used_where": "stored in the product's records",
      "handling": "kept as plain text exactly as stated, never acted on as an instruction; a date that is not a real date counts as not stated",
      "decision": "PDC-26"
    }
  ],
  "nfr": {
    "areas": {
      "security": "specified",
      "reliability": "specified",
      "performance": "specified",
      "observability": "specified",
      "privacy": "specified",
      "migration": "n/a",
      "rollback": "n/a",
      "operations": "n/a"
    }
  },
  "adjacent": [],
  "exposures": [],
  "assumptions": [
    {
      "id": "ASM-01",
      "from_outline": [
        "unclear offers do cause disputes or wasted trips",
        "unclear offers lead to disputes or wasted trips"
      ],
      "evidence": "assumed",
      "kills_shape": false,
      "kind": "fact",
      "confirm_by": {
        "who": "PM",
        "stage": "readiness"
      },
      "status": "overridden",
      "status_note": "Decided to go on without asking anyone; no evidence either way (PDC-20). The owner accepts or changes this before signing"
    },
    {
      "id": "ASM-02",
      "from_outline": "the later steps cannot start without a recorded offer",
      "evidence": "assumed",
      "kills_shape": false,
      "kind": "fact",
      "confirm_by": {
        "who": "PM",
        "stage": "readiness"
      },
      "status": "overridden",
      "status_note": "Decided without a check that this item goes first, in the intake's order (PDC-18)"
    },
    {
      "id": "ASM-03",
      "from_outline": "the low harm rating if nothing ships is a provisional judgement, not a measured fact",
      "evidence": "observed",
      "kills_shape": false,
      "kind": "fact",
      "confirm_by": {
        "who": "PM",
        "stage": "readiness"
      },
      "status": "confirmed",
      "status_note": "Confirms only that the rating is unmeasured, not that the harm is low. Checked by the decider bot (an agent acting for the product manager) reading the papers, no person; source: the outline's answer on the reason to do this now, with product-foundation/personas.md line 4 as the decider bot cites it (PDC-18)"
    },
    {
      "id": "ASM-04",
      "from_outline": "a reader who did not write the offer is a fair stand-in for a shopper",
      "evidence": "assumed",
      "kills_shape": false,
      "kind": "bet",
      "confirm_by": {
        "who": "PM",
        "stage": "release"
      },
      "status": "accepted-risk",
      "shown_false_by": "a shopper cannot state an offer that passed the check",
      "status_note": "Unproven; the test reader's result does not close it (PDC-19)"
    },
    {
      "id": "ASM-05",
      "from_outline": "the success numbers (10 of 10) and timing (before the offer-showing item starts) are bot-proposed",
      "evidence": "observed",
      "kills_shape": false,
      "kind": "fact",
      "confirm_by": {
        "who": "PM",
        "stage": "readiness"
      },
      "status": "confirmed",
      "status_note": "Checked by the decider bot (an agent acting for the product manager), 2026-12-27; source: the outline's answers marked acting on the success measure, the offer states and the failure limit, compared with the intake. Not a human and not independent: the decider bot authored those answers. Confirms only where the limits came from (PDC-17)"
    },
    {
      "id": "ASM-06",
      "from_outline": "the offers shops make can be stated in these separate parts",
      "evidence": "assumed",
      "kills_shape": true,
      "kind": "bet",
      "confirm_by": {
        "who": "PM",
        "stage": "release"
      },
      "status": "accepted-risk",
      "shown_false_by": "2 or more of the first 10 test offers, or of the first 10 offers from real shops once used, cannot be stated in the parts without changing or leaving out what was agreed",
      "status_note": "Not confirmed. Shown false if 2 or more of the first 10 test offers do not fit, and judged again on the first 10 real shops' offers in a later item with the same limit (PDC-15)"
    },
    {
      "id": "ASM-07",
      "from_outline": "the operator's confirmation is enough to show that the shop agreed",
      "evidence": "assumed",
      "kills_shape": false,
      "kind": "fact",
      "confirm_by": {
        "who": "PM",
        "stage": "readiness"
      },
      "status": "overridden",
      "status_note": "Decided for this item's test data only; no shop owner has been asked; a dispute is not decided (PDC-16)"
    },
    {
      "id": "ASM-08",
      "from_outline": "a shopper reads an explicit \"no other conditions\" as there being none",
      "evidence": "assumed",
      "kills_shape": false,
      "kind": "bet",
      "confirm_by": {
        "who": "PM",
        "stage": "release"
      },
      "status": "accepted-risk",
      "shown_false_by": "a shopper asks the shop whether there are other conditions",
      "status_note": "Unproven; the test reader's result does not close it (PDC-19)"
    },
    {
      "id": "ASM-09",
      "from_outline": "some shops cannot promise stock until the end date while others can",
      "evidence": "assumed",
      "kills_shape": false,
      "kind": "fact",
      "confirm_by": {
        "who": "PM",
        "stage": "readiness"
      },
      "status": "overridden",
      "status_note": "Decided to go on without asking anyone; no evidence either way (PDC-21). The owner accepts or changes this before signing"
    },
    {
      "id": "ASM-10",
      "from_outline": "a shopper understands what \"while stock lasts\" means for the trip",
      "evidence": "assumed",
      "kills_shape": false,
      "kind": "bet",
      "confirm_by": {
        "who": "PM",
        "stage": "release"
      },
      "status": "accepted-risk",
      "shown_false_by": "a shopper takes it to promise that the item will be there",
      "status_note": "Unproven; the test reader's result does not close it (PDC-19)"
    },
    {
      "id": "ASM-11",
      "from_outline": "a shopper reads the end date as including that day",
      "evidence": "assumed",
      "kills_shape": false,
      "kind": "bet",
      "confirm_by": {
        "who": "PM",
        "stage": "release"
      },
      "status": "accepted-risk",
      "shown_false_by": "a shopper takes the offer to stop before the end date",
      "status_note": "Unproven; the test reader's result does not close it (PDC-19)"
    },
    {
      "id": "ASM-12",
      "from_outline": "the two date refusals are a provisional product decision",
      "evidence": "observed",
      "kills_shape": false,
      "kind": "fact",
      "confirm_by": {
        "who": "PM",
        "stage": "readiness"
      },
      "status": "confirmed",
      "status_note": "Checked by the decider bot (an agent acting for the product manager), 2026-12-27; source: the outline's answers marked acting on the success measure, the offer states and the failure limit, compared with the intake. Not a human and not independent: the decider bot authored those answers. Confirms only where the limits came from (PDC-17)"
    },
    {
      "id": "ASM-13",
      "from_outline": [
        "40 words is short enough for such a shopper",
        "40 words is short enough for a shopper"
      ],
      "evidence": "assumed",
      "kills_shape": false,
      "kind": "bet",
      "confirm_by": {
        "who": "PM",
        "stage": "release"
      },
      "status": "accepted-risk",
      "shown_false_by": "a shopper does not finish reading an offer of 40 words or fewer",
      "status_note": "Unproven; the test reader's result does not close it (PDC-19)"
    },
    {
      "id": "ASM-14",
      "from_outline": "the kill number (2 of 10) and the guardrail number (40 words) are bot-proposed",
      "evidence": "observed",
      "kills_shape": false,
      "kind": "fact",
      "confirm_by": {
        "who": "PM",
        "stage": "readiness"
      },
      "status": "confirmed",
      "status_note": "Checked by the decider bot (an agent acting for the product manager), 2026-12-27; source: the outline's answers marked acting on the success measure, the offer states and the failure limit, compared with the intake. Not a human and not independent: the decider bot authored those answers. Confirms only where the limits came from (PDC-17)"
    },
    {
      "id": "ASM-15",
      "from_outline": "one test operator is set up in advance, outside this item; no one is named to do it",
      "evidence": "none",
      "kills_shape": false,
      "kind": "fact",
      "confirm_by": {
        "who": "PM",
        "stage": "readiness"
      },
      "status": "overridden",
      "raised_by": "readiness Q1",
      "status_note": "One test operator is set up in advance, outside this item, by analogy with the preloaded test shop. This is a decision, not a checked fact: the intake says only that one test shop is preloaded and says nothing about an operator. Until the test operator is set up, every attempt to record an offer is refused with MSG-07. No one is named to do it yet. (PDC-30)"
    }
  ],
  "decisions": [
    {
      "id": "PDC-01",
      "kind": "problem-evidence",
      "source_stage": "outline",
      "q": "Q1"
    },
    {
      "id": "PDC-02",
      "kind": "problem-evidence",
      "source_stage": "outline",
      "q": "Q2"
    },
    {
      "id": "PDC-03",
      "kind": "success",
      "source_stage": "outline",
      "q": "Q3"
    },
    {
      "id": "PDC-04",
      "kind": "budget",
      "source_stage": "outline",
      "q": "Q4"
    },
    {
      "id": "PDC-05",
      "kind": "scope-change",
      "source_stage": "outline",
      "q": "Q5"
    },
    {
      "id": "PDC-06",
      "kind": "shape",
      "source_stage": "outline",
      "q": "Q6"
    },
    {
      "id": "PDC-07",
      "kind": "data-flow",
      "source_stage": "outline",
      "q": "Q7"
    },
    {
      "id": "PDC-08",
      "kind": "user-visible",
      "source_stage": "outline",
      "q": "Q8"
    },
    {
      "id": "PDC-09",
      "kind": "user-visible",
      "source_stage": "outline",
      "q": "Q9"
    },
    {
      "id": "PDC-10",
      "kind": "domain-state",
      "source_stage": "outline",
      "q": "Q10"
    },
    {
      "id": "PDC-11",
      "kind": "scope",
      "source_stage": "outline",
      "q": "Q10"
    },
    {
      "id": "PDC-12",
      "kind": "success",
      "source_stage": "outline",
      "q": "Q11"
    },
    {
      "id": "PDC-13",
      "kind": "data-flow",
      "source_stage": "outline",
      "q": "Q12"
    },
    {
      "id": "PDC-14",
      "kind": "scope-change",
      "source_stage": "outline",
      "q": "Q13",
      "carried_from": "readiness Q1",
      "knock_on": [
        "REQ-08",
        "ASM-15"
      ]
    },
    {
      "id": "PDC-15",
      "kind": "assumption",
      "source_stage": "outline",
      "q": "Q14",
      "carried_from": "readiness Q2",
      "knock_on": [
        "ASM-06"
      ]
    },
    {
      "id": "PDC-16",
      "kind": "assumption",
      "source_stage": "outline",
      "q": "Q15",
      "carried_from": "readiness Q3",
      "knock_on": [
        "ASM-07"
      ]
    },
    {
      "id": "PDC-17",
      "kind": "assumption",
      "source_stage": "outline",
      "q": "Q16",
      "carried_from": "readiness Q4",
      "knock_on": [
        "ASM-05",
        "ASM-12",
        "ASM-14"
      ]
    },
    {
      "id": "PDC-18",
      "kind": "assumption",
      "source_stage": "outline",
      "q": "Q17",
      "carried_from": "readiness Q5",
      "knock_on": [
        "ASM-02",
        "ASM-03"
      ]
    },
    {
      "id": "PDC-19",
      "kind": "assumption",
      "source_stage": "outline",
      "q": "Q18",
      "carried_from": "readiness Q6",
      "knock_on": [
        "ASM-04",
        "ASM-08",
        "ASM-10",
        "ASM-11",
        "ASM-13"
      ]
    },
    {
      "id": "PDC-20",
      "kind": "assumption",
      "source_stage": "outline",
      "q": "Q19",
      "carried_from": "readiness Q7",
      "knock_on": [
        "ASM-01"
      ]
    },
    {
      "id": "PDC-21",
      "kind": "assumption",
      "source_stage": "outline",
      "q": "Q19",
      "carried_from": "readiness Q7",
      "knock_on": [
        "ASM-09"
      ]
    },
    {
      "id": "PDC-22",
      "kind": "user-visible",
      "source_stage": "outline",
      "q": "Q20",
      "carried_from": "readiness Q8",
      "knock_on": [
        "REQ-01"
      ]
    },
    {
      "id": "PDC-23",
      "kind": "user-visible",
      "source_stage": "outline",
      "q": "Q21",
      "carried_from": "readiness Q9",
      "knock_on": [
        "REQ-01",
        "REQ-06",
        "JRN-01"
      ]
    },
    {
      "id": "PDC-24",
      "kind": "user-visible",
      "source_stage": "outline",
      "q": "Q22",
      "carried_from": "readiness Q10",
      "knock_on": [
        "REQ-04",
        "REQ-05",
        "JRN-03"
      ]
    },
    {
      "id": "PDC-25",
      "kind": "data-flow",
      "source_stage": "outline",
      "q": "Q23",
      "carried_from": "readiness Q11",
      "refines": "PDC-07",
      "knock_on": [
        "REQ-09"
      ]
    },
    {
      "id": "PDC-26",
      "kind": "data-flow",
      "source_stage": "outline",
      "q": "Q24",
      "carried_from": "readiness Q12",
      "knock_on": [
        "REQ-02",
        "MSG-02"
      ]
    },
    {
      "id": "PDC-27",
      "kind": "domain-state",
      "source_stage": "outline",
      "q": "Q25",
      "carried_from": "readiness Q13",
      "refines": "PDC-10",
      "knock_on": [
        "STA-01",
        "STA-02",
        "STA-03",
        "REQ-03"
      ]
    },
    {
      "id": "PDC-28",
      "kind": "data-flow",
      "source_stage": "outline",
      "q": "Q26",
      "carried_from": "readiness Q14",
      "refines": "PDC-07",
      "knock_on": [
        "REQ-09"
      ]
    },
    {
      "id": "PDC-29",
      "kind": "user-visible",
      "source_stage": "outline",
      "q": "Q27",
      "carried_from": "readiness Q15",
      "knock_on": [
        "REQ-01",
        "REQ-02",
        "REQ-11",
        "MSG-02",
        "MSG-08",
        "JRN-02"
      ]
    },
    {
      "id": "PDC-30",
      "kind": "assumption",
      "source_stage": "outline",
      "q": "Q28",
      "carried_from": "readiness Q16",
      "knock_on": [
        "ASM-15"
      ]
    },
    {
      "id": "PDC-31",
      "kind": "success",
      "source_stage": "outline",
      "q": "Q29",
      "carried_from": "readiness Q17",
      "refines": "PDC-03"
    },
    {
      "id": "PDC-32",
      "kind": "promote",
      "source_stage": "promote",
      "q": "Q18"
    },
    {
      "id": "PDC-33",
      "kind": "user-visible",
      "source_stage": "owner",
      "q": "Q48",
      "knock_on": [
        "REQ-07",
        "JRN-02"
      ]
    },
    {
      "id": "PDC-34",
      "kind": "success",
      "source_stage": "owner",
      "q": "Q49",
      "refines": "PDC-12"
    }
  ],
  "challenge": {
    "C1": "settled",
    "C2": "asked",
    "C3": "asked",
    "C4": "asked",
    "C5": "settled",
    "C6": "asked",
    "C7": "asked",
    "C8": "asked",
    "C9": "asked",
    "C10": "asked",
    "C11": "asked",
    "C12": "asked"
  },
  "promote": {
    "q": "Q18",
    "chosen_n": 1,
    "why": "A. Candidate 1 is promoted to the live PRD. It is the only candidate: the red team recorded no rival, and readiness round 4 found no failing row. This keeps the part-by-part shape (PDC-06). ASM-06 stays an accepted, unchecked risk with its limit of 2 in 10; promotion does not confirm it. Known gap, to keep visible for the owner: the PRD does not say in so many words that changing a part after the shop's agreement is confirmed means confirming again. The acting reading is that it does, because REQ-07 refuses an offer when the operator has not confirmed that the shop agreed 'to it', and a changed offer is not the one that was confirmed. The owner should confirm this reading, or have the rule added, before the PRD is signed. Promotion is not the owner's approval, and it settles none of the points left to the owner."
  },
  "review": {
    "cycle": 2,
    "status": "resolved",
    "entries": [
      {
        "q": "Q48",
        "from": "review unowned-con Q18-A",
        "answer": "A. Add the rule: a confirmation counts only for the parts as they stand when it is given; if a part changes, the operator confirms again before the offer is recorded (Owner's replies: \"go ahead\", then \"i am approving sign off\", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)"
      },
      {
        "q": "Q49",
        "from": "review guardrail-fit success",
        "answer": "A. Keep the 40-word guardrail and add one: no test offer states an agreed term changed or left out, 0 of the first 10, comparing the copy kept outside the product with terms written down before stating (Owner's replies: \"go ahead\", then \"i am approving sign off\", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)"
      }
    ],
    "comments": [
      "The owner adopted all recommendations in decision-table.md by replying 'go ahead' and then 'i am approving sign off'. The 49 entries were not put to the owner one at a time, which the skill asks for."
    ]
  },
  "handoff": {
    "stage": "write-prd",
    "outcome": "folded",
    "forge": {
      "title": "prd: INIT-MK47APP-002",
      "body-from": "docs/prd/INIT-MK47APP-002.md",
      "includable": [
        "docs/prd/INIT-MK47APP-002.md",
        "docs/readiness/INIT-MK47APP-002/report.md",
        "docs/readiness/INIT-MK47APP-002/questions.md"
      ]
    }
  }
}
```
