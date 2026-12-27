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

# Readiness — INIT-MK47APP-002, candidate 1, round 2

## impact

Handover **yes**. Next step: **handover**. No row fails. One answer from this round, Q16, still has to be written into the PRD at promote.

## grounding

Catalogue only; nothing here is mapped to code.

- `mk47app-console` ("Operator and admin web console") and `mk47app-api` (the backend) might care about CAP-01 to CAP-03. The impact map decides.
- The catalogue does not name offer records among the backend's subjects.
- No live PRD exists, and no other candidate is in flight.

## questions

One question was asked this round, and it was answered `acting`. The 15 answers from round 1 are all in the candidate as PDC-14 to PDC-29. The owner has answered none of the 16. The log is `questions.md`.

| Question | Answer | What it changes |
|---|---|---|
| Q16 | One test operator is set up in advance, outside this item. This is a decision, not a checked fact | ASM-15 is overridden; constraints, summary and "To settle beyond this item" |

**For the owner**

- **Who sets up the test operator, and by when?** No one is named. Until it is done, every attempt to record an offer is refused with MSG-07.
- ASM-06, the kill assumption, is a risk accepted by a bot.
- ASM-01 (the whole reason for the item) and ASM-09 were closed without asking anyone. Accept or change each one separately before signing.
- A bot proposed the success, failure and length limits, and the same bot confirmed where they came from (PDC-17).
- Whether refused and failed attempts must be traced is a security and privacy decision for the human (PDC-25).
- No one is named to remove the test offers before real shops are used (PDC-28).

Every answer given for the owner is in `decisions.md`.

## eval

`prayog lint prd` on the candidate: clean. R8 is scored with the Q16 answer as settled.

| Row | Verdict | Id and quote |
|---|---|---|
| R1 | PASS | job: "record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour"; PDC-01: "status **assumed**"; PDC-04: "2 weeks in total"; objective OBJ-01 to OBJ-05 carried word for word |
| R2 | PASS | CAP-01 has REQ-01 to REQ-06 and REQ-11, CAP-02 has REQ-07, CAP-03 has REQ-08 to REQ-10; every REQ cites a CAP |
| R3 | PASS | REQ-11: "The operator asks to record an offer for a shop the product does not know" gives "Nothing is recorded; the operator sees MSG-08" (a test) |
| R4 | PASS | REQ-04: "for no longer than 10 seconds"; REQ-05 covers unavailable and partial, REQ-06 repeat, REQ-08 unauthorized, REQ-02 empty, REQ-03 and REQ-11 error |
| R5 | PASS | REQ-08: "A person who is not recognised as the local operator"; actors: "one test operator is set up in advance and is the only one recognised" (PDC-14); that this is a decision is settled by Q16 |
| R6 | PASS | contracts: "No new boundary between services or external systems: the only parties are the local operator and the product"; what is kept is in REQ-01, REQ-05, REQ-06 and REQ-09 |
| R7 | PASS | nfr: all eight areas are specified or N/A with why; REQ-08 for security; performance: "within 10 seconds" |
| R7a | PASS | nfr Security, PDC-26: "kept as plain text exactly as stated and is never acted on as an instruction" |
| R7b | PASS | PDC-28 flow: "until real shops are to be used; removed before then, not by the product in this item"; PDC-13 flow is carried from the outline |
| R8 | PASS | ASM-15 was the only assumption still "open"; Q16 closes it as overridden: "This is a decision, not a checked fact". ASM-01 and ASM-09 are now facts, overridden (PDC-20, PDC-21); ASM-06 is an accepted risk with its sign |
| R9 | PASS | open-questions: "None. The seven found while drafting were settled in readiness (PDC-14 and PDC-22 to PDC-27)"; the unknown shop is PDC-29 |
| R10 | PASS | non-goals, PDC-05: "reading a recorded offer back"; "Adjacent live PRDs: none. There is no live PRD" |
| R11 | PASS | REQ-01: "The offer is recorded for that shop with the parts exactly as stated"; no control, layout, storage or framework is named |
| R12 | PASS | actors: shop owner "Receives nothing from the product"; test reader "reads a copy of it outside the product"; REQ-10 covers viewing; PDC-14 covers setting up operators; nfr Migration: "there is no earlier offer record" |
| R13 | PASS | CAP-01 to CAP-03: the catalogue has an "Operator and admin web console" and a backend; the PRD leaves the choice to the impact map (seams) |
| R14 | PASS | CAP-01 lists JRN-01, JRN-02, JRN-03; JRN-01 has five numbered steps and ends "they see MSG-01"; CAP-03 lists JRN-04 |
| R15 | PASS | PDC-03: "10 of the first 10 test offers can each be understood by a person who did not write it"; PDC-12: "2 or more of the first 10 test offers"; "no offer is longer than 40 words across all its parts"; carried |
| R16 | PASS | MSG-08: "Says the offer was not recorded because the shop is not known, and says to state a shop the product knows"; MSG-04 covers the wait; MSG-05 says "to try again" |
| R17 | PASS | STA-02: "today is from the start date through the end date inclusive"; lifecycle stages carried (PDC-11); "today" is the local date where the shop is (PDC-27) |
| R18 | PASS | CAP-01 to CAP-03 serve SCP-01 to SCP-03; PDC-14: "later: one test operator is set up in advance"; the outline's later items are carried |

| Row | Verdict | Severity | Id and quote |
|---|---|---|---|
| V1 | PASS | none | REQ-03: "Nothing is recorded; the operator sees MSG-03": a requirement, not a design; the MSG rows are wording rules |
| V2 | PASS | none | non-goals, PDC-05: "Adjacent live PRDs: none. There is no live PRD"; docs/prd/ holds only this item's candidate |
| V3 | PASS | none | REQ-01: "acceptable dates" is bounded by REQ-03 and "however many words it has" by its own cell; no unexplained hit |
| V4 | PASS | none | REQ-01: "as STA-01 or STA-02 by its dates" now agrees with REQ-03 and with states: "A new offer is recorded as STA-01 or STA-02 only" |
| V5 | PASS | none | REQ-04 cites REQ-05, REQ-01 cites STA-01, STA-02 and MSG-01, all defined; no closed OPQ is cited; prayog lint prd is clean |
| H1 | PASS | none | success.counted_by "actor" agrees with PDC-03 "a person who did not write it"; data_flows basis "not-personal" agrees with REQ-09 "never a real person's name"; every item below holds |

Material FAILs: **0**. Critical: **0**. Handover: **yes**.

**Recommendation: handover**

1. Candidate 1 is handover yes: every R, V and H row passes and the lint is clean.
2. The round 1 failures are fixed: no new boundary is stated (R6), ASM-01 and ASM-09 are facts (R8), and no offer is recorded as ended (V4).

**Also seen, not a failing row:** JRN-02 and JRN-03 do not say that the operator confirms the shop's agreement again when trying again. REQ-01 ("confirmed for this attempt") and the answer to Q9 already require it.

## manifest

```json
{
 "id": "INIT-MK47APP-002",
 "stage": "candidate-1",
 "round": 2,
 "history": [
  {
   "round": 1,
   "candidate": 1,
   "action": "revise",
   "failed": [
    "R6",
    "R8",
    "V4"
   ],
   "consistency": false
  }
 ],
 "escalation": null,
 "read": [
  "brief",
  "docs/prd/INIT-MK47APP-002/1.md",
  "docs/outline/INIT-MK47APP-002.md",
  "docs/readiness/INIT-MK47APP-002/questions.md",
  "docs/readiness/INIT-MK47APP-002/report.md",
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
   "commit": "ab1f09dcb5e1686cb810d941db85224cd9fd5507",
   "status": "unsigned"
  },
  {
   "artifact": "outline",
   "repo": "mk47app/mk47app-meta",
   "path": "docs/outline/INIT-MK47APP-002.md",
   "commit": "ab1f09dcb5e1686cb810d941db85224cd9fd5507",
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
   "handover": "yes",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour\"; PDC-01: \"status **assumed**\"; PDC-04: \"2 weeks in total\"; objective OBJ-01 to OBJ-05 carried word for word"
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-01 has REQ-01 to REQ-06 and REQ-11, CAP-02 has REQ-07, CAP-03 has REQ-08 to REQ-10; every REQ cites a CAP"
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-11: \"The operator asks to record an offer for a shop the product does not know\" gives \"Nothing is recorded; the operator sees MSG-08\" (a test)"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "REQ-04: \"for no longer than 10 seconds\"; REQ-05 covers unavailable and partial, REQ-06 repeat, REQ-08 unauthorized, REQ-02 empty, REQ-03 and REQ-11 error"
    },
    "R5": {
     "verdict": "PASS",
     "quote": "REQ-08: \"A person who is not recognised as the local operator\"; actors: \"one test operator is set up in advance and is the only one recognised\" (PDC-14); that this is a decision is settled by Q16"
    },
    "R6": {
     "verdict": "PASS",
     "quote": "contracts: \"No new boundary between services or external systems: the only parties are the local operator and the product\"; what is kept is in REQ-01, REQ-05, REQ-06 and REQ-09"
    },
    "R7": {
     "verdict": "PASS",
     "quote": "nfr: all eight areas are specified or N/A with why; REQ-08 for security; performance: \"within 10 seconds\"",
     "material": false
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "nfr Security, PDC-26: \"kept as plain text exactly as stated and is never acted on as an instruction\""
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "PDC-28 flow: \"until real shops are to be used; removed before then, not by the product in this item\"; PDC-13 flow is carried from the outline"
    },
    "R8": {
     "verdict": "PASS",
     "quote": "ASM-15 was the only assumption still \"open\"; Q16 closes it as overridden: \"This is a decision, not a checked fact\". ASM-01 and ASM-09 are now facts, overridden (PDC-20, PDC-21); ASM-06 is an accepted risk with its sign"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "open-questions: \"None. The seven found while drafting were settled in readiness (PDC-14 and PDC-22 to PDC-27)\"; the unknown shop is PDC-29"
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals, PDC-05: \"reading a recorded offer back\"; \"Adjacent live PRDs: none. There is no live PRD\""
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-01: \"The offer is recorded for that shop with the parts exactly as stated\"; no control, layout, storage or framework is named"
    },
    "R12": {
     "verdict": "PASS",
     "quote": "actors: shop owner \"Receives nothing from the product\"; test reader \"reads a copy of it outside the product\"; REQ-10 covers viewing; PDC-14 covers setting up operators; nfr Migration: \"there is no earlier offer record\""
    },
    "R13": {
     "verdict": "PASS",
     "quote": "CAP-01 to CAP-03: the catalogue has an \"Operator and admin web console\" and a backend; the PRD leaves the choice to the impact map (seams)"
    },
    "R14": {
     "verdict": "PASS",
     "quote": "CAP-01 lists JRN-01, JRN-02, JRN-03; JRN-01 has five numbered steps and ends \"they see MSG-01\"; CAP-03 lists JRN-04"
    },
    "R15": {
     "verdict": "PASS",
     "quote": "PDC-03: \"10 of the first 10 test offers can each be understood by a person who did not write it\"; PDC-12: \"2 or more of the first 10 test offers\"; \"no offer is longer than 40 words across all its parts\"; carried"
    },
    "R16": {
     "verdict": "PASS",
     "quote": "MSG-08: \"Says the offer was not recorded because the shop is not known, and says to state a shop the product knows\"; MSG-04 covers the wait; MSG-05 says \"to try again\""
    },
    "R17": {
     "verdict": "PASS",
     "quote": "STA-02: \"today is from the start date through the end date inclusive\"; lifecycle stages carried (PDC-11); \"today\" is the local date where the shop is (PDC-27)"
    },
    "R18": {
     "verdict": "PASS",
     "quote": "CAP-01 to CAP-03 serve SCP-01 to SCP-03; PDC-14: \"later: one test operator is set up in advance\"; the outline's later items are carried"
    },
    "V1": {
     "verdict": "PASS",
     "quote": "REQ-03: \"Nothing is recorded; the operator sees MSG-03\": a requirement, not a design; the MSG rows are wording rules",
     "severity": "none"
    },
    "V2": {
     "verdict": "PASS",
     "quote": "non-goals, PDC-05: \"Adjacent live PRDs: none. There is no live PRD\"; docs/prd/ holds only this item's candidate",
     "severity": "none"
    },
    "V3": {
     "verdict": "PASS",
     "quote": "REQ-01: \"acceptable dates\" is bounded by REQ-03 and \"however many words it has\" by its own cell; no unexplained hit",
     "severity": "none"
    },
    "V4": {
     "verdict": "PASS",
     "quote": "REQ-01: \"as STA-01 or STA-02 by its dates\" now agrees with REQ-03 and with states: \"A new offer is recorded as STA-01 or STA-02 only\"",
     "severity": "none"
    },
    "V5": {
     "verdict": "PASS",
     "quote": "REQ-04 cites REQ-05, REQ-01 cites STA-01, STA-02 and MSG-01, all defined; no closed OPQ is cited; prayog lint prd is clean",
     "severity": "none"
    },
    "H1": {
     "verdict": "PASS",
     "quote": "success.counted_by \"actor\" agrees with PDC-03 \"a person who did not write it\"; data_flows basis \"not-personal\" agrees with REQ-09 \"never a real person's name\"; every item below holds",
     "severity": "none"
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
     "quote": "\"who\" is the identity of the one test operator, never a real person's name"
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
     "prose_id": "PDC-26",
     "quote": "plain text exactly as stated, never acted on; an unreal date is not stated"
    }
   ],
   "state_checks": [
    {
     "id": "STA-01",
     "holds": true,
     "prose_id": "STA-01",
     "quote": "today, the local date where the shop is, is before the start date"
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
     "quote": "it reaches STA-03 as time passes"
    }
   ],
   "pending_decisions": []
  }
 ],
 "context_gaps": {
  "1": 0,
  "2": 0
 },
 "consistency": false,
 "folds": [
  {
   "q": "Q16",
   "option": "C",
   "change": "ASM-15 becomes overridden, with the note: \"One test operator is set up in advance, outside this item, by analogy with the preloaded test shop. This is a decision, not a checked fact: the intake says only that one test shop is preloaded and says nothing about an operator. Until the test operator is set up, every attempt to record an offer is refused with MSG-07. No one is named to do it yet.\" The constraints line on the test operator says the same. \"To settle beyond this item\" adds: who sets up the test operator, and by when. The summary no longer lists ASM-15 as open",
   "targets": [
    "ASM-15"
   ],
   "closes": [],
   "new": []
  }
 ],
 "regressions": [],
 "recommend": {
  "action": "handover",
  "reasons": [
   {
    "id": "1",
    "text": "candidate 1 is handover yes: every R, V and H row passes and the lint is clean",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "the round 1 failures are fixed: no new boundary is stated (R6), ASM-01 and ASM-09 are facts (R8), and no offer is recorded as ended (V4)",
    "rows": [
     "R6",
     "R8",
     "V4"
    ]
   }
  ]
 },
 "handoff": {
  "stage": "run-readiness",
  "outcome": "pass"
 }
}
```
