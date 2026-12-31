---
contract-version: 3
skill: write-ux-brief
skill-version: 3.0.0-rc.10
kind: initiative
repo: nirman-box/healthy-foods-design
role: ux-researcher
lane: ux
act: author
actor: cursor-agent
actor-type: agent
on-behalf-of: Cursor Agent
contributors: none
model: grok-4.7
---

# UX brief — INIT-HF-001

## summary

Subscriber, kitchen staff, delivery person, and admin use five journeys. The brief names 12 screens. No open question remains: the signed PRD settles sign-in, drop-off, meals, payment, and the meal lifecycle. Figma is not connected on this run, so the journey flows are Mermaid in this brief. Lo-fi waits for the PM confirmation of this screen list.

## sources-read

| Source | Path | Commit | Status |
|---|---|---|---|
| PRD | healthy-foods-meta `docs/prd/INIT-HF-001.md` | `654e750b4f647ac1db49db26d15a1378a28f16ec` | signed |

## actors

| Actor | Goal | Roles / permissions | Source |
|---|---|---|---|
| Subscriber | Start a repeating plan, pay, book, pause, skip, and cancel | Acts only on their own plan and meals | PRD actors, JRN-01, JRN-02 |
| Kitchen staff | See the meal and slot, mark ready or cancelled | Added by admin; cannot deliver or admin | PRD JRN-03 |
| Delivery person | See the ready meal and drop-off, mark delivered | Added by admin; cannot mark ready | PRD JRN-04 |
| Admin | Create and remove meals, track orders, payments, metrics, and the cancel timeline | First sign-up becomes admin | PRD JRN-05 |

## journeys-and-requirements

| Journey | Steps | UI REQ |
|---|---|---|
| JRN-01 | Sign in → SCR-01. Start plan → SCR-02. Diet and drop-off → SCR-03. Pay → SCR-04. Book meal → SCR-05. | REQ-34, REQ-01, REQ-44, REQ-37, REQ-06, REQ-03 |
| JRN-02 | Pause, skip, cancel, and see lifecycle → SCR-06. After the timeline, SCR-06 shows MSG-05. | REQ-02, REQ-43, REQ-04, REQ-05, REQ-39 |
| JRN-03 | Kitchen signs in → SCR-01. Opens meals → SCR-07. Marks ready or cancelled → SCR-07. | REQ-35, REQ-38, REQ-08, REQ-33 |
| JRN-04 | Delivery signs in → SCR-01. Opens ready meals and drop-off → SCR-08. Marks delivered → SCR-08. | REQ-35, REQ-37, REQ-09 |
| JRN-05 | First sign-up becomes admin → SCR-01. Meals → SCR-09. Orders, payments, metrics, timeline → SCR-10. | REQ-36, REQ-52, REQ-53, REQ-54, REQ-11, REQ-41, REQ-42, REQ-40 |

| REQ | UI | Why |
|---|---|---|
| REQ-01 | yes | Subscriber sees the plan they started |
| REQ-02 | yes | Subscriber sees the plan paused |
| REQ-03 | yes | Subscriber sees the meal and slot booked |
| REQ-04 | yes | Subscriber sees the meal cancelled |
| REQ-05 | yes | Subscriber sees MSG-05 |
| REQ-06 | yes | Subscriber sees payment accepted |
| REQ-07 | yes | Subscriber sees MSG-06 |
| REQ-08 | yes | Kitchen sees ready |
| REQ-09 | yes | Delivery sees delivered |
| REQ-10 | no | Miss is on the meal booking record, not a separate screen action |
| REQ-11 | yes | Admin sees every order status |
| REQ-12 | no | Count lands on the booking record |
| REQ-13 | yes | Subscriber sees MSG-11 then MSG-12 |
| REQ-14 | yes | Kitchen sees MSG-07 |
| REQ-15 | yes | Delivery sees MSG-08 |
| REQ-16 | yes | Admin sees MSG-09 |
| REQ-17 | yes | Unauthorized actor sees MSG-10 |
| REQ-18 | yes | Subscriber sees MSG-12 and can retry |
| REQ-19 | yes | Subscriber sees MSG-12 |
| REQ-20 | yes | Subscriber sees MSG-11 |
| REQ-21 | yes | Subscriber sees MSG-11 then MSG-06 |
| REQ-22 | yes | Kitchen sees MSG-12 |
| REQ-23 | yes | Kitchen sees MSG-11 |
| REQ-24 | yes | Delivery sees MSG-12 |
| REQ-25 | yes | Delivery sees MSG-11 |
| REQ-26 | yes | Admin sees MSG-12 |
| REQ-27 | yes | Admin sees MSG-11 |
| REQ-28 | yes | Unauthorized book or cancel sees MSG-10 |
| REQ-29 | yes | Unauthorized pay sees MSG-10 |
| REQ-30 | yes | Non-kitchen mark sees MSG-10 |
| REQ-31 | yes | Non-delivery mark sees MSG-10 |
| REQ-32 | yes | Non-admin order read sees MSG-10 |
| REQ-33 | yes | Kitchen sees cancelled |
| REQ-34 | yes | Subscriber sees they are signed in |
| REQ-35 | yes | Kitchen or delivery sees they are signed in |
| REQ-36 | yes | First sign-up sees they are admin |
| REQ-37 | yes | Subscriber and delivery see address and pin |
| REQ-38 | yes | Kitchen sees meal and slot |
| REQ-39 | yes | Subscriber sees lifecycle state |
| REQ-40 | yes | Admin sets the cancel timeline |
| REQ-41 | yes | Admin sees payments and subscriptions |
| REQ-42 | yes | Admin sees sliced metrics |
| REQ-43 | yes | Subscriber sees the week skipped |
| REQ-44 | yes | Subscriber sees the diet profile |
| REQ-45 | yes | Subscriber sees MSG-14 |
| REQ-46 | yes | Failed sign-in shows MSG-13 |
| REQ-47 | yes | Admin sees count catch-up pending |
| REQ-48 | yes | Subscriber sees MSG-06 and admin sees the mismatch |
| REQ-49 | yes | Delivery still sees MSG-08 until the ready meal appears |
| REQ-50 | no | Handover without a delivered mark stays on the booking record |
| REQ-51 | yes | Admin sees which counts are missing |
| REQ-52 | yes | Admin sees the meal they created |
| REQ-53 | yes | Admin sees MSG-15 |
| REQ-54 | yes | Admin sees transfer confirmed |
| REQ-55 | yes | Non-admin meal create sees MSG-10 |
| REQ-56 | yes | Admin sees MSG-16 |
| REQ-57 | yes | Admin sees MSG-12 |
| REQ-58 | yes | Admin sees MSG-11 |

## flows-and-ia

Customer Journey Flowcharts: not drawn — Figma unavailable on this run. Gaps & Assumptions: no open OQ; the same Figma gap is the callout.

```mermaid
flowchart TD
  A[SCR-01 Sign in] --> B[SCR-02 Plan]
  B --> C[SCR-03 Diet and drop-off]
  C --> D[SCR-04 Pay]
  D --> E[SCR-05 Book meal]
```

```mermaid
flowchart TD
  A[SCR-06 Plan meals] --> B[Pause or skip]
  A --> C[Cancel before timeline]
  A --> D[Cancel after timeline shows MSG-05]
  A --> E[See lifecycle]
```

```mermaid
flowchart TD
  A[SCR-01 Sign in] --> B[SCR-07 Kitchen meals]
  B --> C[Mark ready]
  B --> D[Mark cancelled]
```

```mermaid
flowchart TD
  A[SCR-01 Sign in] --> B[SCR-08 Ready meals and drop-off]
  B --> C[Mark delivered]
```

```mermaid
flowchart TD
  A[SCR-01 Sign in] --> B[SCR-09 Admin meals]
  A --> C[SCR-10 Orders payments metrics timeline]
  B --> D[Create or remove meal]
  D --> E[Confirm transfer]
```

Information architecture: Sign-in leads to the role home. Subscriber: plan, diet and drop-off, pay, book, meal actions. Kitchen: meal list. Delivery: ready list and drop-off. Admin: meals, orders, payments, metrics, cancel timeline.

## screen-inventory

| SCR | Screen | Reached from | Journey | REQ | Depends on |
|---|---|---|---|---|---|
| SCR-01 | Sign in and sign up | Start | JRN-01 | REQ-34 | live-data |
| SCR-02 | Subscriber plan | SCR-01 | JRN-01 | REQ-01 | live-data |
| SCR-03 | Diet and drop-off | SCR-02 | JRN-01 | REQ-37 | live-data, maps |
| SCR-04 | Pay | SCR-03 | JRN-01 | REQ-06 | live-data |
| SCR-05 | Book a meal | SCR-04 | JRN-01 | REQ-03 | live-data |
| SCR-06 | Pause, skip, cancel, lifecycle | SCR-02 | JRN-02 | REQ-04 | live-data |
| SCR-07 | Kitchen meals | SCR-01 | JRN-03 | REQ-38 | live-data |
| SCR-08 | Delivery ready meals | SCR-01 | JRN-04 | REQ-09 | live-data, maps |
| SCR-09 | Admin meals | SCR-01 | JRN-05 | REQ-52 | live-data |
| SCR-10 | Admin orders, payments, metrics, timeline | SCR-01 | JRN-05 | REQ-11 | live-data |
| SCR-11 | Wait and failure messages | Any save, mark, or pay | JRN-01 | REQ-13 | live-data |
| SCR-12 | Unauthorized refusal | Any role action | JRN-02 | REQ-17 | live-data |

## state-matrix

| SCR | loading | empty | error | stale | offline | permission |
|---|---|---|---|---|---|---|
| SCR-01 | drawn | n/a: sign-in has no list | drawn | n/a: sign-in is not a cached list | drawn | drawn |
| SCR-02 | drawn | drawn | drawn | drawn | drawn | drawn |
| SCR-03 | drawn | drawn | drawn | drawn | drawn | drawn |
| SCR-04 | drawn | drawn | drawn | n/a: pay is a single action | drawn | drawn |
| SCR-05 | drawn | drawn | drawn | drawn | drawn | drawn |
| SCR-06 | drawn | drawn | drawn | drawn | drawn | drawn |
| SCR-07 | drawn | drawn | drawn | drawn | drawn | drawn |
| SCR-08 | drawn | drawn | drawn | drawn | drawn | drawn |
| SCR-09 | drawn | drawn | drawn | drawn | drawn | drawn |
| SCR-10 | drawn | drawn | drawn | drawn | drawn | drawn |
| SCR-11 | drawn | n/a: message state, not a list | drawn | n/a: message is current | drawn | drawn |
| SCR-12 | n/a: refusal is immediate | n/a: refusal is not a list | drawn | n/a: refusal is current | n/a: refusal does not wait on a list | drawn |

## open-questions

| OQ | Question | Proposed | Owner | Blocks | Required-by | Default |
|---|---|---|---|---|---|---|
| none | The signed PRD leaves no open product question | false | product-manager | false | lo-fi | none |

## callouts

| Source | What | Effect |
|---|---|---|
| Figma | Figma is not connected on this run | Journey flows are Mermaid here; Figma pages are added before hi-fi |
| Round 2 UI | The Delphi panel converged a visual system | See hi-fi direction below and `docs/ux/INIT-HF-001/delphi-ui-panel.md` |

## hi-fi-direction

Round 2 visual system, from the Delphi panel in `docs/ux/INIT-HF-001/delphi-ui-panel.md`:

- Brand green `#0f7a4a`, warm accent `#e85d04`, page `#f6f3ee`, white cards.
- Shared header. Plan, meals, pay, admin, sign-in, and sign-up use the same card and button style.
- Resume sits beside Pause. Admin can add a kitchen or delivery account.
- Kitchen and delivery keep the meal status on the list after the mark.
- WCAG AA contrast on the green buttons. Meal names stand in for photos.

Round 3, scored on the finished screens:

- Brand mark in the header. Sign-in and sign-up use a split food panel.
- Menu, kitchen, and admin meal cards show a photo, kcal, price, and diet tag.
- Subscriber screens use a mobile bottom tab bar.
- Kitchen and delivery land on their own screens after sign-in.
- A subscriber opening admin sees “Admin is only for admin accounts.”

## manifest

```json
{
  "item": "INIT-HF-001",
  "sources": [
    {"artifact": "prd", "repo": "nirman-box/healthy-foods-meta", "path": "docs/prd/INIT-HF-001.md", "commit": "654e750b4f647ac1db49db26d15a1378a28f16ec", "status": "signed"}
  ],
  "callouts": [
    {"source": "figma", "what": "Figma is not connected on this run", "effect": "journey flows are Mermaid in this brief"}
  ],
  "actors": ["subscriber", "kitchen staff", "delivery person", "admin"],
  "journeys": [
    {"id": "JRN-01", "screens": ["SCR-01", "SCR-02", "SCR-03", "SCR-04", "SCR-05"]},
    {"id": "JRN-02", "screens": ["SCR-06"]},
    {"id": "JRN-03", "screens": ["SCR-01", "SCR-07"]},
    {"id": "JRN-04", "screens": ["SCR-01", "SCR-08"]},
    {"id": "JRN-05", "screens": ["SCR-01", "SCR-09", "SCR-10"]}
  ],
  "ui_requirements": ["REQ-01", "REQ-02", "REQ-03", "REQ-04", "REQ-05", "REQ-06", "REQ-07", "REQ-08", "REQ-09", "REQ-11", "REQ-13", "REQ-14", "REQ-15", "REQ-16", "REQ-17", "REQ-18", "REQ-19", "REQ-20", "REQ-21", "REQ-22", "REQ-23", "REQ-24", "REQ-25", "REQ-26", "REQ-27", "REQ-28", "REQ-29", "REQ-30", "REQ-31", "REQ-32", "REQ-33", "REQ-34", "REQ-35", "REQ-36", "REQ-37", "REQ-38", "REQ-39", "REQ-40", "REQ-41", "REQ-42", "REQ-43", "REQ-44", "REQ-45", "REQ-46", "REQ-47", "REQ-48", "REQ-49", "REQ-51", "REQ-52", "REQ-53", "REQ-54", "REQ-55", "REQ-56", "REQ-57", "REQ-58"],
  "non_ui_requirements": [
    {"id": "REQ-10", "why": "the miss is visible on the meal booking record"},
    {"id": "REQ-12", "why": "counts land on the meal booking record"},
    {"id": "REQ-50", "why": "a handover without a delivered mark stays on the booking record"}
  ],
  "screens": [
    {"id": "SCR-01", "name": "Sign in and sign up", "j": ["JRN-01"], "req": ["REQ-34"], "depends_on": ["live-data"], "states": {"loading": "drawn", "empty": "n/a: sign-in has no list", "error": "drawn", "stale": "n/a: sign-in is not a cached list", "offline": "drawn", "permission": "drawn"}},
    {"id": "SCR-02", "name": "Subscriber plan", "j": ["JRN-01"], "req": ["REQ-01"], "depends_on": ["live-data"], "states": {"loading": "drawn", "empty": "drawn", "error": "drawn", "stale": "drawn", "offline": "drawn", "permission": "drawn"}},
    {"id": "SCR-03", "name": "Diet and drop-off", "j": ["JRN-01"], "req": ["REQ-37"], "depends_on": ["live-data", "maps"], "states": {"loading": "drawn", "empty": "drawn", "error": "drawn", "stale": "drawn", "offline": "drawn", "permission": "drawn"}},
    {"id": "SCR-04", "name": "Pay", "j": ["JRN-01"], "req": ["REQ-06"], "depends_on": ["live-data"], "states": {"loading": "drawn", "empty": "drawn", "error": "drawn", "stale": "n/a: pay is a single action", "offline": "drawn", "permission": "drawn"}},
    {"id": "SCR-05", "name": "Book a meal", "j": ["JRN-01"], "req": ["REQ-03"], "depends_on": ["live-data"], "states": {"loading": "drawn", "empty": "drawn", "error": "drawn", "stale": "drawn", "offline": "drawn", "permission": "drawn"}},
    {"id": "SCR-06", "name": "Pause, skip, cancel, lifecycle", "j": ["JRN-02"], "req": ["REQ-04"], "depends_on": ["live-data"], "states": {"loading": "drawn", "empty": "drawn", "error": "drawn", "stale": "drawn", "offline": "drawn", "permission": "drawn"}},
    {"id": "SCR-07", "name": "Kitchen meals", "j": ["JRN-03"], "req": ["REQ-38"], "depends_on": ["live-data"], "states": {"loading": "drawn", "empty": "drawn", "error": "drawn", "stale": "drawn", "offline": "drawn", "permission": "drawn"}},
    {"id": "SCR-08", "name": "Delivery ready meals", "j": ["JRN-04"], "req": ["REQ-09"], "depends_on": ["live-data", "maps"], "states": {"loading": "drawn", "empty": "drawn", "error": "drawn", "stale": "drawn", "offline": "drawn", "permission": "drawn"}},
    {"id": "SCR-09", "name": "Admin meals", "j": ["JRN-05"], "req": ["REQ-52"], "depends_on": ["live-data"], "states": {"loading": "drawn", "empty": "drawn", "error": "drawn", "stale": "drawn", "offline": "drawn", "permission": "drawn"}},
    {"id": "SCR-10", "name": "Admin orders, payments, metrics, timeline", "j": ["JRN-05"], "req": ["REQ-11"], "depends_on": ["live-data"], "states": {"loading": "drawn", "empty": "drawn", "error": "drawn", "stale": "drawn", "offline": "drawn", "permission": "drawn"}},
    {"id": "SCR-11", "name": "Wait and failure messages", "j": ["JRN-01"], "req": ["REQ-13"], "depends_on": ["live-data"], "states": {"loading": "drawn", "empty": "n/a: message state, not a list", "error": "drawn", "stale": "n/a: message is current", "offline": "drawn", "permission": "drawn"}},
    {"id": "SCR-12", "name": "Unauthorized refusal", "j": ["JRN-02"], "req": ["REQ-17"], "depends_on": ["live-data"], "states": {"loading": "n/a: refusal is immediate", "empty": "n/a: refusal is not a list", "error": "drawn", "stale": "n/a: refusal is current", "offline": "n/a: refusal does not wait on a list", "permission": "drawn"}}
  ],
  "figjam": null,
  "open_questions": [],
  "brief_confirmed": false,
  "handoff": {"stage": "write-ux-brief", "outcome": "pass"}
}
```
