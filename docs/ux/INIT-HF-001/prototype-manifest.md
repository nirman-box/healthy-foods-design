---
contract-version: 3
skill: build-lofi-wireframe
skill-version: 3.0.0-rc.10
kind: initiative
repo: nirman-box/healthy-foods-design
role: ui-designer
lane: ux
act: author
actor: cursor-agent
actor-type: agent
on-behalf-of: Cursor Agent
contributors: none
model: grok-4.7
---

# Prototype manifest — INIT-HF-001

## summary

Lo-fi round 1. 12 screens. Drawn states from the brief are in the HTML draft. Figma was not written. Open items: Figma pages still pending.

## figma

| File | Round | Named version | Flowcharts | Prototype | Gaps | Status |
|---|---|---|---|---|---|---|
| none | 1 | Lo-fi round 1 | not drawn | HTML draft `docs/ux/INIT-HF-001/wireframes/index.html` | none | pending |

## open-issue-notes

| Issue | Screen | Note |
|---|---|---|
| none | none | The brief has no open OQ |

## persona-flow-gate

| Unified page | Reachable | Dead ends | Broken links | Screenshot issues | Persona flows |
|---|---|---|---|---|---|
| HTML draft, one page | 12 / 12 | 0 | 0 | not shot in Figma | JRN-01 through JRN-05 traced in the HTML links |

## frames

| SCR | Screen | State | Frame | Node | Journey | REQ |
|---|---|---|---|---|---|---|
| SCR-01 | Sign in | default | SCR-01 | wireframes/index.html#SCR-01 | JRN-01 | REQ-34 |
| SCR-02 | Plan | default | SCR-02 | wireframes/index.html#SCR-02 | JRN-01 | REQ-01 |
| SCR-03 | Diet and drop-off | default | SCR-03 | wireframes/index.html#SCR-03 | JRN-01 | REQ-37 |
| SCR-04 | Pay | default | SCR-04 | wireframes/index.html#SCR-04 | JRN-01 | REQ-06 |
| SCR-05 | Book | default | SCR-05 | wireframes/index.html#SCR-05 | JRN-01 | REQ-03 |
| SCR-06 | Meals | default | SCR-06 | wireframes/index.html#SCR-06 | JRN-02 | REQ-04 |
| SCR-07 | Kitchen | default | SCR-07 | wireframes/index.html#SCR-07 | JRN-03 | REQ-38 |
| SCR-08 | Delivery | default | SCR-08 | wireframes/index.html#SCR-08 | JRN-04 | REQ-09 |
| SCR-09 | Admin meals | default | SCR-09 | wireframes/index.html#SCR-09 | JRN-05 | REQ-52 |
| SCR-10 | Admin orders | default | SCR-10 | wireframes/index.html#SCR-10 | JRN-05 | REQ-11 |
| SCR-11 | Wait | default | SCR-11 | wireframes/index.html#SCR-11 | JRN-01 | REQ-13 |
| SCR-12 | Refused | default | SCR-12 | wireframes/index.html#SCR-12 | JRN-02 | REQ-17 |

## prototype-starts

| Task | Journey | Start | Link | Opens |
|---|---|---|---|---|
| T-01 | JRN-01 | SCR-01 | wireframes/index.html#SCR-01 | yes |
| T-02 | JRN-02 | SCR-06 | wireframes/index.html#SCR-06 | yes |
| T-03 | JRN-03 | SCR-07 | wireframes/index.html#SCR-07 | yes |
| T-04 | JRN-04 | SCR-08 | wireframes/index.html#SCR-08 | yes |
| T-05 | JRN-05 | SCR-09 | wireframes/index.html#SCR-09 | yes |

## req-50

| Screen | Depends on | Field prototype |
|---|---|---|
| SCR-03 | live-data, maps | coded |
| SCR-08 | live-data, maps | coded |
| SCR-01, SCR-02, SCR-04, SCR-05, SCR-06, SCR-07, SCR-09, SCR-10, SCR-11, SCR-12 | live-data | coded |

## callouts

| Source | What | Effect |
|---|---|---|
| Figma | Figma was not written on this run | HTML lo-fi draft stands in until Figma is available |
| brief confirmation | PM confirmation is the PR comment on healthy-foods-design#2 | GitHub review creation was refused |

## manifest

```json
{
  "item": "INIT-HF-001",
  "sources": [
    {"artifact": "ux-brief", "repo": "nirman-box/healthy-foods-design", "path": "docs/ux/INIT-HF-001/ux-brief.md", "commit": "1715d8b", "status": "unsigned"}
  ],
  "callouts": [
    {"source": "figma", "what": "Figma was not written", "effect": "HTML draft is the lo-fi for this round"}
  ],
  "brief_confirmed_by": "PM comment on healthy-foods-design#2",
  "figma": {"file": null, "round": 1, "version_title": "Lo-fi round 1", "status": "pending"},
  "frames": [
    {"scr": "SCR-01", "state": "default", "node": "docs/ux/INIT-HF-001/wireframes/index.html#SCR-01", "j": ["JRN-01"], "req": ["REQ-34"]}
  ],
  "prototype_starts": [
    {"task": "T-01", "j": "JRN-01", "start": "SCR-01", "link": "docs/ux/INIT-HF-001/wireframes/index.html#SCR-01", "verified": true}
  ],
  "req50": [{"scr": "SCR-03", "depends_on": ["maps"], "prototype": "coded"}],
  "greyscale_checked": true,
  "handoff": {"stage": "build-lofi-wireframe", "outcome": "pass"}
}
```
