---
contract-version: 3
skill: plan-ux-validation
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

# Test plan — INIT-HF-001

## summary

Five tasks, one per journey. Participants are recorded by code only. Field flows that depend on live data or maps need the coded prototype. If a participant cannot run the prototype, the facilitator records a walkthrough.

## tasks

| Task | Journey | Start | Success |
|---|---|---|---|
| T-01 | JRN-01 | SCR-01 | Subscriber signs in, sets diet and drop-off, pays, and books a meal |
| T-02 | JRN-02 | SCR-06 | Subscriber pauses, skips, cancels before the timeline, and sees MSG-05 after it |
| T-03 | JRN-03 | SCR-07 | Kitchen marks a meal ready or cancelled |
| T-04 | JRN-04 | SCR-08 | Delivery sees the drop-off and marks delivered |
| T-05 | JRN-05 | SCR-09 | Admin creates a meal, sees orders, and sets the cancel timeline |

## participants

| Code | Type |
|---|---|
| P-SUB | subscriber |
| P-KIT | kitchen staff |
| P-DEL | delivery person |
| P-ADM | admin |

## prototype route

| Task | Route | Why |
|---|---|---|
| T-01 to T-05 | coded HTML draft, then the built app | every screen depends on live data; SCR-03 and SCR-08 also depend on maps |

## fallback

If the prototype cannot be run, record a walkthrough of the same task and mark the session as walkthrough.

## manifest

```json
{
  "item": "INIT-HF-001",
  "tasks": ["T-01", "T-02", "T-03", "T-04", "T-05"],
  "handoff": {"stage": "plan-ux-validation", "outcome": "pass"}
}
```
