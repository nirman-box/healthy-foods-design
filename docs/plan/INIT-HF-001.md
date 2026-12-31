---
contract-version: 3
skill: plan-build
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: nirman-box/healthy-foods-design
role: tech-lead
lane: plan
act: author
actor: cursor-agent
actor-type: agent
on-behalf-of: Cursor Agent
contributors: none
model: grok-4.7
---

# Plan — INIT-HF-001

## summary

healthy-foods-api wave 1 and healthy-foods wave 1 both start against the signed contracts. The screens switch on for users only after the API wave is live. The critical path is the API wave, then the web wave switch-on. No repo is waiting.

Round 2 adds wave 2. The API wave lands resume, signup role, session email, and meal status lists. The web wave lands the visual system, Resume, and the admin account form. The web wave waits for the API wave.

Round 3 adds wave 3. The API wave lists the catalog, stores meal photo, kcal, price, and diet tag, and keeps empty-state text off a non-empty kitchen or delivery list. The web wave finishes the food-app screens, routes each role after sign-in, and refuses admin to a subscriber. The web wave waits for the API wave.

## order

1. healthy-foods-api wave 1 builds the pay and meal routes and provides contract CTR-01 and contract CTR-02.
2. healthy-foods wave 1 builds the screens against those signed contracts. It switches the screens on for users after the API wave is live.
3. healthy-foods-api wave 2 adds resume, keeps the requested signup role, puts email on the session token, and keeps ready and delivered meals on the kitchen and delivery lists.
4. healthy-foods wave 2 restyles the screens and adds Resume and the admin account form after the API wave 2 routes exist.
5. healthy-foods-api wave 3 lists the catalog, stores meal photo, kcal, price, and diet tag, and returns kitchen and delivery lists without an empty-state sentence when a meal is present.
6. healthy-foods wave 3 finishes every screen, routes by role after sign-in, and refuses admin to a subscriber after the API wave 3 routes exist.

## waits

The web wave can start against the signed contracts. It waits to switch the screens on until healthy-foods-api wave 1 is live.

## waiting

None. Both impacted repos have signed specs.

## callouts

None.

## manifest

```json
{
  "item": "INIT-HF-001",
  "sources": [
    {"artifact": "solution", "repo": "nirman-box/healthy-foods-design", "path": "docs/solution/INIT-HF-001.md", "commit": "6f50e1d520055bddbfca6e439ce2aff39abe99e7", "status": "signed"},
    {"artifact": "work-manifest", "repo": "nirman-box/healthy-foods", "path": "docs/spec/INIT-HF-001/manifest.yaml", "commit": "5dade5abe2e85f94510c47fbe423e7e6c3cc365e", "status": "signed"},
    {"artifact": "work-manifest", "repo": "nirman-box/healthy-foods-api", "path": "docs/spec/INIT-HF-001/manifest.yaml", "commit": "73b3e120e2c2f74f80e490d3c14c7154d435e349", "status": "signed"}
  ],
  "callouts": [],
  "read": [
    "docs/solution/INIT-HF-001.md",
    "docs/impact/INIT-HF-001.md",
    "../healthy-foods/docs/spec/INIT-HF-001/manifest.yaml",
    "../healthy-foods-api/docs/spec/INIT-HF-001/manifest.yaml",
    "docs/plan/INIT-HF-001-questions.md"
  ],
  "code_access": ["workspace"],
  "covers": ["healthy-foods-api", "healthy-foods"],
  "waiting": [],
  "order": [
    {"repo": "healthy-foods-api", "wave": 1},
    {"repo": "healthy-foods", "wave": 1, "enables": ["subscriber, kitchen, delivery, and admin screens"], "after": [{"repo": "healthy-foods-api", "wave": 1}]}
  ],
  "critical_path": ["healthy-foods-api W1", "healthy-foods W1"],
  "handoff": {"stage": "plan-build", "outcome": "pass"}
}
```
