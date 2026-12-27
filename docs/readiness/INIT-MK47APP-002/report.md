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
on-behalf-of: kmanoj845
contributors: none
model: claude-opus-5-6
---

# Readiness — INIT-MK47APP-002, candidate 1, round 1

## impact

Handover **no**. Next step: **revise** candidate 1. Three rows fail (R6, R8, V4), and the answer to Q1 changes the scope record.

## grounding

Catalogue only; nothing here is mapped to code.

- `mk47app-console` ("Operator and admin web console") and `mk47app-api` (the backend) might care about CAP-01 to CAP-03. The impact map decides.
- The catalogue does not name offer records among the backend's subjects.
- No live PRD exists, and no other candidate is in flight.

## questions

15 questions were asked and answered, all `acting`; the owner answered none. The log is `questions.md`. The revise folds every answer:

| Question | Answer | What it touches |
|---|---|---|
| Q1 | Operator set-up is **later**; one test operator is set up in advance; others see MSG-07 | OPQ-01; add an assumption (`raised_by: readiness Q1`): the test operator being set up in advance is inferred, not in the intake |
| Q2 | ASM-06 (kill) accepted risk: 2 of the first 10 test offers, and again on the first 10 real shops' offers in a later item | ASM-06; callout |
| Q3 | The operator's confirmation is enough for test data only; not decided for a dispute | ASM-07 overridden |
| Q4 | The limits were proposed by a bot and stand until the owner keeps or changes each | ASM-05, ASM-12, ASM-14 confirmed (origin only) |
| Q5 | This item goes first by decision; the low harm rating is unmeasured | ASM-02 overridden; ASM-03 confirmed |
| Q6 | Five beliefs accepted as risks, each with its sign | ASM-04, ASM-08, ASM-10, ASM-11, ASM-13; callouts |
| Q7 | Go on without checking the problem or the stock promises | ASM-01, ASM-09 overridden; correct their kind to fact |
| Q8 | An offer over 40 words is recorded; the words are only counted | OPQ-02 |
| Q9 | An identical offer in a new attempt is a separate offer; agreement confirmed again | OPQ-03; REQ-06's reason in negative-paths needs to fit this |
| Q10 | The wait is at most 10 seconds, proposed and untested | OPQ-04, REQ-04, REQ-05 |
| Q11 | Only recorded offers are traced | OPQ-05 |
| Q12 | Kept as plain text, never acted on; an unreal date counts as not stated; no upper length is set | OPQ-06, REQ-02 |
| Q13 | Today is the local date where the shop is | OPQ-07, STA-01 to STA-03, REQ-03 |
| Q14 | Test operator identity only; test offers removed before real shops, not by the product | PDC-07, data flows |
| Q15 | The shop is a required part; an unknown shop is refused with a message | REQ-01, REQ-02, MSG-02 |

**For the owner**

- ASM-06, the kill assumption, is a risk accepted by a bot.
- ASM-01 is the whole reason for the item. ASM-01 and ASM-09 were closed without asking anyone. The owner is to see each one separately and accept or change it before the PRD is signed.
- Q4 confirms only that a bot proposed the limits. The bot that checked this also wrote those answers.
- Q9: a mistaken copy cannot be withdrawn in this item, and the item that shows offers must decide how to handle identical ones.
- Q11 reads the traceability policy narrowly. Whether refused and failed attempts must be traced with real staff and shops is a security and privacy decision for the human.
- Q14: no one is named to remove the test offers. If several people use the test identity, the record does not show which of them acted. Decide again before real staff use the product.
- Q15 does not catch naming a known but wrong shop.

These answers go to the owner in the decision packet, which is written at handover or at the loop's cap.

## eval

`prayog lint prd` on the candidate: clean. A row whose gap an answer settles is scored with the answer as settled, and its quote names the question.

| Row | Verdict | Id and quote |
|---|---|---|
| R1 | PASS | job: "record offers that a shopper can understand and trust enough to visit the shop"; ASM-01/PDC-01: "status **assumed**"; PDC-04: "2 weeks in total"; why-now: "it comes before showing the offer, claiming a coupon and redemption"; carried from the outline |
| R2 | PASS | CAP-01 has REQ-01 to REQ-06, CAP-02 has REQ-07, CAP-03 has REQ-08 to REQ-10; REQ-07 cites CAP-02 |
| R3 | PASS | REQ-07: "Nothing is recorded; the operator sees MSG-06" (evidence: a test) |
| R4 | PASS | REQ-04: "for no longer than the bound in OPQ-04", settled as 10 seconds by Q10; REQ-02 omits the shop, settled by Q15 |
| R5 | PASS | REQ-08: "A person who is not recognised as the local operator"; how one is recognised is settled by Q1: one test operator is set up in advance |
| R6 | FAIL | CTR-01: provider "offer record keeping", consumer "the local operator's recording of an offer": both are activities, not services or external systems, and the section does not say "no new boundary" with why |
| R7 | PASS | nfr: all eight areas are specified or N/A with why; REQ-08 for security; "N/A: there is no earlier offer record" |
| R7a | PASS | nfr Security, OPQ-06: "Every part the operator states is untrusted input that is stored"; the handling is settled by Q12 |
| R7b | PASS | PDC-07 flow: "who recorded it and when", "no period set in this item"; test identity and removal before real shops are settled by Q14; PDC-13 flow is carried from the outline |
| R8 | FAIL | ASM-01 and ASM-09 are kind "bet", confirm by "PM, release", but their own signs are answers people can give now: "shoppers and a shop owner who are asked report no such trouble", "every shop asked can give the same stock promise". Both are facts; Q7 closed them as overridden |
| R9 | PASS | OPQ-01 to OPQ-07 each have an owner, options, a default and "required by"; Q1 and Q8 to Q13 answer them; the missing guess-point, the shop, is settled by Q15 |
| R10 | PASS | non-goals: "editing or withdrawing an offer / offers are not yet shown to shoppers"; "Adjacent live PRDs: none" (PDC-05) |
| R11 | PASS | REQ-01: "The offer is recorded for that shop with the parts as stated"; no control, layout, storage or framework is named |
| R12 | PASS | actors: shop owner "Receives nothing from the product"; test reader "reads a copy of it outside the product"; REQ-10 covers viewing; CAP-03 covers staff |
| R13 | PASS | CAP-01 to CAP-03: the catalogue has an "Operator and admin web console" and a backend; the PRD leaves the choice to the impact map (seams) |
| R14 | PASS | CAP-01 lists JRN-01, JRN-02, JRN-03; JRN-01 has four numbered steps and ends "they see MSG-01" |
| R15 | PASS | success-measure, PDC-03: "10 of the first 10 test offers can each be understood by a person who did not write it"; PDC-12: "2 or more of the first 10 test offers", "longer than 40 words"; carried |
| R16 | PASS | MSG-02: "names each missing part, and says to state it as the shop agreed"; MSG-04 covers the wait; the unknown shop case is settled by Q15 |
| R17 | PASS | STA-02: "today is from the start date through the end date inclusive"; lifecycle stages carried (PDC-11); whose today is settled by Q13 |
| R18 | PASS | CAP-01 to CAP-03 serve SCP-01 to SCP-03; discovered: "setting up who is a local operator", decided as later by Q1 |

| Row | Verdict | Severity | Id and quote |
|---|---|---|---|
| V1 | PASS | none | REQ-03: "Nothing is recorded; the operator sees MSG-03": a requirement, not a design; the MSG rows are wording rules |
| V2 | PASS | none | non-goals, PDC-05: "Adjacent live PRDs: none. There is no live PRD"; docs/prd/ holds only this item's candidate |
| V3 | PASS | none | REQ-01: "acceptable dates" is bounded by REQ-03; REQ-05: "only some of the offer" names a partial record; no unexplained hit |
| V4 | FAIL | critical | REQ-01: "in one of STA-01, STA-02 or STA-03 by its dates" and JRN-01 step 4: "recorded as STA-01, STA-02 or STA-03", but REQ-03 refuses an end date "already past when the offer is being recorded", so no offer can be recorded as STA-03 (ended) |
| V5 | PASS | none | REQ-04 cites OPQ-04 and REQ-05, both defined; prayog lint prd is clean |
| H1 | PASS | none | data_flows basis "not-personal" agrees with PDC-07 once Q14 is folded; success.counted_by "actor" agrees with "a person who did not write it"; every item below holds |

Material FAILs: **2** (R6, R8). Critical: **1** (V4). Handover: **no**.

**Recommendation: revise candidate 1**

1. Q1 is a root answer (scope-change): operator set-up moves to later and is not yet a decision in the candidate.
2. R6 fails: CTR-01 names activities as provider and consumer.
3. R8 fails: ASM-01 and ASM-09 are labelled bets but are facts someone can check now.
4. V4 fails (critical): REQ-01 and JRN-01 allow recording an offer as ended, which REQ-03 refuses.

**Also seen, not a failing row:** the manifest gives JRN-03 as the journey of REQ-06 (one attempt sent twice), but JRN-03 shows a new attempt after a failure. No journey shows the repeat.

## manifest

```json
{
 "id": "INIT-MK47APP-002",
 "stage": "candidate-1",
 "round": 1,
 "history": [],
 "escalation": null,
 "read": [
  "brief",
  "docs/prd/INIT-MK47APP-002/1.md",
  "docs/outline/INIT-MK47APP-002.md",
  "docs/readiness/INIT-MK47APP-002/questions.md",
  ".prayog/service-catalog-mk47app.yaml",
  ".prayog/programme.json",
  ".claude/skills/run-readiness/SKILL.md",
  ".claude/skills/run-readiness/references/checks.md",
  "prayog-skills/skills/write-prd/references/prd-schema.md",
  "prayog-skills/delivery-contract.yaml",
  "prayog-skills/references/question-message.md",
  "prayog-skills/references/next-step.md",
  "prayog-skills/references/assumptions.md",
  "prayog-skills/references/sources.md",
  "prayog-skills/references/prompt-architecture.md",
  "prayog-skills/references/escalation.md",
  "prayog-skills/references/decision-packet.md",
  "prayog-skills/references/manifest-core.md",
  "prayog-skills/references/ids.md",
  "prayog-skills/references/stop.md",
  "prayog-skills/references/objective.md"
 ],
 "sources": [
  {
   "artifact": "prd-candidate",
   "repo": "mk47app/mk47app-meta",
   "path": "docs/prd/INIT-MK47APP-002/1.md",
   "commit": "3dc570f8d2cc56eefbc9bcf51808cc9fb5574b42",
   "status": "unsigned"
  },
  {
   "artifact": "outline",
   "repo": "mk47app/mk47app-meta",
   "path": "docs/outline/INIT-MK47APP-002.md",
   "commit": "3dc570f8d2cc56eefbc9bcf51808cc9fb5574b42",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd-candidate",
   "what": "the candidate is on the lane branch, not the integration branch",
   "effect": "this judges an unsigned draft"
  },
  {
   "source": "outline",
   "what": "the outline is on the lane branch, not the integration branch, and its questions were answered by someone acting for the owner",
   "effect": "the owner may change what the candidate carries"
  }
 ],
 "candidates": [
  {
   "n": 1,
   "handover": "no",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"record offers that a shopper can understand and trust enough to visit the shop\"; ASM-01/PDC-01: \"status **assumed**\"; PDC-04: \"2 weeks in total\"; why-now: \"it comes before showing the offer, claiming a coupon and redemption\"; carried from the outline"
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-01 has REQ-01 to REQ-06, CAP-02 has REQ-07, CAP-03 has REQ-08 to REQ-10; REQ-07 cites CAP-02"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-07: \"Nothing is recorded; the operator sees MSG-06\" (evidence: a test)"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "REQ-04: \"for no longer than the bound in OPQ-04\", settled as 10 seconds by Q10; REQ-02 omits the shop, settled by Q15"
    },
    "R5": {
     "verdict": "PASS",
     "quote": "REQ-08: \"A person who is not recognised as the local operator\"; how one is recognised is settled by Q1: one test operator is set up in advance"
    },
    "R6": {
     "verdict": "FAIL",
     "quote": "CTR-01: provider \"offer record keeping\", consumer \"the local operator's recording of an offer\": both are activities, not services or external systems, and the section does not say \"no new boundary\" with why",
     "material": true
    },
    "R7": {
     "verdict": "PASS",
     "quote": "nfr: all eight areas are specified or N/A with why; REQ-08 for security; \"N/A: there is no earlier offer record\"",
     "material": false
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "nfr Security, OPQ-06: \"Every part the operator states is untrusted input that is stored\"; the handling is settled by Q12"
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "PDC-07 flow: \"who recorded it and when\", \"no period set in this item\"; test identity and removal before real shops are settled by Q14; PDC-13 flow is carried from the outline"
    },
    "R8": {
     "verdict": "FAIL",
     "quote": "ASM-01 and ASM-09 are kind \"bet\", confirm by \"PM, release\", but their own signs are answers people can give now: \"shoppers and a shop owner who are asked report no such trouble\", \"every shop asked can give the same stock promise\". Both are facts; Q7 closed them as overridden",
     "material": true
    },
    "R9": {
     "verdict": "PASS",
     "quote": "OPQ-01 to OPQ-07 each have an owner, options, a default and \"required by\"; Q1 and Q8 to Q13 answer them; the missing guess-point, the shop, is settled by Q15"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals: \"editing or withdrawing an offer | offers are not yet shown to shoppers\"; \"Adjacent live PRDs: none\" (PDC-05)"
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-01: \"The offer is recorded for that shop with the parts as stated\"; no control, layout, storage or framework is named"
    },
    "R12": {
     "verdict": "PASS",
     "quote": "actors: shop owner \"Receives nothing from the product\"; test reader \"reads a copy of it outside the product\"; REQ-10 covers viewing; CAP-03 covers staff"
    },
    "R13": {
     "verdict": "PASS",
     "quote": "CAP-01 to CAP-03: the catalogue has an \"Operator and admin web console\" and a backend; the PRD leaves the choice to the impact map (seams)"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "CAP-01 lists JRN-01, JRN-02, JRN-03; JRN-01 has four numbered steps and ends \"they see MSG-01\""
    },
    "R15": {
     "verdict": "PASS",
     "quote": "success-measure, PDC-03: \"10 of the first 10 test offers can each be understood by a person who did not write it\"; PDC-12: \"2 or more of the first 10 test offers\", \"longer than 40 words\"; carried"
    },
    "R16": {
     "verdict": "PASS",
     "quote": "MSG-02: \"names each missing part, and says to state it as the shop agreed\"; MSG-04 covers the wait; the unknown shop case is settled by Q15"
    },
    "R17": {
     "verdict": "PASS",
     "quote": "STA-02: \"today is from the start date through the end date inclusive\"; lifecycle stages carried (PDC-11); whose today is settled by Q13"
    },
    "R18": {
     "verdict": "PASS",
     "quote": "CAP-01 to CAP-03 serve SCP-01 to SCP-03; discovered: \"setting up who is a local operator\", decided as later by Q1"
    },
    "V1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "REQ-03: \"Nothing is recorded; the operator sees MSG-03\": a requirement, not a design; the MSG rows are wording rules"
    },
    "V2": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "non-goals, PDC-05: \"Adjacent live PRDs: none. There is no live PRD\"; docs/prd/ holds only this item's candidate"
    },
    "V3": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "REQ-01: \"acceptable dates\" is bounded by REQ-03; REQ-05: \"only some of the offer\" names a partial record; no unexplained hit"
    },
    "V4": {
     "verdict": "FAIL",
     "severity": "critical",
     "quote": "REQ-01: \"in one of STA-01, STA-02 or STA-03 by its dates\" and JRN-01 step 4: \"recorded as STA-01, STA-02 or STA-03\", but REQ-03 refuses an end date \"already past when the offer is being recorded\", so no offer can be recorded as STA-03 (ended)"
    },
    "V5": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "REQ-04 cites OPQ-04 and REQ-05, both defined; prayog lint prd is clean"
    },
    "H1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "data_flows basis \"not-personal\" agrees with PDC-07 once Q14 is folded; success.counted_by \"actor\" agrees with \"a person who did not write it\"; every item below holds"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [],
   "data_checks": [
    {
     "data": "each offer, the operator's confirmation that the shop agreed, and who recorded it and when",
     "to": "the product's records",
     "holds": true,
     "prose_id": "REQ-09",
     "quote": "Who recorded it and when is kept with the offer and the agreement confirmation"
    },
    {
     "data": "a copy of each of the first 10 test offers' wording and what the reader said about it (test data only; the reader is not named or described)",
     "to": "this item's records, outside the product",
     "holds": true,
     "prose_id": "PDC-13",
     "quote": "keep, with no reader named or described"
    }
   ],
   "input_checks": [
    {
     "input": "the offer's parts as the operator states them",
     "holds": true,
     "prose_id": "OPQ-06",
     "quote": "kept as plain text exactly as stated and never acted on as an instruction"
    }
   ],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "STA-01",
     "quote": "today is before the start date"
    },
    {
     "id": "STA-02",
     "holds": true,
     "prose_id": "STA-02",
     "quote": "today is from the start date through the end date inclusive"
    },
    {
     "id": "STA-03",
     "holds": true,
     "prose_id": "STA-03",
     "quote": "today is after the end date"
    }
   ],
   "pending_decisions": []
  }
 ],
 "context_gaps": {
  "1": 0
 },
 "consistency": false,
 "folds": [],
 "regressions": [],
 "recommend": {
  "action": "revise",
  "n": 1,
  "reasons": [
   {
    "id": "1",
    "text": "Q1 is a root answer (scope-change): operator set-up moves to later and is not yet a decision in the candidate",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "R6 fails: CTR-01 names activities as provider and consumer",
    "rows": [
     "R6"
    ]
   },
   {
    "id": "3",
    "text": "R8 fails: ASM-01 and ASM-09 are labelled bets but are facts someone can check now",
    "rows": [
     "R8"
    ]
   },
   {
    "id": "4",
    "text": "V4 fails (critical): REQ-01 and JRN-01 allow recording an offer as ended, which REQ-03 refuses",
    "rows": [
     "V4"
    ]
   }
  ]
 },
 "handoff": {
  "stage": "run-readiness",
  "outcome": "findings"
 }
}
```
