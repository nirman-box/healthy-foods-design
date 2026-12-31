---
contract-version: "3"
skill: plan-build
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: nirman-box/healthy-foods-design
role: tech-lead
lane: plan
act: author
actor: cursor-agent
actor-type: agent
model: grok-4.7
on-behalf-of: Cursor Agent
---

# Questions — INIT-HF-001

## Q1 — Build order for INIT-HF-001 · round 1, 1 of 1

- question: Which build order should INIT-HF-001 use for wave 1?
- scenario: healthy-foods-api wave 1 provides contract CTR-01 and contract CTR-02. healthy-foods wave 1 needs those contracts and switches the screens on for users. The plan cannot pick the order without the owner.
- example: Build both wave 1 repos against the signed contracts; switch the screens on only after the API wave is live.
- recommendation: A — An API need is built against the signed contract, so the web wave can start at once. The screens switch on for users only after the API wave is live. B adds a wait the contracts do not require.
- rests-on: the API work manifest provides contract CTR-01 and contract CTR-02 [observed: healthy-foods-api docs/spec/INIT-HF-001/manifest.yaml]; the web work manifest needs those contracts [observed: healthy-foods docs/spec/INIT-HF-001/manifest.yaml]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Build both wave 1 repos against the signed contracts; switch the screens on only after the API wave is live | the screens can be built at once; users see them only after the API is live | the screen release waits for the API wave |
| **B** | Make the web wave wait to start until the API wave is built | one repo at a time | the web wave can start against the signed contracts, so this wait is avoidable |

- raiser: tech-lead
- blocks: true
- kind: plan-order
- answer: A — Build both wave 1 repos against the signed contracts; switch the screens on only after the API wave is live
- answered-by: owner
- round: 1
- applies-to: 1
- targets: P3
