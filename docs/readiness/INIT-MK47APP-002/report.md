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

# Readiness — INIT-MK47APP-002, candidate 1, round 3

## impact

Handover **no**. Next step: **reshape**. One row fails, R15. The answer to Q17 added the stock statement to the success check. The outline decided that check and still has the old wording, so the outline has to be amended first. Nothing in the candidate itself is wrong.

## grounding

Catalogue only; nothing here is mapped to code.

- `mk47app-console` ("Operator and admin web console") and `mk47app-api` (the backend) might care about CAP-01 to CAP-03. The impact map decides.
- The catalogue does not name offer records among the backend's subjects.
- No live PRD exists. No other item has a candidate in flight.

## questions

No question was asked this round. The candidate carries the answers to Q16 (PDC-30) and Q17 (PDC-31). All 17 answers in `questions.md` were given by someone acting for the owner.

**Log correction.** Q17 was recorded without naming the outline question it changes. This round added `supersedes: outline Q3` to it. Its question, options and answer are unchanged.

**For the owner**

- Q17 changed what the success check counts. It is not in `decisions.md` yet; it goes there when the paper next hands over.
- No one is named to set up the test operator (ASM-15), to read the test offers, or to remove them before real shops are used.
- ASM-06, the kill assumption, is a risk accepted by a bot. ASM-01 and ASM-09 were decided without asking anyone.
- Whether refused and failed attempts must be traced is a security and privacy decision for the human (PDC-25).

## eval

`prayog lint prd` on candidate 1: clean. Rows whose text did not change since round 2 keep their verdict.

| Row | Verdict | Id and quote |
|---|---|---|
| R1 | PASS | job: "record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour"; PDC-01: "status **assumed**"; PDC-04: "2 weeks in total"; objective OBJ-01 to OBJ-05 carried word for word |
| R2 | PASS | CAP-01 has REQ-01 to REQ-06 and REQ-11, CAP-02 has REQ-07, CAP-03 has REQ-08 to REQ-10; every REQ cites a CAP |
| R3 | PASS | REQ-11: "The operator asks to record an offer for a shop the product does not know" gives "Nothing is recorded; the operator sees MSG-08" (a test) |
| R4 | PASS | REQ-04: "for no longer than 10 seconds"; REQ-05 covers unavailable and partial, REQ-06 repeat, REQ-08 unauthorized, REQ-02 empty, REQ-03 and REQ-11 error |
| R5 | PASS | REQ-08: "A person who is not recognised as the local operator"; constraints, PDC-30: "One test operator is set up in advance, outside this item"; "Until the test operator is set up, every attempt to record an offer is refused with MSG-07" |
| R6 | PASS | contracts: "No new boundary between services or external systems: the only parties are the local operator and the product"; what is kept is in REQ-01, REQ-05, REQ-06 and REQ-09 |
| R7 | PASS | nfr: all eight areas are specified or N/A with why; REQ-08 for security; performance: "within 10 seconds" |
| R7a | PASS | nfr Security, PDC-26: "kept as plain text exactly as stated and is never acted on as an instruction" |
| R7b | PASS | PDC-28 flow: "until real shops are to be used; removed before then, not by the product in this item"; PDC-13 flow is carried from the outline |
| R8 | PASS | ASM-15 is now "overridden: One test operator is set up in advance, outside this item", as Q16 decided (PDC-30); no assumption is open; ASM-01 and ASM-09 are overridden (PDC-20, PDC-21); ASM-06 is an accepted risk with its sign |
| R9 | PASS | open-questions: "None. The seven found while drafting were settled in readiness (PDC-14 and PDC-22 to PDC-27)"; PDC-30 and PDC-31 settle Q16 and Q17 |
| R10 | PASS | non-goals, PDC-05: "reading a recorded offer back"; "Adjacent live PRDs: none. There is no live PRD" |
| R11 | PASS | REQ-01: "The offer is recorded for that shop with the parts exactly as stated"; no control, layout, storage or framework is named |
| R12 | PASS | actors: shop owner "Receives nothing from the product"; test reader "reads a copy of it outside the product"; REQ-10 covers viewing; PDC-14 covers setting up operators; nfr Migration: "there is no earlier offer record" |
| R13 | PASS | CAP-01 to CAP-03: the catalogue has an "Operator and admin web console" and a backend; the PRD leaves the choice to the impact map (seams) |
| R14 | PASS | CAP-01 lists JRN-01, JRN-02, JRN-03; JRN-01 has five numbered steps and ends "they see MSG-01"; CAP-03 lists JRN-04 |
| R15 | FAIL | PDC-31: "the reader also says which stock promise each offer makes"; success-measure: "start and end dates, and whether the offer lasts while stock lasts or the shop holds the item in stock until the end date". The outline (Q3) still says "conditions, and start and end dates", so the carried words changed. The numbers, timing, guardrail (40 words) and kill limit (2 or more of 10, PDC-12) match |
| R16 | PASS | MSG-08: "Says the offer was not recorded because the shop is not known, and says to state a shop the product knows"; MSG-04 covers the wait; MSG-05 says "to try again" |
| R17 | PASS | STA-02: "today is from the start date through the end date inclusive"; lifecycle stages carried (PDC-11); "today" is the local date where the shop is (PDC-27) |
| R18 | PASS | CAP-01 to CAP-03 serve SCP-01 to SCP-03; PDC-14: "later: one test operator is set up in advance"; the outline's later items are carried |

| Row | Verdict | Severity | Id and quote |
|---|---|---|---|
| V1 | PASS | none | REQ-03: "Nothing is recorded; the operator sees MSG-03": a requirement, not a design; the MSG rows are wording rules |
| V2 | PASS | none | non-goals, PDC-05: "Adjacent live PRDs: none. There is no live PRD"; docs/prd/ holds only this item's candidate |
| V3 | PASS | none | REQ-01: "acceptable dates" is bounded by REQ-03 and "however many words it has" by its own cell; no unexplained hit |
| V4 | PASS | none | success-measure adds the stock statement, and the limits of the check, the manifest's success.counted and PDC-31 say the same; REQ-01: "as STA-01 or STA-02 by its dates" agrees with states |
| V5 | PASS | none | PDC-30 cites ASM-15 and PDC-31 refines PDC-03, all defined; no closed OPQ is cited; prayog lint prd is clean |
| H1 | PASS | none | success.counted "whether the offer lasts while stock lasts or the shop holds the item in stock until the end date" agrees with PDC-31; ASM-15 "overridden" agrees with PDC-30; every item below holds |

Material FAILs: **1** (R15). Critical: **0**. Handover: **no**.

R15 passed in round 2. What changed is Q17, folded as PDC-31.

**Recommendation: reshape**

1. Q17 changed the success measure that outline Q3 decided, and the outline does not carry the change yet (R15). The skill amends the outline through reshape.
2. A revise of candidate 1 cannot clear this: the candidate already carries the answer, and the outdated words are in the outline.

**Also seen, not failing rows**

- Candidate 2 is a closed no-rival record, so it is not judged. Its lint fails with three `borrowed-answer` findings, for files it lists as read outside its read scope.
- Candidate 2 says the text does not settle what happens when a part is changed after the shop's agreement is confirmed. REQ-07 refuses an offer recorded "without confirming that the shop agreed to it", which reads as the offer as finally stated, so no row fails. JRN-02 and JRN-03 do not show the operator confirming again.

## manifest

```json
{
 "id": "INIT-MK47APP-002",
 "stage": "candidate-1",
 "round": 3,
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
  },
  {
   "round": 2,
   "candidate": 1,
   "action": "handover",
   "failed": [],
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
  "prayog-skills/references/objective.md",
  "docs/prd/INIT-MK47APP-002/2.md",
  "docs/readiness/INIT-MK47APP-002/decisions.md",
  "prayog-skills/delivery-contract.lock.json"
 ],
 "sources": [
  {
   "artifact": "prd-candidate",
   "repo": "mk47app/mk47app-meta",
   "path": "docs/prd/INIT-MK47APP-002/1.md",
   "commit": "4c2e8b213414e3698a5e1ba1375be03bd5dcb0fb",
   "status": "unsigned"
  },
  {
   "artifact": "outline",
   "repo": "mk47app/mk47app-meta",
   "path": "docs/outline/INIT-MK47APP-002.md",
   "commit": "4c2e8b213414e3698a5e1ba1375be03bd5dcb0fb",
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
     "quote": "REQ-08: \"A person who is not recognised as the local operator\"; constraints, PDC-30: \"One test operator is set up in advance, outside this item\"; \"Until the test operator is set up, every attempt to record an offer is refused with MSG-07\""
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
     "quote": "ASM-15 is now \"overridden: One test operator is set up in advance, outside this item\", as Q16 decided (PDC-30); no assumption is open; ASM-01 and ASM-09 are overridden (PDC-20, PDC-21); ASM-06 is an accepted risk with its sign"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "open-questions: \"None. The seven found while drafting were settled in readiness (PDC-14 and PDC-22 to PDC-27)\"; PDC-30 and PDC-31 settle Q16 and Q17"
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
     "verdict": "FAIL",
     "quote": "PDC-31: \"the reader also says which stock promise each offer makes\"; success-measure: \"start and end dates, and whether the offer lasts while stock lasts or the shop holds the item in stock until the end date\". The outline (Q3) still says \"conditions, and start and end dates\", so the carried words changed. The numbers, timing, guardrail (40 words) and kill limit (2 or more of 10, PDC-12) match"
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
     "quote": "success-measure adds the stock statement, and the limits of the check, the manifest's success.counted and PDC-31 say the same; REQ-01: \"as STA-01 or STA-02 by its dates\" agrees with states",
     "severity": "none"
    },
    "V5": {
     "verdict": "PASS",
     "quote": "PDC-30 cites ASM-15 and PDC-31 refines PDC-03, all defined; no closed OPQ is cited; prayog lint prd is clean",
     "severity": "none"
    },
    "H1": {
     "verdict": "PASS",
     "quote": "success.counted \"whether the offer lasts while stock lasts or the shop holds the item in stock until the end date\" agrees with PDC-31; ASM-15 \"overridden\" agrees with PDC-30; every item below holds",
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
  "2": 0,
  "3": 0
 },
 "consistency": false,
 "folds": [],
 "regressions": [
  {
   "row": "R15",
   "changed": [
    "Q17",
    "PDC-31"
   ]
  }
 ],
 "recommend": {
  "action": "reshape",
  "reasons": [
   {
    "id": "1",
    "text": "Q17 changed the success measure that outline Q3 decided, and the outline does not carry the change yet; the skill amends the outline through reshape",
    "rows": [
     "R15"
    ]
   },
   {
    "id": "2",
    "text": "a revise of candidate 1 cannot clear this: the candidate already carries the answer, and the outdated words are in the outline",
    "candidate": 1
   }
  ]
 },
 "handoff": {
  "stage": "run-readiness",
  "outcome": "reshape"
 }
}
```
