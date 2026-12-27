---
contract-version: "3"
skill: run-readiness
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: mk47app/mk47app-meta
role: product-manager
lane: pm
act: judge
actor: claude-code
actor-type: agent
model: claude-opus-5-6
on-behalf-of: kmanoj845
---

# Questions — INIT-MK47APP-002

## Q1 — Setting up who is a local operator · round 1, 1 of 14

- question: Should this item include a way to set up who is recognised as the local operator, or is that left out or moved to a later phase?
- scenario: The local operator, Deepak, asks to record an offer for the test shop. REQ-08 (requirement: anyone not recognised as the local operator is refused) needs the product to know who the operator is, but neither the intake nor the outline's scope says how a person becomes one. This surface was found while drafting, so the candidate cannot decide it alone; it is recorded as OPQ-01 (open question: how a person comes to be recognised as the local operator).
- example: Setting up who is a local operator is left to a later phase. In this item one test operator is set up in advance, as the test shop is. Anyone else who tries to record an offer is refused with MSG-07 (message: this person cannot record an offer, and to ask the local operator to record it).
- recommendation: B — The job works in this item with one test operator, so C adds scope it does not need. B costs the same as A now but does not lose a need that comes back before real operators use the product.
- rests-on: the outline's scope is SCP-01 to SCP-03 and names no operator set-up [observed: docs/outline/INIT-MK47APP-002.md, Q5]; staff see only what their role needs and their actions are traceable [observed: intake § Context, Policies]; one test shop is preloaded [observed: intake § Context, Facts]; only test data is used [observed: intake § Context, Policies]; the item is not released [observed: docs/outline/INIT-MK47APP-002.md, Q5]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Cut: not this item, and not planned. One test operator is set up in advance, as the test shop is | Stays within the outline's scope and its 2 weeks | Nothing on record says real operators will need a way to be set up |
| **B** | Later: a later phase, named in the PRD's Later list. In this item one test operator is set up in advance, as the test shop is | Same work now as A, and the need stays on record before real operators use the product | Until that phase, no operator can be added or removed through the product |
| **C** | Bring in: this item also lets someone set up and remove local operators | The access rule covers how an operator is added, not only who is refused | Adds a role, a flow and its refusals to a 2-week item whose outline does not include them |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: B — Later. Setting up who is a local operator is left to a later phase. In this item one test operator is set up in advance, as the test shop is. Anyone else who tries to record an offer is refused with MSG-07. Adding or removing operators is not part of this item, and no date is set for it. Assumption: that a test operator is set up in advance is inferred by analogy with the test shop, not stated in the intake.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: OPQ-01, R5, R18

## Q2 — Do shops' offers fit the separate parts? · round 1, 2 of 14

- question: How should the PRD close the assumption its shape depends on: that the offers shops make can be stated in these separate parts?
- scenario: Deepak, the local operator, agrees an offer with a shop and has to state it as items, price or discount, conditions, dates and a stock statement. This is ASM-06 (kill assumption: the offers shops make can be stated in these separate parts). It is assumed, not checked: no shop has been interviewed. If it is false, the product records something other than what the shop agreed. The PRD would show it false only from test offers, and the outline says test data cannot prove it for real shops.
- example: ASM-06 is accepted as a risk. It is shown false if 2 or more of the first 10 test offers cannot be stated in the parts without changing or leaving out what was agreed, or if the same happens with 2 or more of the first 10 offers from real shops once real shops are used. An offer that does not fit is never recorded in a changed form.
- recommendation: B — Only real offers can settle this, and B is the option that says when they will. The worst case in this item is small because no shopper sees an offer, so waiting for real offers costs less than stopping now.
- rests-on: test data cannot prove that real shops' offers fit [observed: docs/outline/INIT-MK47APP-002.md, kill-assumption]; no one has been interviewed [observed: intake § Context, Facts]; only test data is used in this item [observed: intake § Context, Policies]; shoppers are not shown offers in this item [observed: intake, Out of scope]; the offers shops make can be stated in these separate parts [assumed: ASM-06]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk, judged on test offers only, as the PRD has it: false if 2 or more of the first 10 test offers do not fit without changing or leaving out what was agreed | Nothing changes in the PRD; the result is known within this item | Test offers can be written to fit, so real shops' offers could still fail unnoticed | accepted-risk |
| **B** | Accepted risk, judged on test offers as in A, and again on the first 10 offers from real shops once real shops are used, with the same limit of 2 | Tests what is actually assumed, and keeps the outline's kill threshold as it is | The real answer comes only after this item; the second count is a proposed number, and a later item has to make it | accepted-risk |
| **C** | Refuted: shops' offers do not fit these parts | Stops before 2 weeks are spent on the wrong shape | The item goes back to the outline for another shape, and nothing seen so far shows the assumption is false | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: B. ASM-06 is accepted as a risk; it is not confirmed. It is shown false if 2 or more of the first 10 test offers cannot be stated in the parts without changing or leaving out what was agreed. Passing on test offers does not show that real shops' offers fit. Once real shops are used, in a later item, it is judged again on the first 10 offers from real shops, with the same limit of 2. That second count is a proposed number for the later item to confirm; it adds no work and no real shop data to this item. An offer that does not fit is never recorded in a changed form.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: ASM-06
- evidence: assumed

## Q3 — Is the operator's word enough for the shop's agreement? · round 1, 3 of 14

- question: How should the PRD close the assumption that the operator's confirmation is enough to show that the shop agreed?
- scenario: Rajesh, the shop owner, agrees to an offer outside the product, and Deepak, the local operator, confirms it when recording. Under REQ-07 (requirement: no confirmation, no recording) that confirmation is the only sign of the shop's agreement. ASM-07 (assumption: the operator's confirmation is enough to show that the shop agreed) is assumed, not checked: no shop owner has been asked. The PRD already lists, for before real shops are used, whether the confirmation suffices in a dispute.
- example: For this item, which holds test data only, the operator's confirmation is taken as showing that the shop agreed. This is a decision, not a checked fact. Whether it is enough in a dispute is settled before real shops are used.
- recommendation: A — No real shop is bound by these records, so the operator's word is enough for now, and nobody has asked a shop owner, so C cannot be claimed. B adds a part for the shop that the outline left outside the product.
- rests-on: only test data is used [observed: intake § Context, Policies]; the operator creates an offer only with the shop's agreement [observed: intake, Rules]; the shop agrees outside the product and receives nothing from it [observed: docs/outline/INIT-MK47APP-002.md, Q7]; no one has been interviewed [observed: intake § Context, Facts]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Overridden: decided, without a check, that the confirmation is enough for this item's test data only. Whether it is enough in a dispute stays to be settled before real shops are used | Nothing changes in the requirements; the decision claims no more than this item needs | The record shows only the operator's word, and a later item may need another form of agreement | overridden |
| **B** | Refuted: the confirmation is not enough, and the shop's own agreement has to be shown | A shop could not later say it never agreed | Changes what the outline decided is kept and gives the shop a part in the product, so the item goes back to the outline | refuted |
| **C** | Confirmed: a shop owner has been asked and accepts the operator's word as showing agreement | Closes the question for real shops too | True only if someone has asked, and the answer has to name who asked and the source | confirmed |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A. For this item, which holds test data only, the operator's confirmation is taken as showing that the shop agreed. This is a decision, not a checked fact: no shop owner has been asked. Whether it is enough in a dispute is not decided here, and is settled before real shops are used.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: ASM-07
- evidence: assumed

## Q4 — Numbers and date refusals a bot proposed · round 1, 4 of 14

- question: How should the PRD close three assumptions which say that some of its limits are provisional and were not set by the owner?
- scenario: The PRD judges success, failure and offer length by numbers, and refuses some dates. Three entries mark these as provisional: ASM-05 (assumption: the success numbers, 10 of 10, and their timing are bot-proposed), ASM-12 (assumption: the two date refusals are a provisional product decision) and ASM-14 (assumption: the kill number, 2 of 10, and the 40-word guardrail are bot-proposed). The outline already shows this is so: those answers came from the decider bot. What stays open is whether the owner wants the same limits, which only the owner can say.
- example: The success number (10 of 10) and its timing, the kill number (2 of 10), the 40-word guardrail and the two date refusals were proposed by a bot. They stand as written until the owner keeps or changes each one.
- recommendation: A — The outline records who gave these answers, so A only states what is already shown. It does not claim that the owner agrees, and no reason has appeared to change a limit now.
- rests-on: the success numbers and their timing were proposed and answered by the decider bot [observed: docs/outline/INIT-MK47APP-002.md, Q3 and the note after Q12]; the date refusals were answered by the decider bot and are not in the intake [observed: docs/outline/INIT-MK47APP-002.md, Q10 and the note after Q12]; the kill and word numbers were proposed and answered by the decider bot [observed: docs/outline/INIT-MK47APP-002.md, Q11 and the note after Q12]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed, all three: the limits were proposed by a bot. They stand as written until the owner keeps or changes each one in the decision packet | Matches what the papers show; the work goes on | The PRD is built on limits the owner may still change, and changing one later means rework | confirmed |
| **B** | Refuted: the owner set these limits | The limits would no longer be provisional | Nothing in the papers shows it; the outline says a bot answered | refuted |
| **C** | Confirmed as in A, but one or more of the limits is changed now: the success number, the date refusals, the kill number or the word limit, each on its own | Corrects a limit before more work rests on it | Changes what the outline decided, so the item goes back to the outline | confirmed |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A. The success number (10 of 10) and its timing (before the offer-showing item starts), the kill number (2 of 10), the 40-word guardrail and the two date refusals were proposed by a bot. The two date refusals are: end date before start date, and end date already past when recording. They stand as written until the owner keeps or changes each one in the decision packet.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: ASM-05, ASM-12, ASM-14
- item-closes: ASM-05=confirmed, ASM-12=confirmed, ASM-14=confirmed
- evidence: ASM-05=observed, ASM-12=observed, ASM-14=observed
- checked-by: the decider bot (an agent acting for the product manager), 2026-12-27; source: docs/outline/INIT-MK47APP-002.md (outline Q3, Q10, Q11 marked acting), compared with docs/intake/INIT-MK47APP-002.md. Not a human and not independent: the decider bot authored those answers. This confirms only where the limits came from

## Q5 — The reason to do this now · round 1, 5 of 14

- question: How should the PRD close the two assumptions behind its reason to do this now: that later steps need a recorded offer, and that little harm follows if nothing ships?
- scenario: The PRD says this item comes first because showing the offer, claiming a coupon and redemption follow it. ASM-02 (assumption: the later steps cannot start without a recorded offer) is not checked: the intake gives the order, not that nothing else could start. ASM-03 (assumption: the low harm rating if nothing ships is a provisional judgement, not a measured fact) only says how sure the rating is, and the outline says the same.
- example: This item goes first because the intake puts showing the offer, claiming a coupon and redemption after it. That those steps cannot start without a recorded offer is a decision, not a checked fact. The low harm rating is a judgement; nobody has measured it.
- recommendation: A — The intake's order is reason enough to go first, and no one has looked at whether a later step could start alone. B and C each need a finding that no paper shows.
- rests-on: showing the offer and claiming a coupon come next, then redemption [observed: intake, Comes next]; the low rating is recorded as a provisional judgement, not a measured fact [observed: docs/outline/INIT-MK47APP-002.md, Q2]; no date or event is given for this item [observed: docs/outline/INIT-MK47APP-002.md, Q2]; the later steps cannot start without a recorded offer [assumed: ASM-02]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | ASM-02 overridden: decided without a check that this item goes first, in the intake's order. ASM-03 confirmed: the rating is a judgement that nobody has measured | Keeps the reason as written and claims no more than is known | If a later step could start without this one, the order was a choice, not a need | overridden |
| **B** | ASM-02 refuted: a later step can start without a recorded offer, for example with made-up offers. ASM-03 confirmed as in A | Would let the later steps start sooner | Weakens the reason to do this item now, so the item goes back to the outline | refuted |
| **C** | ASM-02 overridden as in A. ASM-03 refuted: the harm if nothing ships has been measured | The priority would rest on a measured fact | Nothing in the papers shows a measurement, and the answer has to name who measured it and the source | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A. This item goes first because the intake puts showing the offer, claiming a coupon and redemption after it. That those steps cannot start without a recorded offer is a decision, not a checked fact. The low harm rating is a provisional judgement; nobody has measured it. This confirms only that the rating is unmeasured, not that the harm is low.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: ASM-02, ASM-03
- item-closes: ASM-02=overridden, ASM-03=confirmed
- evidence: ASM-02=assumed, ASM-03=observed
- checked-by: ASM-03 only: the decider bot (an agent acting for the product manager) reading the papers, no person; source: docs/outline/INIT-MK47APP-002.md Q2 answer, with product-foundation/personas.md line 4 as the decider bot cites it. ASM-02: nobody checked it

## Q6 — Beliefs about shoppers and shops that only real use can test · round 1, 6 of 14

- question: How should the PRD close its seven remaining assumptions about how shoppers and shops behave?
- scenario: Kavita, the shopper, and Rajesh, the shop owner, have not been asked anything, and no shopper sees an offer in this item. All seven are assumed: ASM-01 (assumption: unclear offers cause disputes or wasted trips), ASM-04 (assumption: a reader who did not write the offer is a fair stand-in for a shopper), ASM-08 (assumption: a shopper reads "no other conditions" as there being none), ASM-09 (assumption: some shops cannot promise stock until the end date while others can), ASM-10 (assumption: a shopper understands "while stock lasts"), ASM-11 (assumption: a shopper reads the end date as including that day) and ASM-13 (assumption: 40 words is short enough). ASM-01 weighs most: if it is false, the item is re-scoped.
- example: None of these seven is proven. Each is accepted as a risk with the sign that would show it false: ASM-01 if shoppers and a shop owner who are asked report no such trouble; ASM-04 if a shopper cannot state an offer that passed the check; ASM-08 if a shopper asks the shop whether there are other conditions; ASM-09 if every shop asked can give the same stock promise; ASM-10 if a shopper takes "while stock lasts" to promise the item; ASM-11 if a shopper takes the offer to stop before the end date; ASM-13 if a shopper does not finish reading an offer of 40 words or fewer. These are looked for once real shoppers and shops are involved.
- recommendation: A — With test data only and no shopper seeing an offer, a wrong belief harms no one in this item, and the outline already chose not to hold the PRD for interviews. B is the safer choice if the owner is able to ask real people now.
- rests-on: no one has been interviewed [observed: intake § Context, Facts]; only test data is used [observed: intake § Context, Policies]; shoppers are not shown offers in this item [observed: intake, Out of scope]; asking shoppers and a shop owner before the PRD is signed was offered and not chosen [observed: docs/outline/INIT-MK47APP-002.md, Q1]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk, all seven: each stays unproven, with the sign already written in the PRD that would show it false, looked for once real shoppers and shops are involved | The work goes on, and each belief keeps its own test | The problem itself stays unproven while 2 weeks are spent on it | accepted-risk |
| **B** | Accepted risk for six. ASM-01 stays open: the product manager asks shoppers and a shop owner about it and brings the answer before the PRD is signed | Tests the problem before the PRD is signed | The PRD cannot be signed until real people have been asked | open |
| **C** | ASM-01 refuted: unclear offers do not cause disputes or wasted trips. The other six are accepted as in A | Stops work on a problem that does not exist | The item is re-scoped, and nothing in the papers shows this | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A. None of these seven is proven; no shopper or shop owner has been asked. Each is accepted as a risk, not confirmed, with the sign that would show it false: ASM-01: shoppers and a shop owner who are asked report no such trouble. ASM-04: a shopper cannot state an offer that passed the check. ASM-08: a shopper asks the shop whether there are other conditions. ASM-09: every shop asked can give the same stock promise. ASM-10: a shopper takes "while stock lasts" to promise that the item will be there. ASM-11: a shopper takes the offer to stop before the end date. ASM-13: a shopper does not finish reading an offer of 40 words or fewer. These signs are looked for once real shoppers and shops are involved, after this item. The test reader's result neither confirms nor closes any of them. If one proves false, the PRD's default if false applies; for ASM-01 the item is re-scoped. Condition given with the answer: if the rubric treats ASM-01 or ASM-09 as a checkable fact rather than a bet, say so and stop; do not relabel it to pass. (Judge's note, not part of the answer: the rubric does treat both as checkable facts, so this question does not settle them: Q7 asks them again and settles them.)
- answered-by: acting
- round: 1
- applies-to: 1
- targets: ASM-04, ASM-08, ASM-10, ASM-11, ASM-13
- item-closes: ASM-04=accepted-risk, ASM-08=accepted-risk, ASM-10=accepted-risk, ASM-11=accepted-risk, ASM-13=accepted-risk
- evidence: ASM-04=assumed, ASM-08=assumed, ASM-10=assumed, ASM-11=assumed, ASM-13=assumed

## Q7 — Two beliefs that asking people could settle now · round 1, 7 of 15

- question: How should the PRD close the two assumptions that can be checked now by asking people: that unclear offers cause disputes or wasted trips, and that shops differ in the stock promise they can make?
- scenario: ASM-01 (assumption: unclear offers cause disputes or wasted trips) and ASM-09 (assumption: some shops cannot promise stock until the end date while others can) are written as beliefs only real use can settle. The PRD's own sign for each is what people say when asked, so the product manager could check both now by asking shoppers and a shop owner. That makes them checkable facts, which cannot be closed as an accepted risk. Nobody has asked. If ASM-01 is false, the item is re-scoped; if ASM-09 is false, one stock promise could be required of every offer.
- example: That unclear offers cause disputes or wasted trips, and that shops differ in the stock promise they can make, are decisions to go on without a check, not facts. Nobody has been asked. If the first is false, the item is re-scoped; if the second is false, one stock promise could be required of every offer.
- recommendation: C — It matches the outline's choice to go on without checking first, and it says openly that there is no evidence. No paper supports A or B, and only a person can do what D asks.
- rests-on: no one has been interviewed [observed: intake § Context, Facts]; asking shoppers and a shop owner before the PRD is signed was offered and not chosen [observed: docs/outline/INIT-MK47APP-002.md, Q1]; only test data is used [observed: intake § Context, Policies]; shoppers are not shown offers in this item [observed: intake, Out of scope]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: people have been asked, and both hold | The problem and the stock rule rest on evidence | True only if someone has asked; the record has to name who and the source | confirmed |
| **B** | Refuted: people have been asked, and one or both are false | Stops work on a wrong belief early | The item is re-scoped (ASM-01) or its stock rule changes (ASM-09), so it goes back to the outline | refuted |
| **C** | Overridden: decided to go on without asking. Both are recorded as decisions with no evidence, and the owner sees each one before the PRD is signed | Keeps the outline's choice to go on with an unproven problem; the owner can still ask people first | 2 weeks may be spent on a problem that is rare or absent | overridden |
| **D** | Left open: the product manager asks shoppers and a shop owner, and brings the answers before the PRD is signed | Tests the reason for the item before it is signed | Departs from the outline, which chose not to check first, and the PRD cannot be signed until people have been asked | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C. That unclear offers cause disputes or wasted trips (ASM-01), and that some shops cannot promise stock until the end date while others can (ASM-09), are decisions to go on without a check, not facts. Nobody has been asked and there is no evidence either way. If ASM-01 is false, the item is re-scoped. If ASM-09 is false, one stock promise could be required of every offer. The owner must see each one separately and accept or change it before the PRD is signed.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: ASM-01, ASM-09
- item-closes: ASM-01=overridden, ASM-09=overridden
- evidence: ASM-01=assumed, ASM-09=assumed

## Q8 — An offer longer than 40 words · round 1, 8 of 15

- question: Is an offer longer than 40 words refused when the operator asks to record it, or recorded and only counted in the check?
- scenario: Deepak, the local operator, states an offer with several conditions and it comes to more than 40 words across its parts. The outline sets 40 words as a guardrail over the first 10 test offers; it does not say whether the product refuses a longer one. That is OPQ-02 (open question: is an offer longer than 40 words refused?). Whether 40 is the right number is ASM-13 (assumption: 40 words is short enough), which is untested.
- example: An offer longer than 40 words is still recorded. The 40 words are a guardrail: they are counted over the first 10 test offers, and any longer offer means the guardrail is not met.
- recommendation: A — A refusal could push the operator to leave out a condition, which is a worse failure than a long offer. It would also make the guardrail always pass, so it would stop showing whether offers are short.
- rests-on: 40 words is a guardrail counted with the success check [observed: docs/outline/INIT-MK47APP-002.md, Q11]; leaving out what was agreed counts as a failure of the shape [observed: docs/outline/INIT-MK47APP-002.md, Q11]; offers must be truthful, with conditions visible [observed: intake § Context, Facts]; 40 words is short enough for a shopper [assumed: ASM-13]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Not refused: the offer is recorded, and the 40 words are only counted in the check of the first 10 test offers | Nobody has to cut an agreed condition to get an offer recorded, and the count shows whether offers really stay short | A long offer can be recorded, and it cannot be edited or withdrawn in this item |
| **B** | Refused: nothing is recorded, and the operator is told the limit and how many words the offer has | Every recorded offer is short | An operator may drop a condition to fit, so the record would not match what the shop agreed; it adds a refusal and a message based on an untested number |

- raiser: product-manager
- blocks: false
- kind: user-visible
- answer: A. An offer longer than 40 words is still recorded. The 40 words are a guardrail: they are counted over the first 10 test offers, and any longer offer among those 10 means the guardrail is not met.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: OPQ-02

## Q9 — The same offer recorded again · round 1, 9 of 15

- question: When the operator records, as a new attempt, an offer identical to one already recorded for that shop, is it recorded again or refused?
- scenario: Deepak, the local operator, records an offer, sees MSG-01 (message: the offer was recorded), and later states the same offer again, perhaps because he forgot. REQ-06 (requirement: one attempt sent more than once is recorded once) does not cover this, because it is a new attempt. That is OPQ-03 (open question: what happens to an identical offer in a new attempt?). He cannot look up what is recorded, and cannot withdraw a copy in this item.
- example: If the operator states an offer identical to one already recorded and asks to record it as a new attempt, it is recorded as a separate offer with its own agreement confirmation, who and when. One attempt sent more than once is still recorded once.
- recommendation: A — No shopper sees offers in this item, so a copy misleads nobody yet, and no rule in the intake or outline forbids it. B needs an exception to the rule that recorded offers are not shown.
- rests-on: shoppers are not shown offers in this item [observed: intake, Out of scope]; reading a recorded offer back is out of scope [observed: docs/outline/INIT-MK47APP-002.md, non-goals]; the intake's rules do not mention identical offers [observed: intake, Rules]; only test data is used [observed: intake § Context, Policies]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Recorded as a separate offer, with its own agreement confirmation, who and when | Adds no rule, refusal or message; each record is what the operator stated and confirmed | A copy made by mistake stays, and the item that shows offers has to deal with it |
| **B** | Refused: nothing is recorded, and the operator is told that the same offer is already recorded for this shop | No identical copies are kept | Adds a refusal and a message, and tells the operator about a recorded offer, which REQ-10 (requirement: no recorded offer is shown) now rules out |

- raiser: product-manager
- blocks: false
- kind: user-visible
- answer: A. If the operator states an offer identical to one already recorded and asks to record it as a new attempt, it is recorded as a separate offer with its own agreement confirmation, who and when. The operator must confirm the shop's agreement again for the new attempt. One attempt sent more than once is still recorded once. Accepted downside to keep visible: a mistaken copy cannot be withdrawn in this item, and the item that shows offers must decide how to handle identical ones.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: OPQ-03

## Q10 — How long the operator waits · round 1, 10 of 15

- question: How long may the operator wait for an outcome before the attempt to record an offer counts as failed?
- scenario: Deepak, the local operator, has asked to record an offer and sees MSG-04 (message: the offer is being recorded, wait). REQ-04 (requirement: a visible wait with a limit) needs a duration, and no paper gives one. That is OPQ-04 (open question: how long may the operator wait?). Once the limit passes, he sees MSG-05 (message: not recorded, try again), and nothing from that attempt may be recorded later. Either number is a proposal: nothing has been built, so no wait has been measured.
- example: After asking to record an offer, the operator sees that it is being recorded for at most 10 seconds. If there is no outcome by then, the attempt has failed: nothing from it is recorded, then or later, and the operator is told to try again. The 10 seconds are a proposed number that has not been tested.
- recommendation: A — A failed attempt leaves nothing behind and can simply be made again, so a short limit costs little. The number is cheap to change once real waits can be measured.
- rests-on: an attempt that passes the limit records nothing, then or later, and can be tried again [observed: docs/prd/INIT-MK47APP-002/1.md, REQ-05 and JRN-03]; no duration is given in the intake or the outline [observed: docs/intake/INIT-MK47APP-002.md and docs/outline/INIT-MK47APP-002.md]; the product's services are planned, not live [observed: .prayog/programme.json]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | 10 seconds | The operator soon knows whether to try again | On a slow connection, an attempt that needed a little longer counts as failed and has to be made again |
| **B** | 30 seconds | Fewer slow attempts are counted as failed | The operator may wait half a minute only to be told to try again |

- raiser: product-manager
- blocks: false
- kind: user-visible
- answer: A. After asking to record an offer, the operator sees that it is being recorded for at most 10 seconds. If there is no outcome by then, the attempt has failed: nothing from it is recorded, then or later, and the operator is told to try again. The 10 seconds are a proposed number that has not been tested.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: OPQ-04

## Q11 — Which staff actions leave a trace · round 1, 11 of 15

- question: Which actions of the local operator are kept so that they can be traced: only offers that were recorded, or refused and failed attempts too?
- scenario: Deepak, the local operator, records an offer, or tries to and is refused or fails. The intake's policy says staff actions are traceable, without saying which. REQ-09 (requirement: who recorded an offer and when is kept) covers recorded offers only. That is OPQ-05 (open question: which staff actions are kept as traceable?).
- example: In this item the traceable staff action is recording an offer: who recorded it and when is kept with the offer. Attempts that were refused or failed are not kept. Whether they should be is settled before real staff and shops use the product.
- recommendation: A — Recording is the only action that changes anything in this item, and A keeps exactly what the outline decided. The policy could be read as covering attempts too, so the owner should confirm this narrow reading.
- rests-on: what is kept is the offer, the agreement confirmation, who and when [observed: docs/outline/INIT-MK47APP-002.md, Q7]; staff actions are traceable, with no list of which [observed: intake § Context, Policies]; nobody views action records through the product in this item [observed: docs/outline/INIT-MK47APP-002.md, Q7]; only test data is used [observed: intake § Context, Policies]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Recorded offers only: who recorded each one and when | Keeps what the outline decided is kept, and nothing more about staff | A refused or failed attempt leaves no trace, including one without the shop's agreement; this reads the policy narrowly |
| **B** | Recorded offers, and also each refused or failed attempt: who, when and why it was not recorded, without the offer's wording | Covers every attempt, so repeated tries without agreement or by someone not allowed could be noticed | Keeps more about people than the outline decided, needs an answer for someone the product cannot identify, and nobody can view it in this item |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A. In this item the traceable staff action is recording an offer: who recorded it and when is kept with the offer. Attempts that were refused or failed are not kept. Whether they should be is settled before real staff and shops use the product. This is a narrow reading of the traceability policy; keep it visible for the owner. Whether attempts must be traced with real staff and shops is a security and privacy decision for the human.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: OPQ-05

## Q12 — Making what the operator states safe to keep · round 1, 12 of 15

- question: How is what the operator states about an offer made safe when the product keeps it?
- scenario: Deepak, the local operator, states the items, price or discount, conditions, dates and stock statement, and the product keeps them. Anything a person states could contain text that a computer would act on, or a date that does not exist, and a later item will show these offers to shoppers. The outline does not cover this. It is OPQ-06 (open question: how is what the operator states made safe when stored?).
- example: What the operator states is kept as plain text, exactly as stated, and is never acted on as an instruction. A date that is not a real date counts as not stated: the offer is not recorded and the operator is told which date is missing. Any later item that shows an offer treats it as plain text too.
- recommendation: A — Never acting on the text is what makes it safe, and A does that without changing what the shop agreed. B could refuse honest offers and does not remove the need for A.
- rests-on: no part is changed from what was stated [observed: docs/prd/INIT-MK47APP-002/1.md, CTR-01]; changing what was agreed counts as a failure of the shape [observed: docs/outline/INIT-MK47APP-002.md, Q11]; showing offers to shoppers comes in a later item [observed: intake, Comes next]; an offer with a missing part is not recorded [observed: docs/outline/INIT-MK47APP-002.md, Q6]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Kept as plain text exactly as stated and never acted on as an instruction. A date that is not a real date counts as not stated, so the offer is refused and the date is named as missing | Changes nothing the shop agreed, and works in any language | Odd characters are kept as they are, no upper length is set, and every later item that shows offers has to treat them as plain text too |
| **B** | As A, and an offer containing characters outside plain writing is refused, with a message naming the part | Less unusual text is kept | "Plain writing" has to be defined; a currency sign or a local language could be refused by mistake; adds a refusal and a message |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A. What the operator states is kept as plain text, exactly as stated, and is never acted on as an instruction. A date that is not a real date counts as not stated: the offer is not recorded and the operator is told which date is missing. Any later item that shows an offer must treat it as plain text too; this item builds nothing for that. This does not set an upper length for a stated part.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: OPQ-06

## Q13 — Whose date counts as today · round 1, 13 of 15

- question: Whose date counts as "today" when the product decides whether an offer is not started, running or ended, and whether its end date is already past?
- scenario: Deepak, the local operator, records an offer close to midnight, or from a place where the date differs from the shop's. "Today" decides two things: STA-01 (state: not started), STA-02 (state: running) and STA-03 (state: ended), and the refusal in REQ-03 (requirement: an end date already past is refused). The outline settles the states by date but not whose date. That is OPQ-07 (open question: whose "today" is used?).
- example: "Today" is the local date where the shop is. It decides whether an offer is not started, running or ended, and whether its end date is already past when it is being recorded. An offer runs until the end of its end date at the shop.
- recommendation: A — The offer is honoured at the shop, so the shop's date is the one that matters to a shopper. B gives one word two meanings and could let an ended offer be recorded.
- rests-on: an offer belongs to one shop [observed: intake, Rules]; the shop honours the offer [observed: intake § Context, People]; an offer runs through its end date inclusive, and only the dates move it [observed: docs/outline/INIT-MK47APP-002.md, Q10]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | The local date where the shop is | An offer runs on the same days the shop honours it, wherever the operator is | The product has to know the local date at each shop |
| **B** | The local date where the operator is when recording, and where the shop is afterwards | The operator is never refused a date that is still today for them | Two meanings of "today": an offer could be recorded that has already ended at the shop |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A. "Today" is the local date where the shop is. It decides whether an offer is not started, running or ended, and whether its end date is already past when it is being recorded. An offer runs until the end of its end date at the shop.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: OPQ-07

## Q14 — The operator's identity and how long test records stay · round 1, 14 of 15

- question: Whose identity is kept as "who recorded it", and how long do the recorded test offers stay in the product?
- scenario: Deepak, the local operator, records an offer, and the product keeps who did it and when. The PRD calls this record "not personal: test data only", but who recorded an offer is personal data if it names a real person. It also sets no period for keeping the records. PDC-07 (decision: the offer, the agreement confirmation, who and when are kept) settles neither point. The copies kept outside the product for the success check are not part of this question; the outline settled those.
- example: "Who recorded it" is the identity of the one test operator, never a real person's name, so the record holds no personal data. The recorded test offers are kept until real shops are to be used, and are removed before then. Removing them is not something the product does in this item.
- recommendation: A — It follows the policy of test data only, and gives the records an end without adding anything to this item. How long real records are kept stays a separate decision for later.
- rests-on: only test data is used [observed: intake § Context, Policies]; one test operator is set up in advance in this item [observed: Q1]; how long records are kept is to be settled before real shops are used [observed: docs/outline/INIT-MK47APP-002.md, assumptions]; withdrawing an offer is out of scope [observed: intake, Out of scope]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Test identity only, and a limit: "who" is the one test operator and never a real person's name, and all recorded test offers are removed before real shops are used | "Not personal" becomes true, and no test offer is left among real ones | The record shows the test operator, not which real person was acting; someone has to do the removal |
| **B** | Test identity only, as in A, but with no limit set now: how long records stay is settled before real shops are used | Leaves the period to whoever prepares for real shops | How long the records stay remains unknown in this PRD |
| **C** | A real person's identity is kept: the record is personal data, and needs a reason for holding it and a period | Shows which real person acted | Goes against the policy of test data only, and needs a privacy decision by the human |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A. "Who recorded it" is the identity of the one test operator, never a real person's name, so the record holds no personal data. The recorded test offers are kept until real shops are to be used, and are removed before then. Removing them is not something the product does in this item. Keep visible for the owner: no one is named to do the removal; if more than one person uses the test identity the record will not show which of them acted; this must be decided again before real staff use the product. (Who answered: the decider bot handed this to the human as a privacy question; the human was shown it and asked the coordinator to decide, and the coordinator chose.)
- answered-by: acting
- round: 1
- applies-to: 1
- targets: R7b, PDC-07

## Q15 — No shop stated, or a shop the product does not know · round 1, 15 of 15

- question: What happens when the operator asks to record an offer without saying which shop it is for, or names a shop the product does not know?
- scenario: Deepak, the local operator, states every part of an offer but not the shop, or gets the shop wrong. An offer belongs to one shop, yet REQ-01 (requirement: an offer with every required part is recorded) does not list the shop among the required parts, and REQ-02 (requirement: a missing part is refused) does not mention it. One test shop is preloaded and no shop can be added in this item. No open question in the PRD covers this case.
- example: The shop is a required part of an offer. If the operator does not state it, nothing is recorded and the operator is told that the shop is missing. If the product does not know the shop, nothing is recorded, and the operator is told so and told to state a shop the product knows.
- recommendation: A — Which shop an offer belongs to is part of what the shop agreed, so it should be stated and checked like the other parts. B is simpler today but leaves out a rule that the next shop makes necessary.
- rests-on: an offer belongs to one shop [observed: intake, Rules]; one test shop is preloaded [observed: intake § Context, Facts]; shop sign-up is out of scope [observed: intake, Out of scope]; the shop is among what is kept with an offer but not among the required parts [observed: docs/prd/INIT-MK47APP-002/1.md, CTR-01 and REQ-01]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | The shop is a required part. If it is not stated, nothing is recorded and MSG-02 (message: not recorded, names each missing part) names it. If the product does not know the shop, nothing is recorded and the operator is told so, and told to state a shop the product knows | No offer is recorded for the wrong shop or for none, and the rule still holds when there are more shops | The operator states a shop although only one exists now; adds one more case to a message |
| **B** | The operator does not state the shop. Every offer in this item belongs to the one preloaded test shop, and the operator sees which shop that is while stating the offer | One less thing to state, and the mistake cannot happen in this item | Holds only while there is one shop; the rule has to be added when a second one comes |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A. The shop is a required part of an offer. If the operator does not state it, nothing is recorded and the operator is told that the shop is missing. If the product does not know the shop, nothing is recorded, and the operator is told so and told to state a shop the product knows. In this item the only known shop is the preloaded test shop; no way of adding a shop is included. Limit: this does not catch naming a known but wrong shop.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: R4, R9

## Q16 — Is a test operator set up in advance? · round 2, 1 of 1

- question: How should the PRD close the assumption that one test operator is already set up before anyone uses this item?
- scenario: Deepak, the local operator, asks to record an offer for the test shop. Under REQ-08 (requirement: anyone not recognised as the local operator is refused), the product must already recognise him. Q1 moved setting up operators to a later phase and relied on one test operator being set up in advance. ASM-15 (assumption: a test operator is set up in advance) records that this was inferred from the preloaded test shop. The intake does not say it, and nobody has checked it. If it is false, every attempt is refused and no offer can be recorded.
- example: One test operator is set up in advance, outside the product, as the test shop is. This is a decision, not a checked fact: the intake mentions only the test shop. Until it is done, every attempt to record an offer is refused with MSG-07 (message: this person cannot record an offer, and to ask the local operator to record it). No one is named to do it yet.
- recommendation: C — Q1 already chose to rely on a test operator set up in advance, and no paper supports claiming A or B. C keeps that choice and makes the dependency visible to the owner.
- rests-on: setting up operators was moved to a later phase, with one test operator set up in advance [observed: Q1]; the intake says one test shop is preloaded and does not mention a test operator [observed: intake § Context, Facts]; the product's services are planned, not live [observed: .prayog/programme.json]; only test data is used [observed: intake § Context, Policies]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: someone has checked that a test operator is provided in advance, as the test shop is | The PRD stays as written and rests on a checked fact | True only if someone has checked; the record has to name who and the source, and no paper read here shows it | confirmed |
| **B** | Refuted: no test operator is provided in advance, so this item has to include a way to set one up | The item does not depend on something nobody provides | Reopens Q1: adds a role, a flow and its refusals to a 2-week item, and the PRD goes back for revision | refuted |
| **C** | Overridden: decided, without a check, that one test operator is set up in advance outside the product, as the test shop is. The PRD says that no offer can be recorded until that is done | Keeps the scope chosen in Q1 and says openly that this is a decision, not a fact | No one is named to do it; if it is not done, the item cannot be used or tested | overridden |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C. One test operator is set up in advance, outside this item, by analogy with the preloaded test shop. This is a decision, not a checked fact: the intake says only that one test shop is preloaded and says nothing about an operator. Until the test operator is set up, every attempt to record an offer is refused with MSG-07. No one is named to do it yet. Keep visible for the owner: who sets up the test operator, and by when.
- answered-by: acting
- round: 2
- applies-to: 1
- targets: ASM-15
- evidence: none
- asked-to: PM

## Q17 — Does the success check cover the stock statement? · round 2, 2 of 2

- question: Should the success check also require the reader to say which stock promise each test offer makes: while stock lasts, or held in stock until the end date?
- scenario: Deepak, the local operator, records an offer with its stock statement, which is a required part. The success check in PDC-03 (decision: the success measure, 10 of 10) asks a reader for the shop, items, price or discount, conditions, and start and end dates, but not the stock statement. So all 10 offers could pass while the reader cannot tell which promise any of them makes. The success measure was answered before the stock statement was decided, and no later question revisited the list. This came from the red team's attack on candidate 1.
- example: Success is that 10 of the first 10 test offers can each be understood by a person who did not write it: without asking anyone, they correctly say the shop, items, price or discount, conditions, start and end dates, and whether the offer lasts while stock lasts or the shop holds the item until the end date.
- recommendation: A — The stock promise decides whether a trip can be wasted, and the reader is already reading the same offer, so the product needs no extra work. It checks only that the promise can be read, not what a shopper expects from it, which stays an accepted risk.
- rests-on: the success check lists no stock statement [observed: docs/outline/INIT-MK47APP-002.md, Q3]; an offer that states neither stock promise is not recorded, and the statement must be understood without asking the shop [observed: docs/outline/INIT-MK47APP-002.md, Q9]; a shopper understands what "while stock lasts" means for the trip [assumed: ASM-10]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Add it: the reader must also say which stock promise the offer makes; 10 of 10 stays | The check covers every required part that bears on the trip | Changes a success measure already carried from the outline, and the check could now fail on one more part |
| **B** | Leave it out: the check stays as written | Nothing in the outline or the PRD changes | The check can pass without showing that the stock promise can be read from the offer |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A. Success is that 10 of the first 10 test offers can each be understood by a person who did not write it: without asking anyone, they correctly say the shop, items, price or discount, conditions, start and end dates, and whether the offer lasts while stock lasts or the shop holds the item in stock until the end date. The number (10 of 10), the timing, the 40-word guardrail and the kill limit do not change. This checks only that the reader can tell which stock promise the offer makes. It does not show what a shopper expects from "while stock lasts" (ASM-10, the assumption that a shopper understands it), which stays an accepted risk.
- answered-by: acting
- round: 2
- applies-to: 1
- targets: PDC-03
- supersedes: outline Q3

## Q18 — Promote candidate 1 to the live PRD · round 4, 1 of 1

- question: Should candidate 1, the only candidate, be promoted to the live PRD for this item?
- scenario: Deepak, the local operator, records an offer for the test shop part by part, with the shop's agreement. Readiness passed candidate 1 in round 4 with no failing row, and the red team recorded no rival, so there is nothing to compare; only the product manager can promote. The red team found one gap in the text. Deepak confirms that the shop agreed, then changes the price before asking to record. REQ-01 (requirement: an offer is recorded with "the shop's agreement confirmed for this attempt") does not say whether the earlier confirmation still counts. The choice also settles PDC-06 (decision: the offer is stated part by part), which rests on ASM-06 (assumption: shops' offers can be stated in these separate parts), an accepted risk that nobody has checked.
- example: Candidate 1 is promoted to the live PRD. It is the only candidate: the red team recorded no rival. Known gap: it does not say that changing a part after the shop's agreement is confirmed means confirming again.
- recommendation: A — Candidate 1 passed every readiness row and no other shape meets the objective better. The gap can reach no real shop or shopper, because this item holds test data only and shows offers to nobody, so it does not justify another full round.
- rests-on: candidate 1 is handed over with no material failure [observed: docs/readiness/INIT-MK47APP-002/report.md]; the red team recorded no rival [observed: docs/prd/INIT-MK47APP-002/2.md]; this item holds test data only and shows no offer to anyone [observed: docs/prd/INIT-MK47APP-002/1.md, REQ-10 and constraints]; shops' offers can be stated in the separate parts [assumed: ASM-06]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Promote candidate 1 as it stands | The PRD moves on to the owner's decision packet and the PRD gate; it passed every readiness row and carries the objective word for word | The gap stays in the text: a part changed after the confirmation could be recorded without the shop agreeing to it, until a rule is added |
| **B** | Do not promote yet: send candidate 1 back to its author to add one rule, that changing any part after the confirmation means confirming the shop's agreement again | The rule that an offer is created only with the shop's agreement is closed in the text before the PRD goes live | Another round of writing, readiness, red team and this step, for a gap that no readiness row failed |

- raiser: product-manager
- blocks: true
- kind: promote
- answer: A. Candidate 1 is promoted to the live PRD. It is the only candidate: the red team recorded no rival, and readiness round 4 found no failing row. This keeps the part-by-part shape (PDC-06). ASM-06 stays an accepted, unchecked risk with its limit of 2 in 10; promotion does not confirm it. Known gap, to keep visible for the owner: the PRD does not say in so many words that changing a part after the shop's agreement is confirmed means confirming again. The acting reading is that it does, because REQ-07 refuses an offer when the operator has not confirmed that the shop agreed 'to it', and a changed offer is not the one that was confirmed. The owner should confirm this reading, or have the rule added, before the PRD is signed. Promotion is not the owner's approval, and it settles none of the points left to the owner.
- answered-by: acting
- round: 4
- applies-to: 1
- targets: PDC-06
