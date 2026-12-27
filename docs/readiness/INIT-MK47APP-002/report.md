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

# Readiness — INIT-MK47APP-002, candidate 1, round 4

## impact

Handover **yes**. Next step: **handover**. No row fails. R15 (success measurable), the only failure last round, is cleared: the outline now carries the stock statement in the success check.

This is not the owner's approval. Every answer the candidate rests on was given by someone acting for the owner, and the owner decides them in `decisions.md` after promote.

## grounding

Catalogue only; nothing here is mapped to code.

- `mk47app-console` ("Operator and admin web console") and `mk47app-api` (the backend) might care about CAP-01 to CAP-03. The impact map decides.
- The catalogue does not name offer records among the backend's subjects.
- No live PRD exists. No other item has a candidate in flight.

## questions

No question was asked this round. No open question or open assumption is left in the candidate, and the reshape raised no new one. The outline's Q13 to Q29 match readiness Q1 to Q17 word for word: question, scenario, recommendation, answer and who answered.

**For the owner**

- Q17 changed what the success check counts (PDC-31). It is now in `decisions.md` (Q22 there), right after the earlier success answer it adds to.
- `decisions.md` was rebuilt this round and its entries renumbered: 47 entries, all open. They hold 29 different decisions and an opening question on whether the phase is too big. 17 decisions appear twice, because the reshape copied readiness Q1 to Q17 into the outline and the check wants one entry for each source. The packet's cap is 5, which is why it opens with that question.
- No one is named to set up the test operator (ASM-15), to read the test offers, or to remove them before real shops are used.
- ASM-06, the kill assumption, is a risk accepted by a bot. ASM-01 and ASM-09 were decided without asking anyone.
- Whether refused and failed attempts must be traced is a security and privacy decision for the human (PDC-25).

## eval

`prayog lint prd` on candidate 1: clean. Rows whose text did not change since round 3 keep their verdict. R8, R9, R15, R18, V5 and H1 were judged again on the text that changed.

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
| R8 | PASS | ASM-15 now carries the outline's words: "one test operator is set up in advance, outside this item; no one is named to do it", "overridden" (PDC-30); ASM-13 carries both outline wordings; no assumption is open; ASM-01 and ASM-09 are overridden (PDC-20, PDC-21); ASM-06 is an accepted risk with its sign (PDC-15) |
| R9 | PASS | open-questions: "None. The seven found while drafting were settled in readiness (PDC-14 and PDC-22 to PDC-27)"; no decision is pending |
| R10 | PASS | non-goals, PDC-05: "reading a recorded offer back"; "Adjacent live PRDs: none. There is no live PRD" |
| R11 | PASS | REQ-01: "The offer is recorded for that shop with the parts exactly as stated"; no control, layout, storage or framework is named |
| R12 | PASS | actors: shop owner "Receives nothing from the product"; test reader "reads a copy of it outside the product"; REQ-10 covers viewing; PDC-14 covers setting up operators; nfr Migration: "there is no earlier offer record" |
| R13 | PASS | CAP-01 to CAP-03: the catalogue has an "Operator and admin web console" and a backend; the PRD leaves the choice to the impact map (seams) |
| R14 | PASS | CAP-01 lists JRN-01, JRN-02, JRN-03; JRN-01 has five numbered steps and ends "they see MSG-01"; CAP-03 lists JRN-04 |
| R15 | PASS | success-measure, PDC-31: "whether the offer lasts while stock lasts or the shop holds the item in stock until the end date", the same words as the answer to outline Q29; "10 of the first 10 test offers"; guardrail "no offer is longer than 40 words" and kill "2 or more of the first 10 test offers" match outline Q11 (PDC-12) |
| R16 | PASS | MSG-08: "Says the offer was not recorded because the shop is not known, and says to state a shop the product knows"; MSG-04 covers the wait; MSG-05 says "to try again" |
| R17 | PASS | STA-02: "today is from the start date through the end date inclusive"; lifecycle stages carried (PDC-11); "today" is the local date where the shop is (PDC-27) |
| R18 | PASS | CAP-01 to CAP-03 serve SCP-01 to SCP-03; the outline's four later items are carried word for word, among them "setting up who is a local operator (adding or removing operators)" (PDC-14) |

| Row | Verdict | Severity | Id and quote |
|---|---|---|---|
| V1 | PASS | none | REQ-03: "Nothing is recorded; the operator sees MSG-03": a requirement, not a design; the MSG rows are wording rules |
| V2 | PASS | none | non-goals, PDC-05: "Adjacent live PRDs: none. There is no live PRD"; docs/prd/ holds only this item's candidate |
| V3 | PASS | none | REQ-01: "acceptable dates" is bounded by REQ-03 and "however many words it has" by its own cell; no unexplained hit |
| V4 | PASS | none | success-measure adds the stock statement, and the limits of the check, the manifest's success.counted and PDC-31 say the same; REQ-01: "as STA-01 or STA-02 by its dates" agrees with states |
| V5 | PASS | none | PDC-14 to PDC-31 now name outline Q13 to Q29 as their source, and each points to the right question; PDC-30 cites ASM-15 and PDC-31 refines PDC-03, all defined; no closed OPQ is cited; prayog lint prd is clean |
| H1 | PASS | none | success.counted "whether the offer lasts while stock lasts or the shop holds the item in stock until the end date" agrees with PDC-31; ASM-15 "overridden" agrees with PDC-30; scope.later agrees with non-goals; every item below holds |

Material FAILs: **0**. Critical: **0**. Handover: **yes**.

**Recommendation: handover**

1. Candidate 1 has no material FAIL, no Critical, and a clean lint.
2. The one row that failed last round (R15) is cleared: the outline and the candidate now state the success check in the same words.

**Also seen, not failing rows**

- The outline fails its own check with one `borrowed-answer` finding: its read list names the outline file it amended. The candidate says so in its callouts.
- The outline's success-measure section and threshold say "holds the item until the end date", while its Q29 answer and the candidate say "holds the item in stock until the end date". The meaning is the same.
- Three sentences of the candidate name the outline or readiness, which are deleted later: the discovered item in non-goals, the note above the assumptions, and open-questions. Each gives its PDC or ASM id, so nothing is lost.
- Candidate 2 is a closed no-rival record, so it is not judged. It attacked an earlier version of candidate 1, and its lint fails with three `borrowed-answer` findings.
- A part changed after the shop's agreement is confirmed: REQ-01 asks for the agreement "confirmed for this attempt", so no row fails, but JRN-02 and JRN-03 do not show the operator confirming again.

## manifest

```json
{
 "id": "INIT-MK47APP-002",
 "stage": "candidate-1",
 "round": 4,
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
  },
  {
   "round": 3,
   "candidate": 1,
   "action": "reshape",
   "failed": [
    "R15"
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
   "commit": "3cd5f2b91ec2ab067379f0ed53a8e56d9f784aea",
   "status": "unsigned"
  },
  {
   "artifact": "outline",
   "repo": "mk47app/mk47app-meta",
   "path": "docs/outline/INIT-MK47APP-002.md",
   "commit": "3cd5f2b91ec2ab067379f0ed53a8e56d9f784aea",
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
  },
  {
   "source": "outline",
   "what": "the outline fails its own check (borrowed-answer): its read list names the outline file it amended",
   "effect": "no row of the candidate rests on it, but the outline does not pass its check as it stands"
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
     "quote": "ASM-15 now carries the outline's words: \"one test operator is set up in advance, outside this item; no one is named to do it\", \"overridden\" (PDC-30); ASM-13 carries both outline wordings; no assumption is open; ASM-01 and ASM-09 are overridden (PDC-20, PDC-21); ASM-06 is an accepted risk with its sign (PDC-15)"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "open-questions: \"None. The seven found while drafting were settled in readiness (PDC-14 and PDC-22 to PDC-27)\"; no decision is pending"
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
     "quote": "success-measure, PDC-31: \"whether the offer lasts while stock lasts or the shop holds the item in stock until the end date\", the same words as the answer to outline Q29; \"10 of the first 10 test offers\"; guardrail \"no offer is longer than 40 words\" and kill \"2 or more of the first 10 test offers\" match outline Q11 (PDC-12)"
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
     "quote": "CAP-01 to CAP-03 serve SCP-01 to SCP-03; the outline's four later items are carried word for word, among them \"setting up who is a local operator (adding or removing operators)\" (PDC-14)"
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
     "quote": "PDC-14 to PDC-31 now name outline Q13 to Q29 as their source, and each points to the right question; PDC-30 cites ASM-15 and PDC-31 refines PDC-03, all defined; no closed OPQ is cited; prayog lint prd is clean",
     "severity": "none"
    },
    "H1": {
     "verdict": "PASS",
     "quote": "success.counted \"whether the offer lasts while stock lasts or the shop holds the item in stock until the end date\" agrees with PDC-31; ASM-15 \"overridden\" agrees with PDC-30; scope.later agrees with non-goals; every item below holds",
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
  "3": 0,
  "4": 0
 },
 "consistency": false,
 "folds": [],
 "regressions": [],
 "recommend": {
  "action": "handover",
  "reasons": [
   {
    "id": "1",
    "text": "candidate 1 is handover yes: no material FAIL, no Critical, and a clean lint",
    "candidate": 1
   },
   {
    "id": "2",
    "text": "the one row that failed last round is cleared: the outline now carries the stock statement in the success check, in the candidate's words",
    "rows": [
     "R15"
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
