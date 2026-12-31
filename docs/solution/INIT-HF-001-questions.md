---
contract-version: "3"
skill: write-solution
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: nirman-box/healthy-foods-design
role: tech-lead
lane: solution
act: author
actor: cursor-agent
actor-type: agent
model: grok-4.7
on-behalf-of: Cursor Agent
---

# Questions — INIT-HF-001

## Q1 — How contract CTR-01 reaches the screens · round 1, 1 of 2

- question: How does contract CTR-01, take payment for the repeating plan, reach healthy-foods?
- scenario: INIT-HF-001 needs a subscriber to pay through Razorpay and see payment accepted (requirement REQ-06). Razorpay is the gateway and is not a programme repo. healthy-foods-api holds the plan and the meal booking record. The solution cannot pick the rollout without the owner.
- example: healthy-foods-api publishes payment accepted or failed first; healthy-foods builds the pay screen against those operations; Razorpay stays the gateway; a failed pay leaves the plan unpaid.
- recommendation: A — Requirement REQ-06 and product decision PDC-23 keep payment details in the application and leave the plan unpaid when pay fails. A lets the API record that result before the screens show it. B puts payment in the browser. C skips a stub the screens can build against.
- rests-on: contract CTR-01 names Razorpay as the gateway and healthy-foods as the consumer [observed: docs/prd/INIT-HF-001.md]; healthy-foods-api is the only programme repo that holds plan and booking records [observed: docs/impact/INIT-HF-001.md]; Razorpay is not a programme repo [observed: .prayog/programme.json]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | healthy-foods-api publishes the payment operations first; healthy-foods builds the pay screen against those operations; Razorpay stays the gateway | the plan stays unpaid until the API records acceptance; the screens never hold raw payment details | the pay screen waits until the API operations exist |
| **B** | healthy-foods calls Razorpay from the browser and tells the API afterwards | the screen can start without waiting for the API | payment details can leave the application, against product decision PDC-23 |
| **C** | both repos ship payment together in one release with no stub | one cutover | a failed pay cannot be tried on a stub before the screens exist |

- raiser: tech-lead
- blocks: true
- kind: rollout
- answer: healthy-foods-api publishes the payment operations first; healthy-foods builds the pay screen against those operations; Razorpay stays the gateway
- answered-by: owner
- round: 1
- applies-to: 1
- targets: D7

## Q2 — How contract CTR-02 reaches the screens · round 1, 2 of 2

- question: How does contract CTR-02, record booked, ready, cancelled, and delivered, reach healthy-foods?
- scenario: INIT-HF-001 needs the meal booking record to hold booked, ready, cancelled, and delivered, and the screens to show those states (requirement REQ-12, requirement REQ-09, requirement REQ-11). healthy-foods-api owns the record. The solution cannot pick the rollout without the owner.
- example: healthy-foods-api publishes booked, ready, cancelled, and delivered first; healthy-foods builds the screens against those operations; records are not deleted.
- recommendation: A — Requirement REQ-12 puts the counts in the meal booking record on the API, and admin, kitchen, and delivery must see the same states. A keeps one record. B splits the record. C skips a stub the screens can build against.
- rests-on: contract CTR-02 names healthy-foods-api as provider and healthy-foods as consumer [observed: docs/prd/INIT-HF-001.md]; the impact map has both repos in [observed: docs/impact/INIT-HF-001.md]; the API today mounts /api/v1 with no meal routes [observed: healthy-foods-api src/app.py]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | healthy-foods-api publishes the booking operations first; healthy-foods builds kitchen, delivery, subscriber, and admin screens against those operations | every screen reads the same record; records are not deleted | the screens wait until the API operations exist |
| **B** | healthy-foods keeps its own booking copy and syncs later | screens can start alone | two records can disagree on booked versus delivered |
| **C** | both repos ship the booking record together with no stub | one cutover | kitchen and delivery cannot be tried against a stub |

- raiser: tech-lead
- blocks: true
- kind: rollout
- answer: healthy-foods-api publishes the booking operations first; healthy-foods builds kitchen, delivery, subscriber, and admin screens against those operations
- answered-by: owner
- round: 1
- applies-to: 1
- targets: D7

## Q3 — Which solution candidate to promote · round 2, 1 of 1

- question: Which solution candidate for INIT-HF-001 goes on as the promoted solution?
- scenario: Candidate 1 passed its review. Candidate 2 is the red team's no-rival record, so there is one candidate to promote. The owner chooses whether candidate 1 becomes the promoted solution.
- example: Promote candidate 1. healthy-foods-api owns payment acceptance and the meal booking record; healthy-foods shows the screens.
- recommendation: A — Candidate 1 is the only candidate, and its review passed. Candidate 2 found no stronger shape. Sending it back would delay contract CTR-01 and contract CTR-02 with no stronger design.
- rests-on: candidate 1 review passed [observed: docs/solution/INIT-HF-001-review.md]; candidate 2 is a no-rival record [observed: docs/solution/INIT-HF-001/2.md]; the signed PRD names contract CTR-01 and contract CTR-02 [observed: docs/prd/INIT-HF-001.md]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Promote candidate 1: healthy-foods-api owns payment acceptance and the meal booking record; healthy-foods shows the screens | requirement REQ-06, requirement REQ-07, and requirement REQ-12 stay on one record owner | the screens wait until the API operations exist |
| **B** | Do not promote candidate 1; send the solution back for another candidate | a later design could move a record | candidate 2 found no stronger shape, and a return delays the contract lane |

- raiser: tech-lead
- blocks: true
- kind: solution-choice
- answer: Promote candidate 1. healthy-foods-api owns payment acceptance and the meal booking record; healthy-foods shows the screens.
- answered-by: owner
- round: 2
- applies-to: 1
- targets: SLD-01
