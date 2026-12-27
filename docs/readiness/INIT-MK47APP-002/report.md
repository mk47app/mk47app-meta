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

# Readiness — INIT-MK47APP-002, promoted PRD, round 5

## impact

Handover **yes**, minor. No row fails. Next step: the PRD's author folds two answers into `docs/prd/INIT-MK47APP-002.md`.

The requirements and journeys have not changed since candidate 1 passed in round 4. What is new is the packet's answers.

**To fold**

1. **Packet Q48:** a confirmation of the shop's agreement counts only for the parts as they stand when it is given. If a part changes, the operator confirms again; otherwise nothing is recorded and the operator sees MSG-06. It goes into REQ-07 and JRN-02. The text that calls this gap open goes with it: the summary, PDC-32 and the manifest callout.
2. **Packet Q49:** a second guardrail. 0 of the first 10 test offers state an agreed term changed or left out. It goes into the success measure and the manifest.

**Watch in the fold**

- Q49 needs the agreed terms written down before each offer is stated. They have to appear in the data flow for the success check (PDC-13), which today lists only the offer's wording and the reader's answers. I read PDC-13 as covering them: it keeps the check's material so that someone else can check the counts. If the author cannot rest it on PDC-13, it is a question for the owner.
- Q48 must not weaken REQ-01, which asks for a confirmation "for this attempt". A new attempt still needs its own confirmation, even when no part changed.

## grounding

Catalogue only; nothing here is mapped to code.

- `mk47app-console` ("Operator and admin web console") and `mk47app-api` (the backend) might care about CAP-01 to CAP-03. The impact map decides.
- The catalogue does not name offer records among the backend's subjects.
- No other live PRD exists, and no other item has a candidate in flight.

## questions

No question was asked this round. No open question or open assumption is left in the PRD.

**Who gave the packet's answers: to settle before the PRD is signed**

- **Q50 (confirm the promotion)** is recorded as the owner's. The reply it quotes is "i told you to decide. why do you keep asking me again and again". That hands the choice to someone else, although the entry also quotes an earlier, general "finish the prd. i ama approving the changes now". Readiness Q14, which the human handed back the same way, was recorded as `acting`.
- **Q1 to Q49** are recorded as the owner's on one general go-ahead. Each entry says it "was not put to the owner separately". Q7 and Q8 choose an option that says the owner sees ASM-01 and ASM-09 one by one before signing.

This judge cannot tell from the papers what the owner saw. `prayog check resolve-decisions` passes, so the packet counts as resolved here. That is not evidence that the owner made each choice.

**Still with no one named:** who sets up the test operator (ASM-15), who reads the test offers, and who removes them before real shops are used.

## eval

`prayog lint prd` on the promoted PRD: clean. Rows are scored with the packet's answers as settled.

| Row | Verdict | Id and quote |
|---|---|---|
| R1 | PASS | job: "record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour"; PDC-01: "status **assumed**"; PDC-04: "2 weeks in total"; OBJ-01 to OBJ-05 carried word for word |
| R2 | PASS | CAP-01 has REQ-01 to REQ-06 and REQ-11, CAP-02 has REQ-07, CAP-03 has REQ-08 to REQ-10; every REQ cites a CAP |
| R3 | PASS | REQ-11: "The operator asks to record an offer for a shop the product does not know" gives "Nothing is recorded; the operator sees MSG-08" (a test) |
| R4 | PASS | REQ-04: "for no longer than 10 seconds"; REQ-05 covers unavailable and partial, REQ-06 repeat, REQ-08 unauthorized, REQ-02 empty, REQ-03 and REQ-11 error. A part changed after the confirmation is settled by packet Q48 (refused with MSG-06 until confirmed again) and waits for the fold into REQ-07 |
| R5 | PASS | REQ-08: "A person who is not recognised as the local operator"; constraints, PDC-30: "One test operator is set up in advance, outside this item"; "Until the test operator is set up, every attempt to record an offer is refused with MSG-07" |
| R6 | PASS | contracts: "No new boundary between services or external systems: the only parties are the local operator and the product"; what is kept is in REQ-01, REQ-05, REQ-06 and REQ-09 |
| R7 | PASS | nfr: all eight areas are specified or N/A with why; REQ-08 for security; performance: "within 10 seconds" |
| R7a | PASS | nfr Security, PDC-26: "kept as plain text exactly as stated and is never acted on as an instruction" |
| R7b | PASS | PDC-28 flow: "until real shops are to be used; removed before then, not by the product in this item"; PDC-13 flow: "this item's records, outside the product". The agreed terms packet Q49 has written down belong in the PDC-13 flow and wait for the fold |
| R8 | PASS | ASM-15: "overridden" (PDC-30); ASM-01 and ASM-09: "Decided to go on without asking anyone; no evidence either way" (PDC-20, PDC-21); ASM-06: "accepted-risk: Not confirmed", with its sign (PDC-15); no assumption is open |
| R9 | PASS | open-questions: "None. The seven found while drafting were settled in readiness (PDC-14 and PDC-22 to PDC-27)"; the gap named in PDC-32 is answered by packet Q48 |
| R10 | PASS | non-goals, PDC-05: "reading a recorded offer back"; "Adjacent live PRDs: none. There is no live PRD" |
| R11 | PASS | REQ-01: "The offer is recorded for that shop with the parts exactly as stated"; no control, layout, storage or framework is named |
| R12 | PASS | actors: shop owner "Receives nothing from the product"; test reader "reads a copy of it outside the product"; REQ-10 covers viewing; PDC-14 covers setting up operators; nfr Migration: "there is no earlier offer record" |
| R13 | PASS | CAP-01 to CAP-03: the catalogue has an "Operator and admin web console" and a backend; the PRD leaves the choice to the impact map (seams) |
| R14 | PASS | CAP-01 lists JRN-01, JRN-02, JRN-03; JRN-01 has five numbered steps and ends "they see MSG-01"; CAP-03 lists JRN-04 |
| R15 | PASS | success-measure, PDC-31: "10 of the first 10 test offers can each be understood by a person who did not write it"; guardrail "no offer is longer than 40 words across all its parts" and kill "2 or more of the first 10 test offers" keep the outline's words (PDC-12). Packet Q49 adds a second guardrail, 0 of the first 10 with an agreed term changed or left out, and waits for the fold |
| R16 | PASS | MSG-08: "Says the offer was not recorded because the shop is not known, and says to state a shop the product knows"; MSG-04 covers the wait; MSG-05 says "to try again" |
| R17 | PASS | STA-02: "today is from the start date through the end date inclusive"; lifecycle stages carried (PDC-11); "today" is the local date where the shop is (PDC-27) |
| R18 | PASS | CAP-01 to CAP-03 serve SCP-01 to SCP-03; the outline's four later items are carried word for word, among them "setting up who is a local operator (adding or removing operators)" (PDC-14) |

| Row | Verdict | Severity | Id and quote |
|---|---|---|---|
| V1 | PASS | none | REQ-03: "Nothing is recorded; the operator sees MSG-03": a requirement, not a design; the MSG rows are wording rules |
| V2 | PASS | none | non-goals, PDC-05: "Adjacent live PRDs: none. There is no live PRD"; docs/prd/ holds only this item |
| V3 | PASS | none | REQ-01: "acceptable dates" is bounded by REQ-03 and "however many words it has" by its own cell; no unexplained hit |
| V4 | PASS | none | success-measure, PDC-31 and the manifest's success.counted name the same parts; REQ-01: "as STA-01 or STA-02 by its dates" agrees with states. REQ-07 does not yet state the rule the manifest's review entry Q48 adopts: that is the pending fold |
| V5 | PASS | none | PDC-14 to PDC-31 name the outline questions they come from and PDC-32 names the promote question; every cited CAP, REQ, JRN, MSG, STA, ASM and PDC is defined; no closed OPQ is cited; prayog lint prd is clean |
| H1 | PASS | none | success.counted agrees with PDC-31; negative_paths CAP-01 waiting "10 s" agrees with REQ-04; ASM-15 "overridden" agrees with PDC-30; scope.later agrees with non-goals; every item below holds |

Material FAILs: **0**. Critical: **0**. Handover: **yes**.

**Recommendation: handover**

1. The promoted PRD has no material FAIL, no Critical, and a clean lint.
2. The only answers it does not carry yet, Q48 and Q49, change no root and no kill assumption. The outline's 40-word guardrail stays as decided; Q49 adds to it.

**Also seen, not failing rows**

- The PRD still says the owner accepts or changes ASM-01 and ASM-09 "before signing", and that the bot's limits stand "until the owner keeps or changes each one". The packet now records answers to both.
- JRN-03 does not show the operator confirming the agreement again when trying again. REQ-01 does ask for it.
- Three sentences name the outline or readiness, which are deleted later. Each gives its PDC or ASM id, so nothing is lost.

## manifest

```json
{
 "id": "INIT-MK47APP-002",
 "stage": "promoted",
 "round": 5,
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
  },
  {
   "round": 4,
   "candidate": 1,
   "action": "handover",
   "failed": [],
   "consistency": false
  }
 ],
 "escalation": null,
 "read": [
  "brief",
  "docs/prd/INIT-MK47APP-002.md",
  "docs/prd/INIT-MK47APP-002/1.md",
  "docs/outline/INIT-MK47APP-002.md",
  "docs/readiness/INIT-MK47APP-002/questions.md",
  "docs/readiness/INIT-MK47APP-002/report.md",
  "docs/readiness/INIT-MK47APP-002/decisions.md",
  "docs/readiness/INIT-MK47APP-002/evaluation.md",
  ".prayog/service-catalog-mk47app.yaml",
  ".claude/skills/run-readiness/SKILL.md",
  ".claude/skills/run-readiness/references/checks.md",
  "prayog-skills/delivery-contract.yaml",
  "prayog-skills/references/question-message.md",
  "prayog-skills/references/next-step.md",
  "prayog-skills/references/judge-context.md",
  "prayog-skills/references/assumptions.md",
  "prayog-skills/references/sources.md",
  "prayog-skills/references/escalation.md",
  "prayog-skills/references/decision-packet.md",
  "prayog-skills/references/manifest-core.md",
  "prayog-skills/references/ids.md"
 ],
 "sources": [
  {
   "artifact": "prd",
   "repo": "mk47app/mk47app-meta",
   "path": "docs/prd/INIT-MK47APP-002.md",
   "commit": "48d8b1a2daf7e34f370564e16c21ae7408041472",
   "status": "unsigned"
  },
  {
   "artifact": "prd-candidate",
   "repo": "mk47app/mk47app-meta",
   "path": "docs/prd/INIT-MK47APP-002/1.md",
   "commit": "48d8b1a2daf7e34f370564e16c21ae7408041472",
   "status": "unsigned"
  },
  {
   "artifact": "outline",
   "repo": "mk47app/mk47app-meta",
   "path": "docs/outline/INIT-MK47APP-002.md",
   "commit": "48d8b1a2daf7e34f370564e16c21ae7408041472",
   "status": "unsigned"
  }
 ],
 "callouts": [
  {
   "source": "prd",
   "what": "the promoted PRD is on the lane branch, not the integration branch",
   "effect": "this judges an unsigned draft"
  },
  {
   "source": "prd-candidate",
   "what": "the promoted candidate is on the lane branch, not the integration branch",
   "effect": "the PRD was promoted from an unsigned draft"
  },
  {
   "source": "outline",
   "what": "the outline is on the lane branch, not the integration branch, and its own check fails (borrowed-answer)",
   "effect": "no row rests on that finding, but the outline does not pass its check as it stands"
  },
  {
   "source": "decision-packet",
   "what": "packet Q50 (confirm the promotion) is recorded as the owner's, but the reply it quotes asks someone else to decide: \"i told you to decide\"",
   "effect": "the owner may not have chosen this in person; earlier questions the human handed back were recorded as acting (readiness Q14)"
  },
  {
   "source": "decision-packet",
   "what": "packet Q1 to Q49 are recorded as the owner's on one general go-ahead; each entry says it \"was not put to the owner separately\"",
   "effect": "the owner may not have seen each entry, including ASM-01 and ASM-09, which their own option says the owner sees one by one before signing"
  }
 ],
 "candidates": [
  {
   "n": 1,
   "handover": "yes",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour\"; PDC-01: \"status **assumed**\"; PDC-04: \"2 weeks in total\"; OBJ-01 to OBJ-05 carried word for word"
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
     "quote": "REQ-04: \"for no longer than 10 seconds\"; REQ-05 covers unavailable and partial, REQ-06 repeat, REQ-08 unauthorized, REQ-02 empty, REQ-03 and REQ-11 error. A part changed after the confirmation is settled by packet Q48 (refused with MSG-06 until confirmed again) and waits for the fold into REQ-07"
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
     "quote": "PDC-28 flow: \"until real shops are to be used; removed before then, not by the product in this item\"; PDC-13 flow: \"this item's records, outside the product\". The agreed terms packet Q49 has written down belong in the PDC-13 flow and wait for the fold"
    },
    "R8": {
     "verdict": "PASS",
     "quote": "ASM-15: \"overridden\" (PDC-30); ASM-01 and ASM-09: \"Decided to go on without asking anyone; no evidence either way\" (PDC-20, PDC-21); ASM-06: \"accepted-risk: Not confirmed\", with its sign (PDC-15); no assumption is open"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "open-questions: \"None. The seven found while drafting were settled in readiness (PDC-14 and PDC-22 to PDC-27)\"; the gap named in PDC-32 is answered by packet Q48"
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
     "quote": "success-measure, PDC-31: \"10 of the first 10 test offers can each be understood by a person who did not write it\"; guardrail \"no offer is longer than 40 words across all its parts\" and kill \"2 or more of the first 10 test offers\" keep the outline's words (PDC-12). Packet Q49 adds a second guardrail, 0 of the first 10 with an agreed term changed or left out, and waits for the fold"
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
     "quote": "non-goals, PDC-05: \"Adjacent live PRDs: none. There is no live PRD\"; docs/prd/ holds only this item",
     "severity": "none"
    },
    "V3": {
     "verdict": "PASS",
     "quote": "REQ-01: \"acceptable dates\" is bounded by REQ-03 and \"however many words it has\" by its own cell; no unexplained hit",
     "severity": "none"
    },
    "V4": {
     "verdict": "PASS",
     "quote": "success-measure, PDC-31 and the manifest's success.counted name the same parts; REQ-01: \"as STA-01 or STA-02 by its dates\" agrees with states. REQ-07 does not yet state the rule the manifest's review entry Q48 adopts: that is the pending fold",
     "severity": "none"
    },
    "V5": {
     "verdict": "PASS",
     "quote": "PDC-14 to PDC-31 name the outline questions they come from and PDC-32 names the promote question; every cited CAP, REQ, JRN, MSG, STA, ASM and PDC is defined; no closed OPQ is cited; prayog lint prd is clean",
     "severity": "none"
    },
    "H1": {
     "verdict": "PASS",
     "quote": "success.counted agrees with PDC-31; negative_paths CAP-01 waiting \"10 s\" agrees with REQ-04; ASM-15 \"overridden\" agrees with PDC-30; scope.later agrees with non-goals; every item below holds",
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
  "4": 0,
  "5": 0
 },
 "consistency": false,
 "folds": [],
 "regressions": [],
 "recommend": {
  "action": "handover",
  "reasons": [
   {
    "id": "1",
    "text": "the promoted PRD has no material FAIL, no Critical, and a clean lint",
    "rows": [
     "R4",
     "R15",
     "V4",
     "H1"
    ]
   },
   {
    "id": "2",
    "text": "the only answers it does not carry yet, packet Q48 and Q49, change no root, no kill assumption and nothing the outline decided, so the fold writes them in",
    "rows": [
     "R4",
     "R7b",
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
