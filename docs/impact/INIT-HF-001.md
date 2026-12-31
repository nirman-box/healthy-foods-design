---
contract-version: 3
skill: map-impact
skill-version: 3.0.0-rc.10
kind: initiative
repo: nirman-box/healthy-foods-design
role: solution-architect
lane: solution
act: author
actor: cursor-agent
actor-type: agent
on-behalf-of: Cursor Agent
contributors: none
model: grok-4.7
---

# Impact — INIT-HF-001

## summary

Two service repos are in. `healthy-foods-api` holds the meal booking record and the plan, meal, kitchen, delivery, and admin operations. `healthy-foods` is the screen app that calls that API. No repo is maybe or out. The links are HTTP calls and stored booking data.

## graph

| Changed element | Repo | Link |
|---|---|---|
| Meal booking record and counts (CTR-02) | healthy-foods-api | data |
| Plan, meal, pay, kitchen, delivery, admin operations | healthy-foods-api | call |
| Subscriber, kitchen, delivery, and admin screens | healthy-foods | call |
| Screen app calls the API status route today | healthy-foods | call |

## repos

### healthy-foods-api — in

REQ-03, REQ-08, REQ-09, and REQ-12 need the API to record booked, ready, cancelled, and delivered meals. The app mounts the versioned API router, and the meal routes are not there yet.

Evidence: `healthy-foods-api@eae1d16f5437ce4c572bbed762969ee5cfb3896a` `src/app.py:110` `app.include_router(api_router, prefix="/api/v1")`.

### healthy-foods — in

REQ-34, REQ-01, REQ-06, and REQ-11 need subscriber, kitchen, delivery, and admin screens. The web app already calls the API through a BFF route.

Evidence: `healthy-foods@e19343100c6dcd0edb2852a4e6c7a1a05dd0e4be` `app/api/healthy-foods-api/status/route.ts:12` `export async function GET(request: NextRequest)`.

## callouts

| Source | What | Effect |
|---|---|---|
| code | healthy-foods develop does not yet include the CI trigger fix | impact cites the current develop SHA |

## manifest

```json
{
  "item": "INIT-HF-001",
  "sources": [
    {"artifact": "prd", "repo": "nirman-box/healthy-foods-meta", "path": "docs/prd/INIT-HF-001.md", "commit": "654e750b4f647ac1db49db26d15a1378a28f16ec", "status": "signed"}
  ],
  "callouts": [
    {"source": "code", "what": "healthy-foods develop does not yet include the CI trigger fix", "effect": "impact cites the current develop SHA"}
  ],
  "code_access": ["workspace"],
  "read": [
    "docs/prd/INIT-HF-001.md",
    "../healthy-foods-api/src/app.py",
    "../healthy-foods/app/api/healthy-foods-api/status/route.ts"
  ],
  "repos": [
    {"repo": "healthy-foods-api", "verdict": "in", "why": "REQ-12: it holds the meal booking record and counts", "link": "data", "evidence": [{"source": "workspace", "at": "healthy-foods-api@eae1d16f5437ce4c572bbed762969ee5cfb3896a", "path": "src/app.py", "line": 110, "quote": "app.include_router(api_router, prefix=\"/api/v1\")"}]},
    {"repo": "healthy-foods", "verdict": "in", "why": "REQ-34: the subscriber signs in and uses the screens", "link": "call", "evidence": [{"source": "workspace", "at": "healthy-foods@e19343100c6dcd0edb2852a4e6c7a1a05dd0e4be", "path": "app/api/healthy-foods-api/status/route.ts", "line": 12, "quote": "export async function GET(request: NextRequest)"}]}
  ],
  "catalog": {"healthy-foods-api": "7ef05cd2fb72", "healthy-foods": "0bcc8312d3f6"},
  "handoff": {"stage": "map-impact", "outcome": "pass"}
}
```
