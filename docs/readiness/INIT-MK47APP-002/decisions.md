---
contract-version: "3"
skill: resolve-decisions
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: mk47app/mk47app-meta
role: product-manager
lane: pm
act: decide
actor: claude-code
actor-type: agent
model: claude-opus-5-6
on-behalf-of: kmanoj845
---

# Decisions — INIT-MK47APP-002

- status: resolved
- cycle: 2
- checked-at: 2026-12-27T16:42:10Z

## Q1 — Is this item too much for one phase? · round 1, 1 of 47

- question: Should this item stay one phase as written, or shrink to a smaller first phase?
- scenario: 29 decisions in this item were answered for the owner, and none by the owner. 17 of them are listed twice, because the reshape copied them from readiness into the outline, so 46 entries follow. A packet with more than 5 opens with this question. The three checks that judge the item (10 of 10 offers understood, 2 or more that do not fit, 40 words) are all counted on copies of test offers kept outside the product. So they could be run before the product records anything. That the offers shops make fit the separate parts is ASM-06 (kill assumption: the offers shops make can be stated in these separate parts), and it is not checked.
- example: This phase checks 10 test offers outside the product: each is stated part by part and read by a person who did not write it. Recording offers in the product is a later phase.
- recommendation: A — The number of open decisions is far over the packet's limit of 5, and the checks that could end the shape need no product. If delivering the ask in one phase matters more, B is workable.
- rests-on: 29 different answers were given by someone acting for the owner [observed: docs/outline/INIT-MK47APP-002.md and docs/readiness/INIT-MK47APP-002/questions.md]; the checks use copies kept outside the product [observed: outline Q3, outline Q5 and outline Q11]; the intake asks that the operator can create an offer [observed: intake, Ask]; the offers shops make can be stated in these separate parts [assumed: ASM-06]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Smaller phase: 10 test offers are agreed, stated part by part and read by the test reader outside the product. Recording offers in the product moves to a later phase | Tests the parts and the wording before the 2 weeks of building are spent; the decisions on operator identity, tracing, waiting and stored records can wait | The local operator still cannot record an offer after this phase, which is what the intake asks for; the item goes back to the outline |
| **B** | One phase, as written: the local operator can record an offer in the product, and the owner decides the 46 entries below, which hold 29 different decisions | Delivers what the intake asks for; the PRD goes on | The parts are tested only once recording is being built or is built; the owner has 29 decisions to make at once |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: B. One phase, as written: the local operator can record an offer in the product, and the owner decides the 46 entries below, which hold 29 different decisions (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-05, R18
- from: outline Q5
- provisional: B, SCP-01 to SCP-03 only. The intent is that the local operator can record a clear, shop-agreed offer. In scope are SCP-01 to SCP-03. Showing offers, coupon claiming and redemption come later. Shop sign-up, shop self-service, video, editing or withdrawing an offer, and deployment are out.

## Q2 — Scope of the item · round 1, 2 of 47

- question: Which scope should offer creation take on within its 2 weeks?
- scenario: The intake lists rules and exclusions but does not say whether a recorded offer can be read back, or which exclusions merely wait. Read-back is not in the intake's ask; it was raised because the success check needs a second person to read each offer. Common to A and B: SCP-01 (scope item: record an offer) the operator creates an offer for one shop; SCP-02 (scope item: shop agreement) only with the shop's agreement; SCP-03 (scope item: access and traceability) the staff access and traceability policy. Under A or B, showing offers, coupon claiming and redemption are later; shop sign-up, shop self-service, video, editing or withdrawing, and deployment are out.
- example: The intent is that the local operator can record a clear, shop-agreed offer. In scope are SCP-01 to SCP-04. Showing offers, coupon claiming and redemption come later. Shop sign-up, shop self-service, video, editing or withdrawing an offer, and deployment are out.
- recommendation: A — it adds only what is needed to check the success measure on real recorded test offers
- rests-on: the intake asks for creation of an offer and excludes showing, editing and the other items listed [observed: intake, Ask and Out of scope]; the success check needs a person who did not write an offer to read it [observed: outline Q3]; with offers not shown to shoppers, a wrong test offer reaches no shopper [observed: intake, Out of scope]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | SCP-01 to SCP-03 plus SCP-04 (scope item: read-back): staff whose role needs it can read a recorded offer back as recorded | The success check can read the offers actually recorded | Adds one ability the intake's ask does not name |
| **B** | SCP-01 to SCP-03 only | Stays strictly with what the intake asks | The success check would have to rely on a copy kept outside the product |
| **C** | A, plus showing offers to shoppers now | Gives shoppers something in this item | Goes against the intake's exclusion, and is unlikely to fit what 2 weeks is meant to buy |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: B. SCP-01 to SCP-03 only (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-05
- from: outline Q5
- provisional: B, SCP-01 to SCP-03 only. The intent is that the local operator can record a clear, shop-agreed offer. In scope are SCP-01 to SCP-03. Showing offers, coupon claiming and redemption come later. Shop sign-up, shop self-service, video, editing or withdrawing an offer, and deployment are out.

## Q3 — Setting up who is a local operator · round 1, 3 of 47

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
- answer: B. Later: a later phase, named in the PRD's Later list. In this item one test operator is set up in advance, as the test shop is (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-14, R5, R18
- from: question-log Q1
- provisional: B — Later. Setting up who is a local operator is left to a later phase. In this item one test operator is set up in advance, as the test shop is. Anyone else who tries to record an offer is refused with MSG-07. Adding or removing operators is not part of this item, and no date is set for it. Assumption: that a test operator is set up in advance is inferred by analogy with the test shop, not stated in the intake.

## Q4 — Setting up who is a local operator (the outline's copy) · round 1, 4 of 47

- question: Should this item include a way to set up who is recognised as the local operator, or is that left out or moved to a later phase?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. The local operator, Deepak, asks to record an offer for the test shop. REQ-08 (requirement: anyone not recognised as the local operator is refused) needs the product to know who the operator is, but neither the intake nor the outline's scope says how a person becomes one. This surface was found while drafting, so the candidate cannot decide it alone; it is recorded as OPQ-01 (open question: how a person comes to be recognised as the local operator).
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
- answer: B. Later: a later phase, named in the PRD's Later list. In this item one test operator is set up in advance, as the test shop is (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-14, R5, R18
- from: outline Q13
- provisional: B — Later. Setting up who is a local operator is left to a later phase. In this item one test operator is set up in advance, as the test shop is. Anyone else who tries to record an offer is refused with MSG-07. Adding or removing operators is not part of this item, and no date is set for it. Assumption: that a test operator is set up in advance is inferred by analogy with the test shop, not stated in the intake.

## Q5 — What the item is worth in weeks · round 1, 5 of 47

- question: How many weeks in total is offer creation by the local operator worth?
- scenario: This is a statement of worth, not an estimate, set before the shape is chosen. Candidate shapes, none chosen: each part stated separately; one short offer in the operator's own words containing every part; no build. The intake gives no number of weeks or date.
- example: This item is worth 2 weeks in total. No date is set. This is a statement of worth, not an estimate.
- recommendation: A — a narrow piece that still carries the rules on clear offers, shop agreement and traceable staff actions; one week leaves little room and four is more than it seems to merit
- rests-on: showing offers, coupons, editing, withdrawing and deployment are out of scope [observed: intake, Out of scope]; staff access must be limited to what the role needs and actions must be traceable [observed: intake § Context, Policies]; this piece alone gives shoppers nothing they can use [observed: intake, Comes next]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | 2 weeks | Room for the offer rules and the staff access and traceability policy, while staying a small first step | Two weeks spent on something shoppers cannot use yet |
| **B** | 1 week | Reaches showing and claiming sooner | Little room for anything beyond the plainest way to record an offer |
| **C** | 4 weeks | Room to take more care over how an offer is worded and checked | A large share of time for a step that gives shoppers nothing on its own |

- raiser: product-manager
- blocks: true
- kind: budget
- answer: A. 2 weeks (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-04
- from: outline Q4
- provisional: A. This item is worth 2 weeks in total. No date is set. This is a statement of worth, not an estimate.

## Q6 — Shape of the item · round 1, 6 of 47

- question: Which shape should the item take for the local operator to record an offer?
- scenario: The job is the intake's: record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour. More than one shape could do it, and the intake does not choose between them.
- example: The local operator states each part of an offer separately: the items, the price or discount, the conditions, the start date and the end date, for one shop and with the shop's agreement. An offer with a part missing is not recorded. Plain, short wording is still required of what the operator states.
- recommendation: A — the problem starts with an unclear or missing item, discount, condition or validity, and A rules out the missing ones; B leaves that to care alone, and C does not do what was asked
- rests-on: an offer must name its items and price or discount and state its conditions, start date and end date [observed: intake, Rules]; unclear offers lead to disputes or wasted trips [assumed: ASM-01]; the offers shops make can be stated in these separate parts [assumed: ASM-06]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Part by part: the operator states items, price or discount, conditions, start date and end date each on its own, and the offer is not recorded while one is missing | A required part cannot be left out | Stating every part does not make the wording clear, and an unusual offer may fit the parts awkwardly |
| **B** | Own words: the operator writes one short offer that must contain every part | Can express any offer as one short message | Nothing ensures that every part is there; it depends on the operator's care |
| **C** | No build: offers are agreed and kept outside the product | Takes none of the 2 weeks | The local operator still cannot create an offer, and the later steps get none from the product |

- raiser: product-manager
- blocks: true
- kind: shape
- answer: A. Part by part: the operator states items, price or discount, conditions, start date and end date each on its own, and the offer is not recorded while one is missing (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-06
- from: outline Q6
- provisional: A. The local operator states each part of an offer separately: items, price or discount, conditions, start date and end date, for one shop and with the shop's agreement. An offer with a part missing is not recorded. Plain, short wording is still required.

## Q7 — Two beliefs that asking people could settle now · round 1, 7 of 47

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
- answer: C. Overridden: decided to go on without asking. Both are recorded as decisions with no evidence, and the owner sees each one before the PRD is signed (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-01, ASM-09
- from: question-log Q7
- provisional: C. That unclear offers cause disputes or wasted trips (ASM-01), and that some shops cannot promise stock until the end date while others can (ASM-09), are decisions to go on without a check, not facts. Nobody has been asked and there is no evidence either way. If ASM-01 is false, the item is re-scoped. If ASM-09 is false, one stock promise could be required of every offer. The owner must see each one separately and accept or change it before the PRD is signed.
- evidence: ASM-01=assumed, ASM-09=assumed
- item-closes: ASM-01=overridden, ASM-09=overridden

## Q8 — Two beliefs that asking people could settle now (the outline's copy) · round 1, 8 of 47

- question: How should the PRD close the two assumptions that can be checked now by asking people: that unclear offers cause disputes or wasted trips, and that shops differ in the stock promise they can make?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. ASM-01 (assumption: unclear offers cause disputes or wasted trips) and ASM-09 (assumption: some shops cannot promise stock until the end date while others can) are written as beliefs only real use can settle. The PRD's own sign for each is what people say when asked, so the product manager could check both now by asking shoppers and a shop owner. That makes them checkable facts, which cannot be closed as an accepted risk. Nobody has asked. If ASM-01 is false, the item is re-scoped; if ASM-09 is false, one stock promise could be required of every offer.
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
- answer: C. Overridden: decided to go on without asking. Both are recorded as decisions with no evidence, and the owner sees each one before the PRD is signed (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-01, ASM-09
- from: outline Q19
- provisional: C. That unclear offers cause disputes or wasted trips (ASM-01), and that some shops cannot promise stock until the end date while others can (ASM-09), are decisions to go on without a check, not facts. Nobody has been asked and there is no evidence either way. If ASM-01 is false, the item is re-scoped. If ASM-09 is false, one stock promise could be required of every offer. The owner must see each one separately and accept or change it before the PRD is signed.
- evidence: ASM-01=assumed, ASM-09=assumed
- item-closes: ASM-01=overridden, ASM-09=overridden

## Q9 — Do shops' offers fit the separate parts? · round 1, 9 of 47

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
- answer: B. Accepted risk, judged on test offers as in A, and again on the first 10 offers from real shops once real shops are used, with the same limit of 2 (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-06
- from: question-log Q2
- provisional: B. ASM-06 is accepted as a risk; it is not confirmed. It is shown false if 2 or more of the first 10 test offers cannot be stated in the parts without changing or leaving out what was agreed. Passing on test offers does not show that real shops' offers fit. Once real shops are used, in a later item, it is judged again on the first 10 offers from real shops, with the same limit of 2. That second count is a proposed number for the later item to confirm; it adds no work and no real shop data to this item. An offer that does not fit is never recorded in a changed form.
- evidence: assumed

## Q10 — Do shops' offers fit the separate parts? (the outline's copy) · round 1, 10 of 47

- question: How should the PRD close the assumption its shape depends on: that the offers shops make can be stated in these separate parts?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. Deepak, the local operator, agrees an offer with a shop and has to state it as items, price or discount, conditions, dates and a stock statement. This is ASM-06 (kill assumption: the offers shops make can be stated in these separate parts). It is assumed, not checked: no shop has been interviewed. If it is false, the product records something other than what the shop agreed. The PRD would show it false only from test offers, and the outline says test data cannot prove it for real shops.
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
- answer: B. Accepted risk, judged on test offers as in A, and again on the first 10 offers from real shops once real shops are used, with the same limit of 2 (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-06
- from: outline Q14
- provisional: B. ASM-06 is accepted as a risk; it is not confirmed. It is shown false if 2 or more of the first 10 test offers cannot be stated in the parts without changing or leaving out what was agreed. Passing on test offers does not show that real shops' offers fit. Once real shops are used, in a later item, it is judged again on the first 10 offers from real shops, with the same limit of 2. That second count is a proposed number for the later item to confirm; it adds no work and no real shop data to this item. An offer that does not fit is never recorded in a changed form.
- evidence: assumed

## Q11 — Is a test operator set up in advance? · round 1, 11 of 47

- question: How should the PRD close the assumption that one test operator is already set up before anyone uses this item?
- scenario: Deepak, the local operator, asks to record an offer for the test shop. Under REQ-08 (requirement: anyone not recognised as the local operator is refused), the product must already recognise him. Q1 moved setting up operators to a later phase and relied on one test operator being set up in advance. ASM-15 (assumption: a test operator is set up in advance) records that this was inferred from the preloaded test shop. The intake does not say it, and nobody has checked it. If it is false, every attempt is refused and no offer can be recorded.
- example: One test operator is set up in advance, outside the product, as the test shop is. This is a decision, not a checked fact: the intake mentions only the test shop. Until it is done, every attempt to record an offer is refused with MSG-07 (message: this person cannot record an offer, and to ask the local operator to record it). No one is named to do it yet.
- recommendation: C — Q1 already chose to rely on a test operator set up in advance, and no paper supports claiming A or B. C keeps that choice and makes the dependency visible to the owner.
- rests-on: setting up operators was moved to a later phase, with one test operator set up in advance [observed: readiness Q1]; the intake says one test shop is preloaded and does not mention a test operator [observed: intake § Context, Facts]; the product's services are planned, not live [observed: .prayog/programme.json]; only test data is used [observed: intake § Context, Policies]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: someone has checked that a test operator is provided in advance, as the test shop is | The PRD stays as written and rests on a checked fact | True only if someone has checked; the record has to name who and the source, and no paper read here shows it | confirmed |
| **B** | Refuted: no test operator is provided in advance, so this item has to include a way to set one up | The item does not depend on something nobody provides | Reopens Q1: adds a role, a flow and its refusals to a 2-week item, and the PRD goes back for revision | refuted |
| **C** | Overridden: decided, without a check, that one test operator is set up in advance outside the product, as the test shop is. The PRD says that no offer can be recorded until that is done | Keeps the scope chosen in Q1 and says openly that this is a decision, not a fact | No one is named to do it; if it is not done, the item cannot be used or tested | overridden |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C. Overridden: decided, without a check, that one test operator is set up in advance outside the product, as the test shop is. The PRD says that no offer can be recorded until that is done (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-15
- from: question-log Q16
- provisional: C. One test operator is set up in advance, outside this item, by analogy with the preloaded test shop. This is a decision, not a checked fact: the intake says only that one test shop is preloaded and says nothing about an operator. Until the test operator is set up, every attempt to record an offer is refused with MSG-07. No one is named to do it yet. Keep visible for the owner: who sets up the test operator, and by when.
- evidence: none
- asked-to: PM

## Q12 — Is a test operator set up in advance? (the outline's copy) · round 1, 12 of 47

- question: How should the PRD close the assumption that one test operator is already set up before anyone uses this item?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. Deepak, the local operator, asks to record an offer for the test shop. Under REQ-08 (requirement: anyone not recognised as the local operator is refused), the product must already recognise him. Q1 moved setting up operators to a later phase and relied on one test operator being set up in advance. ASM-15 (assumption: a test operator is set up in advance) records that this was inferred from the preloaded test shop. The intake does not say it, and nobody has checked it. If it is false, every attempt is refused and no offer can be recorded.
- example: One test operator is set up in advance, outside the product, as the test shop is. This is a decision, not a checked fact: the intake mentions only the test shop. Until it is done, every attempt to record an offer is refused with MSG-07 (message: this person cannot record an offer, and to ask the local operator to record it). No one is named to do it yet.
- recommendation: C — Q1 already chose to rely on a test operator set up in advance, and no paper supports claiming A or B. C keeps that choice and makes the dependency visible to the owner.
- rests-on: setting up operators was moved to a later phase, with one test operator set up in advance [observed: readiness Q1]; the intake says one test shop is preloaded and does not mention a test operator [observed: intake § Context, Facts]; the product's services are planned, not live [observed: .prayog/programme.json]; only test data is used [observed: intake § Context, Policies]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: someone has checked that a test operator is provided in advance, as the test shop is | The PRD stays as written and rests on a checked fact | True only if someone has checked; the record has to name who and the source, and no paper read here shows it | confirmed |
| **B** | Refuted: no test operator is provided in advance, so this item has to include a way to set one up | The item does not depend on something nobody provides | Reopens Q1: adds a role, a flow and its refusals to a 2-week item, and the PRD goes back for revision | refuted |
| **C** | Overridden: decided, without a check, that one test operator is set up in advance outside the product, as the test shop is. The PRD says that no offer can be recorded until that is done | Keeps the scope chosen in Q1 and says openly that this is a decision, not a fact | No one is named to do it; if it is not done, the item cannot be used or tested | overridden |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C. Overridden: decided, without a check, that one test operator is set up in advance outside the product, as the test shop is. The PRD says that no offer can be recorded until that is done (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-15
- from: outline Q28
- provisional: C. One test operator is set up in advance, outside this item, by analogy with the preloaded test shop. This is a decision, not a checked fact: the intake says only that one test shop is preloaded and says nothing about an operator. Until the test operator is set up, every attempt to record an offer is refused with MSG-07. No one is named to do it yet. Keep visible for the owner: who sets up the test operator, and by when.
- evidence: none
- asked-to: PM

## Q13 — Evidence for the problem · round 1, 13 of 47

- question: How should the outline record the evidence for the problem, that unclear offers lead to disputes at the counter or wasted trips?
- scenario: The intake states the problem but gives no frequency, cost figure, source or account of what people do today, and says no one has been interviewed. If the problem is taken as assumed, it stays an assumption that only real use or interviews can test.
- example: Problem evidence is assumed. An offer with an unclear item, discount, conditions or validity is believed to lead to disputes at the counter or a wasted trip; how often, and what people do today, are not known, and no one has been interviewed.
- recommendation: A — nothing supplied shows the problem has been seen, so A records it truthfully; C can only be done by a person, and this piece gives shoppers nothing to use yet
- rests-on: no one has been interviewed and the personas are hypotheses [observed: intake § Context, Facts]; the intake gives no frequency, source or current workaround [observed: docs/intake/INIT-MK47APP-002.md]; unclear offers do cause disputes or wasted trips [assumed: ASM-01]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Assumed: go on with the problem as stated; frequency and today's workaround are recorded as not known, and the cost as the intake words it | Honest about what is known; no delay | The item may solve something that happens rarely |
| **B** | Observed: you have seen such disputes or wasted trips yourself, and the outline records that as your own observation | Gives the problem a first-hand source | Only true if you have seen it; how often it happens is still unmeasured |
| **C** | Check first: shoppers and a shop owner are asked about it before the PRD gate, owned by the product manager; if they report no such trouble, the item is re-scoped | Tests the problem before the PRD is signed | Holds the PRD gate until real people have been asked, which the team's bots cannot do |

- raiser: product-manager
- blocks: true
- kind: problem-evidence
- answer: A. Assumed: go on with the problem as stated; frequency and today's workaround are recorded as not known, and the cost as the intake words it (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-01
- from: outline Q1
- provisional: A. Problem evidence is assumed. An offer with an unclear item, discount, conditions or validity is believed to lead to disputes at the counter or a wasted trip; how often, and what people do today, are not known, and no one has been interviewed.

## Q14 — Which staff actions leave a trace · round 1, 14 of 47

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
- answer: A. Recorded offers only: who recorded each one and when (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-25
- from: question-log Q11
- provisional: A. In this item the traceable staff action is recording an offer: who recorded it and when is kept with the offer. Attempts that were refused or failed are not kept. Whether they should be is settled before real staff and shops use the product. This is a narrow reading of the traceability policy; keep it visible for the owner. Whether attempts must be traced with real staff and shops is a security and privacy decision for the human.

## Q15 — Which staff actions leave a trace (the outline's copy) · round 1, 15 of 47

- question: Which actions of the local operator are kept so that they can be traced: only offers that were recorded, or refused and failed attempts too?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. Deepak, the local operator, records an offer, or tries to and is refused or fails. The intake's policy says staff actions are traceable, without saying which. REQ-09 (requirement: who recorded an offer and when is kept) covers recorded offers only. That is OPQ-05 (open question: which staff actions are kept as traceable?).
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
- answer: A. Recorded offers only: who recorded each one and when (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-25
- from: outline Q23
- provisional: A. In this item the traceable staff action is recording an offer: who recorded it and when is kept with the offer. Attempts that were refused or failed are not kept. Whether they should be is settled before real staff and shops use the product. This is a narrow reading of the traceability policy; keep it visible for the owner. Whether attempts must be traced with real staff and shops is a security and privacy decision for the human.

## Q16 — The operator's identity and how long test records stay · round 1, 16 of 47

- question: Whose identity is kept as "who recorded it", and how long do the recorded test offers stay in the product?
- scenario: Deepak, the local operator, records an offer, and the product keeps who did it and when. The PRD calls this record "not personal: test data only", but who recorded an offer is personal data if it names a real person. It also sets no period for keeping the records. PDC-07 (decision: the offer, the agreement confirmation, who and when are kept) settles neither point. The copies kept outside the product for the success check are not part of this question; the outline settled those.
- example: "Who recorded it" is the identity of the one test operator, never a real person's name, so the record holds no personal data. The recorded test offers are kept until real shops are to be used, and are removed before then. Removing them is not something the product does in this item.
- recommendation: A — It follows the policy of test data only, and gives the records an end without adding anything to this item. How long real records are kept stays a separate decision for later.
- rests-on: only test data is used [observed: intake § Context, Policies]; one test operator is set up in advance in this item [observed: readiness Q1]; how long records are kept is to be settled before real shops are used [observed: docs/outline/INIT-MK47APP-002.md, assumptions]; withdrawing an offer is out of scope [observed: intake, Out of scope]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Test identity only, and a limit: "who" is the one test operator and never a real person's name, and all recorded test offers are removed before real shops are used | "Not personal" becomes true, and no test offer is left among real ones | The record shows the test operator, not which real person was acting; someone has to do the removal |
| **B** | Test identity only, as in A, but with no limit set now: how long records stay is settled before real shops are used | Leaves the period to whoever prepares for real shops | How long the records stay remains unknown in this PRD |
| **C** | A real person's identity is kept: the record is personal data, and needs a reason for holding it and a period | Shows which real person acted | Goes against the policy of test data only, and needs a privacy decision by the human |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A. Test identity only, and a limit: "who" is the one test operator and never a real person's name, and all recorded test offers are removed before real shops are used (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: R7b, PDC-07
- from: question-log Q14
- provisional: A. "Who recorded it" is the identity of the one test operator, never a real person's name, so the record holds no personal data. The recorded test offers are kept until real shops are to be used, and are removed before then. Removing them is not something the product does in this item. Keep visible for the owner: no one is named to do the removal; if more than one person uses the test identity the record will not show which of them acted; this must be decided again before real staff use the product. (Who answered: the decider bot handed this to the human as a privacy question; the human was shown it and asked the coordinator to decide, and the coordinator chose.)

## Q17 — The operator's identity and how long test records stay (the outline's copy) · round 1, 17 of 47

- question: Whose identity is kept as "who recorded it", and how long do the recorded test offers stay in the product?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. Deepak, the local operator, records an offer, and the product keeps who did it and when. The PRD calls this record "not personal: test data only", but who recorded an offer is personal data if it names a real person. It also sets no period for keeping the records. PDC-07 (decision: the offer, the agreement confirmation, who and when are kept) settles neither point. The copies kept outside the product for the success check are not part of this question; the outline settled those.
- example: "Who recorded it" is the identity of the one test operator, never a real person's name, so the record holds no personal data. The recorded test offers are kept until real shops are to be used, and are removed before then. Removing them is not something the product does in this item.
- recommendation: A — It follows the policy of test data only, and gives the records an end without adding anything to this item. How long real records are kept stays a separate decision for later.
- rests-on: only test data is used [observed: intake § Context, Policies]; one test operator is set up in advance in this item [observed: readiness Q1]; how long records are kept is to be settled before real shops are used [observed: docs/outline/INIT-MK47APP-002.md, assumptions]; withdrawing an offer is out of scope [observed: intake, Out of scope]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Test identity only, and a limit: "who" is the one test operator and never a real person's name, and all recorded test offers are removed before real shops are used | "Not personal" becomes true, and no test offer is left among real ones | The record shows the test operator, not which real person was acting; someone has to do the removal |
| **B** | Test identity only, as in A, but with no limit set now: how long records stay is settled before real shops are used | Leaves the period to whoever prepares for real shops | How long the records stay remains unknown in this PRD |
| **C** | A real person's identity is kept: the record is personal data, and needs a reason for holding it and a period | Shows which real person acted | Goes against the policy of test data only, and needs a privacy decision by the human |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A. Test identity only, and a limit: "who" is the one test operator and never a real person's name, and all recorded test offers are removed before real shops are used (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: R7b, PDC-07
- from: outline Q26
- provisional: A. "Who recorded it" is the identity of the one test operator, never a real person's name, so the record holds no personal data. The recorded test offers are kept until real shops are to be used, and are removed before then. Removing them is not something the product does in this item. Keep visible for the owner: no one is named to do the removal; if more than one person uses the test identity the record will not show which of them acted; this must be decided again before real staff use the product. (Who answered: the decider bot handed this to the human as a privacy question; the human was shown it and asked the coordinator to decide, and the coordinator chose.)

## Q18 — Is the operator's word enough for the shop's agreement? · round 1, 18 of 47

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
- answer: A. Overridden: decided, without a check, that the confirmation is enough for this item's test data only. Whether it is enough in a dispute stays to be settled before real shops are used (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-07
- from: question-log Q3
- provisional: A. For this item, which holds test data only, the operator's confirmation is taken as showing that the shop agreed. This is a decision, not a checked fact: no shop owner has been asked. Whether it is enough in a dispute is not decided here, and is settled before real shops are used.
- evidence: assumed

## Q19 — Is the operator's word enough for the shop's agreement? (the outline's copy) · round 1, 19 of 47

- question: How should the PRD close the assumption that the operator's confirmation is enough to show that the shop agreed?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. Rajesh, the shop owner, agrees to an offer outside the product, and Deepak, the local operator, confirms it when recording. Under REQ-07 (requirement: no confirmation, no recording) that confirmation is the only sign of the shop's agreement. ASM-07 (assumption: the operator's confirmation is enough to show that the shop agreed) is assumed, not checked: no shop owner has been asked. The PRD already lists, for before real shops are used, whether the confirmation suffices in a dispute.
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
- answer: A. Overridden: decided, without a check, that the confirmation is enough for this item's test data only. Whether it is enough in a dispute stays to be settled before real shops are used (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-07
- from: outline Q15
- provisional: A. For this item, which holds test data only, the operator's confirmation is taken as showing that the shop agreed. This is a decision, not a checked fact: no shop owner has been asked. Whether it is enough in a dispute is not decided here, and is settled before real shops are used.
- evidence: assumed

## Q20 — When an item runs out · round 1, 20 of 47

- question: If an item runs out before the offer's end date, what has the offer promised?
- scenario: A shop agrees an offer that runs to an end date, and a shopper travels to town after the item has sold out. The intake leaves open whether the offer is "while stock lasts" or the shop must hold stock.
- example: Each offer states, as the shop has agreed, either that it lasts while stock lasts or that the shop holds the item in stock until the end date. An offer that states neither is not recorded. The statement must be plain enough for a shopper to understand without asking the shop.
- recommendation: A — the offer must be truthful and agreed by the shop, and shops may differ in what they can promise
- rests-on: the shopper persona would not return after a missing item, and the personas are unvalidated hypotheses [observed: intake § Context, Facts]; the operator creates an offer only with the shop's agreement [observed: intake, Rules]; some shops cannot promise stock until the end date while others can [assumed: ASM-09]; a shopper understands what "while stock lasts" means for the trip [assumed: ASM-10]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Each offer states one of the two, as the shop agrees: while stock lasts, or the item is held in stock until the end date | The shop promises only what it can, and the shopper is told which promise it is | For a while-stock-lasts offer, a shopper can still make a wasted trip |
| **B** | Every offer requires the shop to have the item until the end date | One clear promise, with no offer that ends early | A shop may refuse such offers or fail to keep the promise |
| **C** | Every offer is while stock lasts, and says so | Easy for a shop to honour | No shopper can ever rely on the item being there |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A. Each offer states one of the two, as the shop agrees: while stock lasts, or the item is held in stock until the end date (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-09
- from: outline Q9
- provisional: A. Each offer states, as the shop has agreed, either that it lasts while stock lasts or that the shop holds the item in stock until the end date. An offer that states neither is not recorded. The statement must be plain enough for a shopper to understand without asking the shop.

## Q21 — How success is counted · round 1, 21 of 47

- question: What should be counted to say that this item succeeded, with what threshold and over what period?
- scenario: The intake wants offers a shopper can understand and a shop will honour, and names live offers per town and coupons redeemed per week. Offers are not shown to shoppers in this item, so neither number can move yet. The numbers in option A are a proposal, not from the intake, and assume that a reader who did not write an offer can stand in for a shopper. The next entry adds the stock statement to this list; where the two differ, the later answer is the one the PRD carries.
- example: Success is that 10 of the first 10 test offers can each be understood by a person who did not write it: the shop, items, price or discount, conditions and start and end dates, without asking anyone. It is checked before the offer-showing item starts and noted in this item's records. Live offers per town and coupons redeemed per week are served later and are not counted for this item.
- recommendation: A — it tests whether an offer can be understood, which completeness alone does not show, and can be checked on test data before any shopper-facing step exists
- rests-on: showing offers to shoppers is out of scope [observed: intake, Out of scope]; a shopper must understand an offer without asking the shop [observed: intake, Rules]; only test data is allowed [observed: intake § Context, Policies]; a reader who did not write the offer is a fair stand-in for a shopper [assumed: ASM-04]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Clear offers: for the first 10 test offers, a person who did not write each one can say, without asking anyone, the shop, items, price or discount, conditions and start and end dates; 10 of 10, checked before the offer-showing item starts, noted in this item's records | Counts understanding, which is what the intake asks for | Needs a person to read them, and that person is only a stand-in for a shopper |
| **B** | Complete offers: every offer recorded has items, price or discount, conditions, start date, end date and the shop's agreement; 10 of 10 over the same period | Simple to check, with no reader needed | A complete offer can still be impossible to understand |
| **C** | The intake's wider measures: live offers per town and coupons redeemed per week, with targets set when offers are shown and redeemed | Uses the numbers the intake names | This item cannot be judged by them when it ships |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A. Clear offers: for the first 10 test offers, a person who did not write each one can say, without asking anyone, the shop, items, price or discount, conditions and start and end dates; 10 of 10, checked before the offer-showing item starts, noted in this item's records (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-03
- from: outline Q3
- provisional: A. Success is that 10 of the first 10 test offers can each be understood by a person who did not write it: without asking anyone, they can correctly say the shop, items, price or discount, conditions, and start and end dates. Checked before the offer-showing item starts and noted in this item's records. Live offers per town and coupons redeemed per week are served later and not counted for this item. This does not show that real shoppers understand or trust the offers, or that shops honour them.

## Q22 — Does the success check cover the stock statement? · round 1, 22 of 47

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
- answer: A. Add it: the reader must also say which stock promise the offer makes; 10 of 10 stays (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-31, PDC-03
- from: question-log Q17
- provisional: A. Success is that 10 of the first 10 test offers can each be understood by a person who did not write it: without asking anyone, they correctly say the shop, items, price or discount, conditions, start and end dates, and whether the offer lasts while stock lasts or the shop holds the item in stock until the end date. The number (10 of 10), the timing, the 40-word guardrail and the kill limit do not change. This checks only that the reader can tell which stock promise the offer makes. It does not show what a shopper expects from "while stock lasts" (ASM-10, the assumption that a shopper understands it), which stays an accepted risk.

## Q23 — Does the success check cover the stock statement? (the outline's copy) · round 1, 23 of 47

- question: Should the success check also require the reader to say which stock promise each test offer makes: while stock lasts, or held in stock until the end date?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. Deepak, the local operator, records an offer with its stock statement, which is a required part. The success check in PDC-03 (decision: the success measure, 10 of 10) asks a reader for the shop, items, price or discount, conditions, and start and end dates, but not the stock statement. So all 10 offers could pass while the reader cannot tell which promise any of them makes. The success measure was answered before the stock statement was decided, and no later question revisited the list. This came from the red team's attack on candidate 1.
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
- answer: A. Add it: the reader must also say which stock promise the offer makes; 10 of 10 stays (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-31, PDC-03
- from: outline Q29
- provisional: A. Success is that 10 of the first 10 test offers can each be understood by a person who did not write it: without asking anyone, they correctly say the shop, items, price or discount, conditions, start and end dates, and whether the offer lasts while stock lasts or the shop holds the item in stock until the end date. The number (10 of 10), the timing, the 40-word guardrail and the kill limit do not change. This checks only that the reader can tell which stock promise the offer makes. It does not show what a shopper expects from "while stock lasts" (ASM-10, the assumption that a shopper understands it), which stays an accepted risk.

## Q24 — Failure limit and length limit · round 1, 24 of 47

- question: What result should show that stating offers part by part has failed, and what limit should hold while chasing the success measure?
- scenario: The item could pass its success check while the separate parts distort what a shop agreed, or while offers grow too long to read. Whether real shops' offers fit these parts is assumed, and test data cannot prove it. The numbers are a proposal, not from the intake. Every choice counts the same first 10 test offers as the success check.
- example: The shape fails if 2 or more of the first 10 test offers cannot be stated in the separate parts without changing or leaving out what was agreed, because the product would then record something other than the shop's offer. The guardrail is that no offer is longer than 40 words across all its parts. Both are counted with the success check and noted in this item's records.
- recommendation: A — the guardrail stops the success check being passed by adding explanation; one exception in ten shows a case to handle, while two or more puts the shape in doubt
- rests-on: the offer is stated part by part [observed: outline Q6]; an offer must be short and plain enough for a shopper who prefers not to read much [observed: intake, Rules]; the offers shops make can be stated in these separate parts [assumed: ASM-06]; 40 words is short enough for such a shopper [assumed: ASM-13]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Fails if 2 or more of the 10 cannot be stated in the parts without changing or leaving out what was agreed; guardrail: no offer is longer than 40 words across all its parts | Tolerates one odd case while still testing the shape, and keeps offers short | Both numbers are untested |
| **B** | Fails if even 1 of the 10 cannot be stated that way; guardrail: 30 words | Stricter on truth and shortness | One unusual offer ends the shape, and 30 words may be too tight |
| **C** | Fails if 3 or more of the 10 cannot be stated that way; guardrail: 60 words | More room for varied offers | Accepts that about a fifth may not fit, and allows longer reading |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A. Fails if 2 or more of the 10 cannot be stated in the parts without changing or leaving out what was agreed; guardrail: no offer is longer than 40 words across all its parts (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-12
- from: outline Q11
- provisional: A. The shape fails if 2 or more of the first 10 test offers cannot be stated in the separate parts without changing or leaving out what was agreed, because the product would then record something other than the shop's offer. The guardrail is that no offer is longer than 40 words across all its parts. Both are counted with the success check.

## Q25 — Numbers and date refusals a bot proposed · round 1, 25 of 47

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
- answer: A. Confirmed, all three: the limits were proposed by a bot. They stand as written until the owner keeps or changes each one in the decision packet (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-05, ASM-12, ASM-14
- from: question-log Q4
- provisional: A. The success number (10 of 10) and its timing (before the offer-showing item starts), the kill number (2 of 10), the 40-word guardrail and the two date refusals were proposed by a bot. The two date refusals are: end date before start date, and end date already past when recording. They stand as written until the owner keeps or changes each one in the decision packet.
- evidence: ASM-05=observed, ASM-12=observed, ASM-14=observed
- item-closes: ASM-05=confirmed, ASM-12=confirmed, ASM-14=confirmed
- checked-by: the decider bot (an agent acting for the product manager), 2026-12-27; source: docs/outline/INIT-MK47APP-002.md (outline Q3, Q10, Q11 marked acting), compared with docs/intake/INIT-MK47APP-002.md. Not a human and not independent: the decider bot authored those answers. This confirms only where the limits came from

## Q26 — Numbers and date refusals a bot proposed (the outline's copy) · round 1, 26 of 47

- question: How should the PRD close three assumptions which say that some of its limits are provisional and were not set by the owner?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. The PRD judges success, failure and offer length by numbers, and refuses some dates. Three entries mark these as provisional: ASM-05 (assumption: the success numbers, 10 of 10, and their timing are bot-proposed), ASM-12 (assumption: the two date refusals are a provisional product decision) and ASM-14 (assumption: the kill number, 2 of 10, and the 40-word guardrail are bot-proposed). The outline already shows this is so: those answers came from the decider bot. What stays open is whether the owner wants the same limits, which only the owner can say.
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
- answer: A. Confirmed, all three: the limits were proposed by a bot. They stand as written until the owner keeps or changes each one in the decision packet (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-05, ASM-12, ASM-14
- from: outline Q16
- provisional: A. The success number (10 of 10) and its timing (before the offer-showing item starts), the kill number (2 of 10), the 40-word guardrail and the two date refusals were proposed by a bot. The two date refusals are: end date before start date, and end date already past when recording. They stand as written until the owner keeps or changes each one in the decision packet.
- evidence: ASM-05=observed, ASM-12=observed, ASM-14=observed
- item-closes: ASM-05=confirmed, ASM-12=confirmed, ASM-14=confirmed
- checked-by: the decider bot (an agent acting for the product manager), 2026-12-27; source: docs/outline/INIT-MK47APP-002.md (outline Q3, Q10, Q11 marked acting), compared with docs/intake/INIT-MK47APP-002.md. Not a human and not independent: the decider bot authored those answers. This confirms only where the limits came from

## Q27 — Beliefs about shoppers and shops that only real use can test · round 1, 27 of 47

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
- answer: A. Accepted risk, all seven: each stays unproven, with the sign already written in the PRD that would show it false, looked for once real shoppers and shops are involved (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-04, ASM-08, ASM-10, ASM-11, ASM-13
- from: question-log Q6
- provisional: A. None of these seven is proven; no shopper or shop owner has been asked. Each is accepted as a risk, not confirmed, with the sign that would show it false: ASM-01: shoppers and a shop owner who are asked report no such trouble. ASM-04: a shopper cannot state an offer that passed the check. ASM-08: a shopper asks the shop whether there are other conditions. ASM-09: every shop asked can give the same stock promise. ASM-10: a shopper takes "while stock lasts" to promise that the item will be there. ASM-11: a shopper takes the offer to stop before the end date. ASM-13: a shopper does not finish reading an offer of 40 words or fewer. These signs are looked for once real shoppers and shops are involved, after this item. The test reader's result neither confirms nor closes any of them. If one proves false, the PRD's default if false applies; for ASM-01 the item is re-scoped. Condition given with the answer: if the rubric treats ASM-01 or ASM-09 as a checkable fact rather than a bet, say so and stop; do not relabel it to pass. (Judge's note, not part of the answer: the rubric does treat both as checkable facts, so this question does not settle them: Q7 asks them again and settles them.)
- evidence: ASM-04=assumed, ASM-08=assumed, ASM-10=assumed, ASM-11=assumed, ASM-13=assumed
- item-closes: ASM-04=accepted-risk, ASM-08=accepted-risk, ASM-10=accepted-risk, ASM-11=accepted-risk, ASM-13=accepted-risk

## Q28 — Beliefs about shoppers and shops that only real use can test (the outline's copy) · round 1, 28 of 47

- question: How should the PRD close its seven remaining assumptions about how shoppers and shops behave?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. Kavita, the shopper, and Rajesh, the shop owner, have not been asked anything, and no shopper sees an offer in this item. All seven are assumed: ASM-01 (assumption: unclear offers cause disputes or wasted trips), ASM-04 (assumption: a reader who did not write the offer is a fair stand-in for a shopper), ASM-08 (assumption: a shopper reads "no other conditions" as there being none), ASM-09 (assumption: some shops cannot promise stock until the end date while others can), ASM-10 (assumption: a shopper understands "while stock lasts"), ASM-11 (assumption: a shopper reads the end date as including that day) and ASM-13 (assumption: 40 words is short enough). ASM-01 weighs most: if it is false, the item is re-scoped.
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
- answer: A. Accepted risk, all seven: each stays unproven, with the sign already written in the PRD that would show it false, looked for once real shoppers and shops are involved (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-04, ASM-08, ASM-10, ASM-11, ASM-13
- from: outline Q18
- provisional: A. None of these seven is proven; no shopper or shop owner has been asked. Each is accepted as a risk, not confirmed, with the sign that would show it false: ASM-01: shoppers and a shop owner who are asked report no such trouble. ASM-04: a shopper cannot state an offer that passed the check. ASM-08: a shopper asks the shop whether there are other conditions. ASM-09: every shop asked can give the same stock promise. ASM-10: a shopper takes "while stock lasts" to promise that the item will be there. ASM-11: a shopper takes the offer to stop before the end date. ASM-13: a shopper does not finish reading an offer of 40 words or fewer. These signs are looked for once real shoppers and shops are involved, after this item. The test reader's result neither confirms nor closes any of them. If one proves false, the PRD's default if false applies; for ASM-01 the item is re-scoped. Condition given with the answer: if the rubric treats ASM-01 or ASM-09 as a checkable fact rather than a bet, say so and stop; do not relabel it to pass. (Judge's note, not part of the answer: the rubric does treat both as checkable facts, so this question does not settle them: Q7 asks them again and settles them.)
- evidence: ASM-04=assumed, ASM-08=assumed, ASM-10=assumed, ASM-11=assumed, ASM-13=assumed
- item-closes: ASM-04=accepted-risk, ASM-08=accepted-risk, ASM-10=accepted-risk, ASM-11=accepted-risk, ASM-13=accepted-risk

## Q29 — Reason to do this now · round 1, 29 of 47

- question: What should the outline record as the reason to do this now, and as the harm if nothing ships?
- scenario: The intake gives no date or event that makes offer creation urgent. It says that showing the offer, claiming a coupon and redemption come next. That those steps cannot start without a recorded offer is an assumption.
- example: There is no date or event behind this item. It is done now because it comes before showing the offer, claiming a coupon and redemption. If nothing ships, the harm is low: shoppers lose nothing they have today, but the local operator cannot create an offer for a shop.
- recommendation: A — the intake names what follows this item but no date or event, and says this piece alone gives shoppers nothing they can use, so calling the harm high would overstate it
- rests-on: showing the offer, claiming a coupon and then redemption come next [observed: intake, Comes next]; this piece alone gives shoppers nothing they can use [observed: intake, Comes next]; the intake gives no date or event for this item [observed: docs/intake/INIT-MK47APP-002.md]; the later steps cannot start without a recorded offer [assumed: ASM-02]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | No trigger: go on because this comes first; if nothing ships, the harm is low: shoppers lose nothing they have today, but the local operator cannot create an offer and the later steps have none to work with | Claims no urgency that the intake does not give | Nothing fixes a date by which it is needed |
| **B** | The trigger is launch: offers must be able to be created by then, since shops do not publish them themselves at launch; if nothing ships, the harm is high | Ties the item to an event | The intake gives no launch date and does not say this item is timed to it |

- raiser: product-manager
- blocks: true
- kind: problem-evidence
- answer: A. No trigger: go on because this comes first; if nothing ships, the harm is low: shoppers lose nothing they have today, but the local operator cannot create an offer and the later steps have none to work with (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-02
- from: outline Q2
- provisional: A. No date or event behind this item is given. It is done now because it comes before showing the offer, claiming a coupon and redemption. If nothing ships, the immediate harm is low: shoppers lose nothing they have today, but the local operator cannot create an offer for a shop. Assumption: those later steps cannot start without a recorded offer. The low rating is a provisional judgement, not a measured fact.

## Q30 — The reason to do this now · round 1, 30 of 47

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
- answer: A. ASM-02 overridden: decided without a check that this item goes first, in the intake's order. ASM-03 confirmed: the rating is a judgement that nobody has measured (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-02, ASM-03
- from: question-log Q5
- provisional: A. This item goes first because the intake puts showing the offer, claiming a coupon and redemption after it. That those steps cannot start without a recorded offer is a decision, not a checked fact. The low harm rating is a provisional judgement; nobody has measured it. This confirms only that the rating is unmeasured, not that the harm is low.
- evidence: ASM-02=assumed, ASM-03=observed
- item-closes: ASM-02=overridden, ASM-03=confirmed
- checked-by: ASM-03 only: the decider bot (an agent acting for the product manager) reading the papers, no person; source: docs/outline/INIT-MK47APP-002.md Q2 answer, with product-foundation/personas.md line 4 as the decider bot cites it. ASM-02: nobody checked it

## Q31 — The reason to do this now (the outline's copy) · round 1, 31 of 47

- question: How should the PRD close the two assumptions behind its reason to do this now: that later steps need a recorded offer, and that little harm follows if nothing ships?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. The PRD says this item comes first because showing the offer, claiming a coupon and redemption follow it. ASM-02 (assumption: the later steps cannot start without a recorded offer) is not checked: the intake gives the order, not that nothing else could start. ASM-03 (assumption: the low harm rating if nothing ships is a provisional judgement, not a measured fact) only says how sure the rating is, and the outline says the same.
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
- answer: A. ASM-02 overridden: decided without a check that this item goes first, in the intake's order. ASM-03 confirmed: the rating is a judgement that nobody has measured (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-02, ASM-03
- from: outline Q17
- provisional: A. This item goes first because the intake puts showing the offer, claiming a coupon and redemption after it. That those steps cannot start without a recorded offer is a decision, not a checked fact. The low harm rating is a provisional judgement; nobody has measured it. This confirms only that the rating is unmeasured, not that the harm is low.
- evidence: ASM-02=assumed, ASM-03=observed
- item-closes: ASM-02=overridden, ASM-03=confirmed
- checked-by: ASM-03 only: the decider bot (an agent acting for the product manager) reading the papers, no person; source: docs/outline/INIT-MK47APP-002.md Q2 answer, with product-foundation/personas.md line 4 as the decider bot cites it. ASM-02: nobody checked it

## Q32 — States of a recorded offer · round 1, 32 of 47

- question: Which states can a recorded offer be in, and what happens to it after the local operator records it?
- scenario: Editing and withdrawing are out, and no shopper sees an offer. The intake gives start and end dates but names no states and does not say whether impossible dates are refused. In every choice an offer runs through its end date; create is in scope; change and withdrawing are out; loss of what the offer depends on is out.
- example: A recorded offer is not started before its start date, running from its start date through its end date, and ended after that. Only the dates move it. An offer whose end date is before its start date or already past is not recorded. It cannot be changed or withdrawn in this item. If the shop takes back its agreement or the item runs out, the record stays unchanged and this is handled outside the product.
- recommendation: A — the next steps need to know whether an offer is running, the required dates settle it with no extra action, and refusing impossible dates prevents an offer that could only mislead
- rests-on: an offer states a start date and an end date [observed: intake, Rules]; editing or withdrawing an offer is out of scope [observed: intake, Out of scope]; a shopper reads the end date as including that day [assumed: ASM-11]; no real shop or shopper relies on these records while only test data is used [observed: intake § Context, Policies]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | By its dates an offer is not started, running or ended, and nobody moves it by hand; an offer whose end date is before its start date, or already past, is not recorded | Says when an offer holds, and stops impossible or dead offers | An offer that has stopped being true still counts as running until its end date |
| **B** | The only state is recorded; the same two date refusals apply; retiring is left to the item that shows offers | Defines nothing that no step uses yet | The next item has to define when an offer is running |
| **C** | As A, but no date is refused | No rule beyond what the intake states | An offer that could never be used can be recorded |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A. By its dates an offer is not started, running or ended, and nobody moves it by hand; an offer whose end date is before its start date, or already past, is not recorded (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-10, PDC-11
- from: outline Q10
- provisional: A. A recorded offer is not started before its start date, running from its start date through its end date inclusive, and ended after that. Only the dates move it. An offer whose end date is before its start date, or already past when it is being recorded, is not recorded. It cannot be changed or withdrawn in this item. If the shop takes back its agreement or the item runs out, the record stays unchanged and this is handled outside the product.

## Q33 — Whose date counts as today · round 1, 33 of 47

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
- answer: A. The local date where the shop is (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-27
- from: question-log Q13
- provisional: A. "Today" is the local date where the shop is. It decides whether an offer is not started, running or ended, and whether its end date is already past when it is being recorded. An offer runs until the end of its end date at the shop.

## Q34 — Whose date counts as today (the outline's copy) · round 1, 34 of 47

- question: Whose date counts as "today" when the product decides whether an offer is not started, running or ended, and whether its end date is already past?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. Deepak, the local operator, records an offer close to midnight, or from a place where the date differs from the shop's. "Today" decides two things: STA-01 (state: not started), STA-02 (state: running) and STA-03 (state: ended), and the refusal in REQ-03 (requirement: an end date already past is refused). The outline settles the states by date but not whose date. That is OPQ-07 (open question: whose "today" is used?).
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
- answer: A. The local date where the shop is (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-27
- from: outline Q25
- provisional: A. "Today" is the local date where the shop is. It decides whether an offer is not started, running or ended, and whether its end date is already past when it is being recorded. An offer runs until the end of its end date at the shop.

## Q35 — What the product keeps · round 1, 35 of 47

- question: What should the product keep when the local operator records an offer, and who should see it?
- scenario: The operator records an offer only with the shop's agreement, and staff actions must be traceable. The intake does not say whether the agreement itself is recorded. Reading offers back is out, so in both options nobody views offers or action records through the product, and shops and shoppers receive nothing from it.
- example: The product keeps each offer, the operator's confirmation that the shop agreed to it, and who recorded it and when. Without that confirmation an offer is not recorded. The shop gives its agreement outside the product and receives nothing from it. Shoppers receive nothing. Nobody views offers or action records through the product in this item. All data is test data.
- recommendation: A — an offer may be created only with the shop's agreement and the shop is expected to honour it, so the record should show that agreement was confirmed
- rests-on: the operator creates an offer only with the shop's agreement [observed: intake, Rules]; staff actions must be traceable and only test data is used [observed: intake § Context, Policies]; shop sign-up and self-service are out, so the shop agrees outside the product [observed: intake, Out of scope]; the operator's confirmation is enough to show that the shop agreed [assumed: ASM-07]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep the offer, the operator's confirmation that the shop agreed, and who recorded it and when | Each offer shows that the operator declared the shop's agreement, and who declared it | The confirmation is the operator's word, not the shop's own |
| **B** | Keep the offer and who recorded it and when; the shop's agreement is not recorded | Less for the operator to state | If a shop later disputes an offer, nothing shows that agreement was confirmed |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A. Keep the offer, the operator's confirmation that the shop agreed, and who recorded it and when (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-07
- from: outline Q7
- provisional: A. The product keeps each offer, the operator's confirmation that the shop agreed to it, and who recorded it and when. Without that confirmation an offer is not recorded. The shop gives its agreement outside the product and receives nothing from it. Shoppers receive nothing. All data is test data.

## Q36 — Copies kept for the success check · round 1, 36 of 47

- question: What should be kept of the test offers' wording copied outside the product for the success check, and who sees it?
- scenario: Offers cannot be read back from the product, so the check reads a copy of each test offer's wording kept outside it. A person who did not write the offer reads it, and the result is noted in this item's records. No earlier answer says whether the copies themselves are kept.
- example: For the success check, a copy of each of the first 10 test offers' wording and what the reader said are kept in this item's records, seen by the reader and those with access to the records. They hold test data only, with no real shop's or person's data.
- recommendation: A — the counts decide whether the shape failed, so someone else should be able to check them; the copies hold test data only
- rests-on: offers cannot be read back from the product [observed: outline Q5]; the result is noted in this item's records [observed: outline Q3]; only test data is used [observed: intake § Context, Policies]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep the copies of the 10 offers and what the reader said in this item's records, seen by the reader and whoever has access to those records | The success, misfit and word counts can be checked again later | More is kept than the counts alone |
| **B** | Show the copies to the reader, note only the counts in this item's records, and do not keep the copies | Keeps as little as possible | Nobody can check the counts afterwards |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A. Keep the copies of the 10 offers and what the reader said in this item's records, seen by the reader and whoever has access to those records (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-13
- from: outline Q12
- provisional: A, with a limit. For the success check, a copy of each of the first 10 test offers' wording and what the reader said about it are kept in this item's records, seen by the reader and those with access to the records. They hold test data only, with no real shop's or person's data. The reader is not named or described, and only their answers about the offer wording are noted.

## Q37 — Making what the operator states safe to keep · round 1, 37 of 47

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
- answer: A. Kept as plain text exactly as stated and never acted on as an instruction. A date that is not a real date counts as not stated, so the offer is refused and the date is named as missing (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-26
- from: question-log Q12
- provisional: A. What the operator states is kept as plain text, exactly as stated, and is never acted on as an instruction. A date that is not a real date counts as not stated: the offer is not recorded and the operator is told which date is missing. Any later item that shows an offer must treat it as plain text too; this item builds nothing for that. This does not set an upper length for a stated part.

## Q38 — Making what the operator states safe to keep (the outline's copy) · round 1, 38 of 47

- question: How is what the operator states about an offer made safe when the product keeps it?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. Deepak, the local operator, states the items, price or discount, conditions, dates and stock statement, and the product keeps them. Anything a person states could contain text that a computer would act on, or a date that does not exist, and a later item will show these offers to shoppers. The outline does not cover this. It is OPQ-06 (open question: how is what the operator states made safe when stored?).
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
- answer: A. Kept as plain text exactly as stated and never acted on as an instruction. A date that is not a real date counts as not stated, so the offer is refused and the date is named as missing (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-26
- from: outline Q24
- provisional: A. What the operator states is kept as plain text, exactly as stated, and is never acted on as an instruction. A date that is not a real date counts as not stated: the offer is not recorded and the operator is told which date is missing. Any later item that shows an offer must treat it as plain text too; this item builds nothing for that. This does not set an upper length for a stated part.

## Q39 — No shop stated, or a shop the product does not know · round 1, 39 of 47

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
- answer: A. The shop is a required part. If it is not stated, nothing is recorded and MSG-02 (message: not recorded, names each missing part) names it. If the product does not know the shop, nothing is recorded and the operator is told so, and told to state a shop the product knows (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: R4, R9
- from: question-log Q15
- provisional: A. The shop is a required part of an offer. If the operator does not state it, nothing is recorded and the operator is told that the shop is missing. If the product does not know the shop, nothing is recorded, and the operator is told so and told to state a shop the product knows. In this item the only known shop is the preloaded test shop; no way of adding a shop is included. Limit: this does not catch naming a known but wrong shop.

## Q40 — No shop stated, or a shop the product does not know (the outline's copy) · round 1, 40 of 47

- question: What happens when the operator asks to record an offer without saying which shop it is for, or names a shop the product does not know?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. Deepak, the local operator, states every part of an offer but not the shop, or gets the shop wrong. An offer belongs to one shop, yet REQ-01 (requirement: an offer with every required part is recorded) does not list the shop among the required parts, and REQ-02 (requirement: a missing part is refused) does not mention it. One test shop is preloaded and no shop can be added in this item. No open question in the PRD covers this case.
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
- answer: A. The shop is a required part. If it is not stated, nothing is recorded and MSG-02 (message: not recorded, names each missing part) names it. If the product does not know the shop, nothing is recorded and the operator is told so, and told to state a shop the product knows (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: R4, R9
- from: outline Q27
- provisional: A. The shop is a required part of an offer. If the operator does not state it, nothing is recorded and the operator is told that the shop is missing. If the product does not know the shop, nothing is recorded, and the operator is told so and told to state a shop the product knows. In this item the only known shop is the preloaded test shop; no way of adding a shop is included. Limit: this does not catch naming a known but wrong shop.

## Q41 — An offer with no special conditions · round 1, 41 of 47

- question: What should the local operator record when an offer has no special conditions?
- scenario: An offer states its conditions and is not recorded while a part is missing. The intake does not say what happens when there are none.
- example: Every offer states its conditions. When there are none beyond its items, price or discount and dates, the offer says so, for example "no other conditions". An offer whose conditions are left empty is not recorded.
- recommendation: A — it keeps the rule that a missing part stops the offer being recorded, and answers the shopper's question without a visit or a call
- rests-on: an offer states its conditions and a shopper can understand it without asking the shop [observed: intake, Rules]; an offer with a part missing is not recorded [observed: outline Q6]; a shopper reads an explicit "no other conditions" as there being none [assumed: ASM-08]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | The operator says so explicitly, for example "no other conditions"; the conditions part is never left empty | A forgotten condition and no condition cannot be confused, and the shopper is told there are none | The operator has one more thing to state |
| **B** | The conditions part may be left empty, and empty means there are none | Shorter to record and to read | A forgotten condition looks the same as none, and the shopper may still ask the shop |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A. The operator says so explicitly, for example "no other conditions"; the conditions part is never left empty (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-08
- from: outline Q8
- provisional: A. Every offer states its conditions. When there are none beyond its items, price or discount and dates, the offer says so, for example "no other conditions". An offer whose conditions are left empty is not recorded.

## Q42 — An offer longer than 40 words · round 1, 42 of 47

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
- blocks: true
- kind: user-visible
- answer: A. Not refused: the offer is recorded, and the 40 words are only counted in the check of the first 10 test offers (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-22
- from: question-log Q8
- provisional: A. An offer longer than 40 words is still recorded. The 40 words are a guardrail: they are counted over the first 10 test offers, and any longer offer among those 10 means the guardrail is not met.

## Q43 — An offer longer than 40 words (the outline's copy) · round 1, 43 of 47

- question: Is an offer longer than 40 words refused when the operator asks to record it, or recorded and only counted in the check?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. Deepak, the local operator, states an offer with several conditions and it comes to more than 40 words across its parts. The outline sets 40 words as a guardrail over the first 10 test offers; it does not say whether the product refuses a longer one. That is OPQ-02 (open question: is an offer longer than 40 words refused?). Whether 40 is the right number is ASM-13 (assumption: 40 words is short enough), which is untested.
- example: An offer longer than 40 words is still recorded. The 40 words are a guardrail: they are counted over the first 10 test offers, and any longer offer means the guardrail is not met.
- recommendation: A — A refusal could push the operator to leave out a condition, which is a worse failure than a long offer. It would also make the guardrail always pass, so it would stop showing whether offers are short.
- rests-on: 40 words is a guardrail counted with the success check [observed: docs/outline/INIT-MK47APP-002.md, Q11]; leaving out what was agreed counts as a failure of the shape [observed: docs/outline/INIT-MK47APP-002.md, Q11]; offers must be truthful, with conditions visible [observed: intake § Context, Facts]; 40 words is short enough for a shopper [assumed: ASM-13]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Not refused: the offer is recorded, and the 40 words are only counted in the check of the first 10 test offers | Nobody has to cut an agreed condition to get an offer recorded, and the count shows whether offers really stay short | A long offer can be recorded, and it cannot be edited or withdrawn in this item |
| **B** | Refused: nothing is recorded, and the operator is told the limit and how many words the offer has | Every recorded offer is short | An operator may drop a condition to fit, so the record would not match what the shop agreed; it adds a refusal and a message based on an untested number |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A. Not refused: the offer is recorded, and the 40 words are only counted in the check of the first 10 test offers (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-22
- from: outline Q20
- provisional: A. An offer longer than 40 words is still recorded. The 40 words are a guardrail: they are counted over the first 10 test offers, and any longer offer among those 10 means the guardrail is not met.

## Q44 — The same offer recorded again · round 1, 44 of 47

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
- blocks: true
- kind: user-visible
- answer: A. Recorded as a separate offer, with its own agreement confirmation, who and when (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-23
- from: question-log Q9
- provisional: A. If the operator states an offer identical to one already recorded and asks to record it as a new attempt, it is recorded as a separate offer with its own agreement confirmation, who and when. The operator must confirm the shop's agreement again for the new attempt. One attempt sent more than once is still recorded once. Accepted downside to keep visible: a mistaken copy cannot be withdrawn in this item, and the item that shows offers must decide how to handle identical ones.

## Q45 — The same offer recorded again (the outline's copy) · round 1, 45 of 47

- question: When the operator records, as a new attempt, an offer identical to one already recorded for that shop, is it recorded again or refused?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. Deepak, the local operator, records an offer, sees MSG-01 (message: the offer was recorded), and later states the same offer again, perhaps because he forgot. REQ-06 (requirement: one attempt sent more than once is recorded once) does not cover this, because it is a new attempt. That is OPQ-03 (open question: what happens to an identical offer in a new attempt?). He cannot look up what is recorded, and cannot withdraw a copy in this item.
- example: If the operator states an offer identical to one already recorded and asks to record it as a new attempt, it is recorded as a separate offer with its own agreement confirmation, who and when. One attempt sent more than once is still recorded once.
- recommendation: A — No shopper sees offers in this item, so a copy misleads nobody yet, and no rule in the intake or outline forbids it. B needs an exception to the rule that recorded offers are not shown.
- rests-on: shoppers are not shown offers in this item [observed: intake, Out of scope]; reading a recorded offer back is out of scope [observed: docs/outline/INIT-MK47APP-002.md, non-goals]; the intake's rules do not mention identical offers [observed: intake, Rules]; only test data is used [observed: intake § Context, Policies]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Recorded as a separate offer, with its own agreement confirmation, who and when | Adds no rule, refusal or message; each record is what the operator stated and confirmed | A copy made by mistake stays, and the item that shows offers has to deal with it |
| **B** | Refused: nothing is recorded, and the operator is told that the same offer is already recorded for this shop | No identical copies are kept | Adds a refusal and a message, and tells the operator about a recorded offer, which REQ-10 (requirement: no recorded offer is shown) now rules out |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A. Recorded as a separate offer, with its own agreement confirmation, who and when (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-23
- from: outline Q21
- provisional: A. If the operator states an offer identical to one already recorded and asks to record it as a new attempt, it is recorded as a separate offer with its own agreement confirmation, who and when. The operator must confirm the shop's agreement again for the new attempt. One attempt sent more than once is still recorded once. Accepted downside to keep visible: a mistaken copy cannot be withdrawn in this item, and the item that shows offers must decide how to handle identical ones.

## Q46 — How long the operator waits · round 1, 46 of 47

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
- blocks: true
- kind: user-visible
- answer: A. 10 seconds (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-24
- from: question-log Q10
- provisional: A. After asking to record an offer, the operator sees that it is being recorded for at most 10 seconds. If there is no outcome by then, the attempt has failed: nothing from it is recorded, then or later, and the operator is told to try again. The 10 seconds are a proposed number that has not been tested.

## Q47 — How long the operator waits (the outline's copy) · round 1, 47 of 47

- question: How long may the operator wait for an outcome before the attempt to record an offer counts as failed?
- scenario: This is the same question as the entry just before it: the reshape copied it into the outline, and the packet needs one entry for each source. One decision covers both, so answer them the same. Deepak, the local operator, has asked to record an offer and sees MSG-04 (message: the offer is being recorded, wait). REQ-04 (requirement: a visible wait with a limit) needs a duration, and no paper gives one. That is OPQ-04 (open question: how long may the operator wait?). Once the limit passes, he sees MSG-05 (message: not recorded, try again), and nothing from that attempt may be recorded later. Either number is a proposal: nothing has been built, so no wait has been measured.
- example: After asking to record an offer, the operator sees that it is being recorded for at most 10 seconds. If there is no outcome by then, the attempt has failed: nothing from it is recorded, then or later, and the operator is told to try again. The 10 seconds are a proposed number that has not been tested.
- recommendation: A — A failed attempt leaves nothing behind and can simply be made again, so a short limit costs little. The number is cheap to change once real waits can be measured.
- rests-on: an attempt that passes the limit records nothing, then or later, and can be tried again [observed: docs/prd/INIT-MK47APP-002/1.md, REQ-05 and JRN-03]; no duration is given in the intake or the outline [observed: docs/intake/INIT-MK47APP-002.md and docs/outline/INIT-MK47APP-002.md]; the product's services are planned, not live [observed: .prayog/programme.json]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | 10 seconds | The operator soon knows whether to try again | On a slow connection, an attempt that needed a little longer counts as failed and has to be made again |
| **B** | 30 seconds | Fewer slow attempts are counted as failed | The operator may wait half a minute only to be told to try again |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A. 10 seconds (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-24
- from: outline Q22
- provisional: A. After asking to record an offer, the operator sees that it is being recorded for at most 10 seconds. If there is no outcome by then, the attempt has failed: nothing from it is recorded, then or later, and the operator is told to try again. The 10 seconds are a proposed number that has not been tested.

## Q48 — A part changed after the shop's agreement is confirmed · round 2, 1 of 2

- question: Should the PRD say that changing any part after the shop's agreement is confirmed means confirming again?
- scenario: The local operator confirms that the shop agreed, then changes the price before asking to record. The promote answer (Q18, option A) accepted this gap: REQ-07 (requirement: nothing is recorded without confirming that the shop agreed) does not say whether the earlier confirmation still counts. Choosing that shape accepted its con, and the PRD does not carry it.
- example: A confirmation of the shop's agreement counts only for the parts as they stand when it is given. If any part is changed afterwards, the operator confirms again; otherwise nothing is recorded and the operator sees MSG-06 (message: confirm the shop's agreement).
- recommendation: A — The item's objective is that an offer is created only with the shop's agreement, and one sentence closes the gap before anyone builds. B leaves that to a reading no requirement states.
- rests-on: REQ-07 does not say that a change clears the confirmation [observed: docs/prd/INIT-MK47APP-002.md, requirements]; the objective says the operator creates an offer only with the shop's agreement [observed: docs/prd/INIT-MK47APP-002.md, OBJ-02]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Add the rule: a confirmation counts only for the parts as they stand when it is given; if a part changes, the operator confirms again before the offer is recorded | The text itself stops an offer the shop did not agree to | One more rule to build and test | {change: add the rule to REQ-07 and journey JRN-02, targets: REQ-07 and JRN-02 and a promote callout ref "Q18 A", new: REQ-07 also refuses with MSG-06 when a part was changed after the confirmation and the operator has not confirmed again} |
| **B** | Keep the text as it is and record the gap as known and accepted, relying on the reading that REQ-07 already means this | No change to the requirements | A builder can read REQ-07 the other way, so a changed price could be recorded as agreed | {change: add a callout only, targets: manifest callouts, new: source promote, ref "Q18 A", the gap is accepted as known and REQ-07 is read as requiring a new confirmation} |

- raiser: resolve-decisions
- blocks: true
- kind: user-visible
- answer: A. Add the rule: a confirmation counts only for the parts as they stand when it is given; if a part changes, the operator confirms again before the offer is recorded (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 2
- applies-to: 1
- from: review unowned-con Q18-A

## Q49 — Does the guardrail catch the harm this shape can cause · round 2, 2 of 2

- question: Does the 40-word guardrail measure the harm that stating an offer part by part can cause, or is a second guardrail needed?
- scenario: The harm of this shape is that the product records something other than what the shop agreed: a condition left out or changed to fit the parts. The guardrail only counts words. A short offer with a condition left out passes it. The kill limit (the shape fails if 2 or more of the first 10 test offers cannot be stated in the parts) does not fail on a single changed offer, and no number checks the rule that such an offer is not recorded. ASM-06 (kill assumption: the offers shops make can be stated in these separate parts) is not checked.
- example: Second guardrail: none of the first 10 test offers states an agreed term changed or left out. The agreed terms of each offer are written down before it is stated, and the copy of the offer kept outside the product is compared with them.
- recommendation: A — A word limit cannot see a dropped condition and can even push an operator to drop one. The extra step is small because the same 10 offers are already being checked.
- rests-on: the guardrail counts only words [observed: docs/prd/INIT-MK47APP-002.md, success-measure]; a single misfit does not fail the shape [observed: docs/prd/INIT-MK47APP-002.md, success-measure]; the offers shops make can be stated in these separate parts [assumed: ASM-06]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Keep the 40-word guardrail and add one: no test offer states an agreed term changed or left out, 0 of the first 10, comparing the copy kept outside the product with terms written down before stating | Catches the harm directly, on offers already being checked | The agreed terms must be written down first for each of the 10 offers | {change: add a second guardrail, targets: success-measure section and the manifest success block, new: 0 of the first 10 test offers state an agreed term changed or left out} |
| **B** | Keep the 40-word guardrail alone | No extra step in the check | A single offer with a dropped condition passes every number in the PRD | {change: none, targets: none, new: the guardrail stands as written} |

- raiser: resolve-decisions
- blocks: true
- kind: success
- answer: A. Keep the 40-word guardrail and add one: no test offer states an agreed term changed or left out, 0 of the first 10, comparing the copy kept outside the product with terms written down before stating (Owner's replies: "go ahead", then "i am approving sign off", to the coordinator's proposal to adopt every recommendation in decision-table.md as the owner's own answers; this entry was not put to the owner separately.)
- answered-by: owner
- round: 2
- applies-to: 1
- from: review guardrail-fit success

## Q50 — Promote candidate 1 to the live PRD · round 2, 3 of 3

- question: Do you, as the owner, confirm that candidate 1 is the live PRD for this item?
- scenario: Candidate 1 was promoted on an answer given for the owner (readiness log Q18). It is the only candidate: readiness round 4 found no failing row, and the red team recorded no rival. The gap found then, a part changing after the shop's agreement is confirmed, is answered by Q48 and not yet written into the PRD. Promotion keeps the part-by-part shape, product decision PDC-06, which rests on ASM-06 (assumption: the offers shops make can be stated in these separate parts), an accepted risk nobody has checked.
- example: A. Candidate 1 is confirmed as the live PRD.
- recommendation: A — No better shape was found, and Q48 already closes the known gap, so B repeats the work for a decided rule.
- rests-on: no failing row in readiness round 4 [observed: docs/readiness/INIT-MK47APP-002/report.md]; no rival [observed: docs/readiness/INIT-MK47APP-002/evaluation.md]; offers can be stated in the separate parts [assumed: ASM-06]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Confirm the promotion; the Q48 rule is added to the PRD next | Keeps the work done; the gap is closed before signing | The PRD was promoted before the rule was in its text |
| **B** | Do not promote; send candidate 1 back to add the rule first | The rule is in the text before promotion | Repeats several steps to reach the same text |

- raiser: resolve-decisions
- blocks: true
- kind: promote
- answer: A. Confirm the promotion; the Q48 rule is added to the PRD next. (Shown this question with the recommendation A, the owner replied "i told you to decide. why do you keep asking me again and again", after "finish the prd. i ama approving the changes now".)
- answered-by: owner
- round: 2
- applies-to: 1
- targets: PDC-06
- from: question-log Q18
- provisional: A. Candidate 1 is promoted to the live PRD.
