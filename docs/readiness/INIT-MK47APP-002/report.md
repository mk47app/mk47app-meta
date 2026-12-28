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

# Readiness — INIT-MK47APP-002, promoted PRD, round 6

## impact

Handover **yes**. No row fails, and no answer is left to fold.

Since round 5 only the two packet answers were written in:

1. **A changed part needs a new confirmation** (PDC-33): in REQ-07, JRN-02 and the negative path.
2. **Second guardrail** (PDC-34): 0 of the first 10 test offers state an agreed term changed or left out. It is in the success measure, the data flow and the manifest.

**Before anyone signs:** the papers do not show that the owner chose the PRD's scope (see questions).

## grounding

Catalogue only; nothing here is mapped to code.

- `mk47app-console` ("Operator and admin web console") and `mk47app-api` (the backend) might care about CAP-01 to CAP-03. The impact map decides.
- The catalogue does not name offer records among the backend's subjects.
- No other live PRD exists, and no other item has a candidate in flight.

## questions

No question was asked this round. The PRD has no open question and no open assumption.

**For the owner to settle before signing.** These concern the decision packet. `prayog check resolve-decisions` passes, so its answers count as given here, and the PRD agrees with them.

- **Scope (packet Q1 and Q2).** The packet recommends A in both. Q1-A is a smaller phase: check 10 test offers outside the product and record offers in a later phase. Q2-A adds reading an offer back. Both are recorded as B, the scope the PRD has. The owner's reply adopted "every recommendation in decision-table.md", which is not in the repo, so nothing here shows that it recommended B. If the owner meant A, the item is reshaped. Round 5 did not report this.
- **Promotion (packet Q50).** Recorded as the owner's, but the reply quoted is "i told you to decide. why do you keep asking me again and again".
- **ASM-01 and ASM-09 (packet Q7 and Q8).** The option chosen says the owner sees each one separately before signing. The entries say they were not put separately.

**Still with no one named:** who sets up the test operator (ASM-15), who reads the test offers, and who removes them before real shops are used.

## eval

`prayog lint prd` on the promoted PRD: clean. Rows the fold did not touch keep round 5's verdict.

| Row | Verdict | Id and quote |
|---|---|---|
| R1 | PASS | job: "record offers that a shopper can understand and trust enough to visit the shop, and that the shop will honour"; PDC-01: "status **assumed**"; PDC-04: "2 weeks in total"; OBJ-01 to OBJ-05 carried word for word |
| R2 | PASS | CAP-01 has REQ-01 to REQ-06 and REQ-11, CAP-02 has REQ-07, CAP-03 has REQ-08 to REQ-10; every REQ cites a CAP |
| R3 | PASS | REQ-07: "if any part is changed afterwards, the operator has not confirmed until they confirm again" gives "Nothing is recorded; the operator sees MSG-06" (a test) |
| R4 | PASS | REQ-04: "for no longer than 10 seconds"; REQ-05 covers unavailable and partial, REQ-06 repeat, REQ-08 unauthorized, REQ-02 empty, REQ-03 and REQ-11 error; negative-paths REQ-07: "No agreement confirmation, or a part changed since it was given (CAP-02)" is "Refused" |
| R5 | PASS | REQ-08: "A person who is not recognised as the local operator"; constraints, PDC-30: "One test operator is set up in advance, outside this item"; "Until the test operator is set up, every attempt to record an offer is refused with MSG-07" |
| R6 | PASS | contracts: "No new boundary between services or external systems: the only parties are the local operator and the product"; what is kept is in REQ-01, REQ-05, REQ-06 and REQ-09 |
| R7 | PASS | nfr: all eight areas are specified or N/A with why; REQ-08 for security; performance: "within 10 seconds" |
| R7a | PASS | nfr Security, PDC-26: "kept as plain text exactly as stated and is never acted on as an instruction" |
| R7b | PASS | PDC-28 flow: "until real shops are to be used; removed before then, not by the product in this item"; PDC-13 flow now names "its agreed terms written down before it is stated", kept in "this item's records, outside the product" |
| R8 | PASS | ASM-15: "overridden" (PDC-30); ASM-01 and ASM-09: "Decided to go on without asking anyone; no evidence either way" (PDC-20, PDC-21); ASM-06: "accepted-risk: Not confirmed", with its sign (PDC-15); no assumption is open |
| R9 | PASS | open-questions: "None. The seven found while drafting were settled in readiness (PDC-14 and PDC-22 to PDC-27)"; PDC-32: the gap known at promotion "is closed by PDC-33" |
| R10 | PASS | non-goals, PDC-05: "reading a recorded offer back"; "Adjacent live PRDs: none. There is no live PRD" |
| R11 | PASS | REQ-01: "The offer is recorded for that shop with the parts exactly as stated"; no control, layout, storage or framework is named |
| R12 | PASS | actors: shop owner "Receives nothing from the product"; test reader "reads a copy of it outside the product"; REQ-10 covers viewing; PDC-14 covers setting up operators; nfr Migration: "there is no earlier offer record" |
| R13 | PASS | CAP-01 to CAP-03: the catalogue has an "Operator and admin web console" and a backend; the PRD leaves the choice to the impact map (seams) |
| R14 | PASS | CAP-02 lists JRN-01 and JRN-02; JRN-02 step 3: "confirms the shop's agreement again if any part changed, and asks again; they see MSG-04, then MSG-01"; CAP-01 lists JRN-01 to JRN-03; CAP-03 lists JRN-01 and JRN-04 |
| R15 | PASS | success-measure, PDC-31: "10 of the first 10 test offers can each be understood by a person who did not write it"; "no offer is longer than 40 words across all its parts" and "2 or more of the first 10 test offers" keep the outline's words (PDC-12); PDC-34 adds "0 of the first 10 test offers state an agreed term changed or left out", counted on the copies kept outside the product |
| R16 | PASS | MSG-06: "Says the offer was not recorded and to confirm the shop's agreement, once the shop has given it", which also serves a changed part (REQ-07); MSG-04 covers the wait; MSG-05 says "to try again" |
| R17 | PASS | STA-02: "today is from the start date through the end date inclusive"; lifecycle stages carried (PDC-11); "today" is the local date where the shop is (PDC-27) |
| R18 | PASS | CAP-01 to CAP-03 serve SCP-01 to SCP-03; PDC-33 tightens CAP-02 and PDC-34 adds a count, neither adds a CAP; the outline's later items are carried, among them "setting up who is a local operator (adding or removing operators)" (PDC-14) |

| Row | Verdict | Severity | Id and quote |
|---|---|---|---|
| V1 | PASS | none | REQ-07: "A confirmation counts only for the parts as they stand when it is given": a rule, not a design; the MSG rows are wording rules |
| V2 | PASS | none | non-goals, PDC-05: "Adjacent live PRDs: none. There is no live PRD"; docs/prd/ holds only this item |
| V3 | PASS | none | REQ-07: "if any part is changed afterwards" is bounded by "until they confirm again"; REQ-01: "acceptable dates" is bounded by REQ-03; no unexplained hit |
| V4 | PASS | none | REQ-07, JRN-02, the REQ-07 negative path and PDC-33 state one rule; it agrees with REQ-01: "the shop's agreement confirmed for this attempt". The second guardrail reads the same in success-measure, PDC-34, the PDC-13 data flow and the manifest |
| V5 | PASS | none | PDC-33 and PDC-34 name the owner's decision as their source, PDC-32 the promote question and the rest the outline question; every cited CAP, REQ, JRN, MSG, STA, ASM and PDC is defined; no closed OPQ is cited; prayog lint prd is clean |
| H1 | PASS | none | success.second_guardrail "0 of 10" agrees with PDC-34; the knock_on of PDC-33 (REQ-07, JRN-02) is where the prose carries it; negative_paths CAP-02 error REQ-07 agrees with negative-paths; ASM-15 "overridden" agrees with PDC-30; every item below holds |

Material FAILs: **0**. Critical: **0**. Handover: **yes**.

**Recommendation: handover**

1. The promoted PRD has no material FAIL, no Critical, and a clean lint.
2. Both answers that waited for a fold are in the text, and none is left.

**Also seen, not failing rows**

- JRN-03 step 3 says only "tries again" after a failed attempt. REQ-01 asks for the agreement "confirmed for this attempt", so a retry needs a new confirmation even when no part changed. The journey does not show it.
- MSG-06 does not say that a changed part is why the confirmation no longer counts. It does say what to do next.
- "Who set the limits" lists the numbers a bot proposed but not the second guardrail, which was also proposed for the owner.
- One manifest callout is out of date: it says the outline's own check fails with `borrowed-answer`. That check now passes.

## manifest

```json
{
 "id": "INIT-MK47APP-002",
 "stage": "promoted",
 "round": 6,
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
  },
  {
   "round": 5,
   "candidate": "promoted",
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
   "commit": "b86b590ab1b7005d0aa008201c020a22d53b4f9f",
   "status": "unsigned"
  },
  {
   "artifact": "prd-candidate",
   "repo": "mk47app/mk47app-meta",
   "path": "docs/prd/INIT-MK47APP-002/1.md",
   "commit": "b86b590ab1b7005d0aa008201c020a22d53b4f9f",
   "status": "unsigned"
  },
  {
   "artifact": "outline",
   "repo": "mk47app/mk47app-meta",
   "path": "docs/outline/INIT-MK47APP-002.md",
   "commit": "b86b590ab1b7005d0aa008201c020a22d53b4f9f",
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
   "what": "the outline is on the lane branch, not the integration branch",
   "effect": "the PRD rests on an unsigned outline"
  },
  {
   "source": "decision-packet",
   "what": "packet Q1 and Q2 (scope) recommend option A, a different scope from the PRD's; the recorded answer is B, by a general reply adopting \"every recommendation in decision-table.md\", a file kept outside the repo",
   "effect": "the papers do not show that the owner chose the scope the PRD carries; if the owner meant A, the item is reshaped"
  },
  {
   "source": "decision-packet",
   "what": "packet Q50 (confirm the promotion) is recorded as the owner's, but the reply it quotes asks someone else to decide: \"i told you to decide\"",
   "effect": "the owner may not have chosen this in person"
  },
  {
   "source": "decision-packet",
   "what": "packet Q1 to Q49 are recorded as the owner's on one general go-ahead; each entry says it \"was not put to the owner separately\"",
   "effect": "the owner may not have seen each entry, including ASM-01 and ASM-09, which Q7 and Q8 say the owner must see one by one before signing"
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
     "quote": "REQ-07: \"if any part is changed afterwards, the operator has not confirmed until they confirm again\" gives \"Nothing is recorded; the operator sees MSG-06\" (a test)"
    },
    "R4": {
     "verdict": "PASS",
     "quote": "REQ-04: \"for no longer than 10 seconds\"; REQ-05 covers unavailable and partial, REQ-06 repeat, REQ-08 unauthorized, REQ-02 empty, REQ-03 and REQ-11 error; negative-paths REQ-07: \"No agreement confirmation, or a part changed since it was given (CAP-02)\" is \"Refused\""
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
     "quote": "PDC-28 flow: \"until real shops are to be used; removed before then, not by the product in this item\"; PDC-13 flow now names \"its agreed terms written down before it is stated\", kept in \"this item's records, outside the product\""
    },
    "R8": {
     "verdict": "PASS",
     "quote": "ASM-15: \"overridden\" (PDC-30); ASM-01 and ASM-09: \"Decided to go on without asking anyone; no evidence either way\" (PDC-20, PDC-21); ASM-06: \"accepted-risk: Not confirmed\", with its sign (PDC-15); no assumption is open"
    },
    "R9": {
     "verdict": "PASS",
     "quote": "open-questions: \"None. The seven found while drafting were settled in readiness (PDC-14 and PDC-22 to PDC-27)\"; PDC-32: the gap known at promotion \"is closed by PDC-33\""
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
     "quote": "CAP-02 lists JRN-01 and JRN-02; JRN-02 step 3: \"confirms the shop's agreement again if any part changed, and asks again; they see MSG-04, then MSG-01\"; CAP-01 lists JRN-01 to JRN-03; CAP-03 lists JRN-01 and JRN-04"
    },
    "R15": {
     "verdict": "PASS",
     "quote": "success-measure, PDC-31: \"10 of the first 10 test offers can each be understood by a person who did not write it\"; \"no offer is longer than 40 words across all its parts\" and \"2 or more of the first 10 test offers\" keep the outline's words (PDC-12); PDC-34 adds \"0 of the first 10 test offers state an agreed term changed or left out\", counted on the copies kept outside the product"
    },
    "R16": {
     "verdict": "PASS",
     "quote": "MSG-06: \"Says the offer was not recorded and to confirm the shop's agreement, once the shop has given it\", which also serves a changed part (REQ-07); MSG-04 covers the wait; MSG-05 says \"to try again\""
    },
    "R17": {
     "verdict": "PASS",
     "quote": "STA-02: \"today is from the start date through the end date inclusive\"; lifecycle stages carried (PDC-11); \"today\" is the local date where the shop is (PDC-27)"
    },
    "R18": {
     "verdict": "PASS",
     "quote": "CAP-01 to CAP-03 serve SCP-01 to SCP-03; PDC-33 tightens CAP-02 and PDC-34 adds a count, neither adds a CAP; the outline's later items are carried, among them \"setting up who is a local operator (adding or removing operators)\" (PDC-14)"
    },
    "V1": {
     "verdict": "PASS",
     "quote": "REQ-07: \"A confirmation counts only for the parts as they stand when it is given\": a rule, not a design; the MSG rows are wording rules",
     "severity": "none"
    },
    "V2": {
     "verdict": "PASS",
     "quote": "non-goals, PDC-05: \"Adjacent live PRDs: none. There is no live PRD\"; docs/prd/ holds only this item",
     "severity": "none"
    },
    "V3": {
     "verdict": "PASS",
     "quote": "REQ-07: \"if any part is changed afterwards\" is bounded by \"until they confirm again\"; REQ-01: \"acceptable dates\" is bounded by REQ-03; no unexplained hit",
     "severity": "none"
    },
    "V4": {
     "verdict": "PASS",
     "quote": "REQ-07, JRN-02, the REQ-07 negative path and PDC-33 state one rule; it agrees with REQ-01: \"the shop's agreement confirmed for this attempt\". The second guardrail reads the same in success-measure, PDC-34, the PDC-13 data flow and the manifest",
     "severity": "none"
    },
    "V5": {
     "verdict": "PASS",
     "quote": "PDC-33 and PDC-34 name the owner's decision as their source, PDC-32 the promote question and the rest the outline question; every cited CAP, REQ, JRN, MSG, STA, ASM and PDC is defined; no closed OPQ is cited; prayog lint prd is clean",
     "severity": "none"
    },
    "H1": {
     "verdict": "PASS",
     "quote": "success.second_guardrail \"0 of 10\" agrees with PDC-34; the knock_on of PDC-33 (REQ-07, JRN-02) is where the prose carries it; negative_paths CAP-02 error REQ-07 agrees with negative-paths; ASM-15 \"overridden\" agrees with PDC-30; every item below holds",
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
     "quote": "REQ-09: \"who\" is the identity of the one test operator, never a real person's name"
    },
    {
     "data": "a copy of each of the first 10 test offers' wording, its agreed terms written down before it is stated, and what the reader said about it (test data only; the reader is not named or described)",
     "to": "this item's records, outside the product",
     "holds": true,
     "prose_id": "PDC-13",
     "quote": "kept in this item's records with no reader named or described; the agreed terms are test data, as PDC-34 needs"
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
  "5": 0,
  "6": 0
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
    "text": "both answers that waited for a fold are now in the text: PDC-33 in REQ-07 and JRN-02, PDC-34 in the success measure and its data flow; no answer is left to fold",
    "rows": [
     "R3",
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
