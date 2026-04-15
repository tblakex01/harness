# QA Agent Design Guide

Use this guide when a build harness includes a QA agent. It is grounded in real bugs found in a production project and focuses on defects that ordinary spot checks often miss.

---

## Table of Contents

1. Defect patterns QA agents commonly miss
2. Integration coherence verification
3. QA agent design principles
4. Checklist template
5. QA agent definition template
6. Real bug examples

---

## 1. Defect patterns QA agents commonly miss

### 1-1. Boundary mismatch

The most common class of failure is not that either side is obviously wrong, but that the contract between them is inconsistent.

| Boundary | Example mismatch | Why it gets missed |
|---|---|---|
| API response -> frontend hook | API returns `{ projects: [...] }`, hook expects `Project[]` | Both pieces look valid alone |
| API field names -> type definition | API uses `thumbnailUrl`, type expects `thumbnail_url` | Generics or casts can hide the mismatch |
| File path -> route link | Actual page is `/dashboard/create`, link points at `/create` | Existence checks do not compare both sides |
| State map -> update code | Transition map defines `generating_template -> template_approved`, update code never performs it | QA verifies the map exists, not that it is executed |
| API endpoint -> frontend hook | Route exists, but no hook calls it | Route and hook inventories are never matched |
| Immediate response -> async result | API returns `{ status }`, UI reads `data.failedIndices` immediately | Sync and async shapes are conflated |

### 1-2. Why static review often misses these

- TypeScript generics can mask runtime shape mismatches.
- `npm run build` passing does not prove runtime contract correctness.
- "Does the API exist?" is not the same question as "Does the caller understand the API response correctly?"

---

## 2. Integration coherence verification

QA agents should explicitly compare both sides of a boundary.

### 2-1. API response vs frontend hook types

**Method**
1. Extract the object shape passed into `NextResponse.json(...)`.
2. Inspect the corresponding `fetchJson<T>` or similar frontend type.
3. Compare the actual response shape against `T`.
4. Check whether the frontend unwraps wrapper objects correctly.

**Pay extra attention to**
- paginated responses such as `{ items, total, page }`,
- snake_case -> camelCase conversions,
- 202 Accepted or other intermediate response shapes.

### 2-2. File paths vs links and router navigation

**Method**
1. Derive the URL patterns from `src/app/**/page.*`.
2. Collect all `href`, `router.push`, and `redirect` values.
3. Verify that every navigated path maps to a real route.
4. Account for route groups and dynamic segments.

### 2-3. State transition completeness

**Method**
1. Extract the allowed transitions from the transition map.
2. Search for every `.update({ status: ... })` call.
3. Confirm that every implemented transition is allowed.
4. Confirm that defined transitions are actually reachable in code.
5. Pay special attention to missing transitions from intermediate states into terminal states.

### 2-4. API endpoints vs frontend hook mapping

**Method**
1. List every API route and method.
2. List every frontend fetch or hook URL.
3. Flag routes with no caller.
4. Decide whether they are intentionally internal or accidentally orphaned.

---

## 3. QA agent design principles

### 3-1. Use `general-purpose`, not `Explore`

Effective QA often needs:
- grep/search across the codebase,
- ad hoc scripts,
- runtime or test execution,
- and occasionally a concrete fix.

`Explore` is too restrictive for that.

### 3-2. Prefer cross-checks over existence checks

| Weak check | Strong check |
|---|---|
| Does the API exist? | Does the API response shape match the caller’s expectation? |
| Is the transition map defined? | Are all actual status updates allowed, and are all defined transitions reachable? |
| Does the page file exist? | Do all links point to real routes? |
| Is strict mode on? | Are casts or generics bypassing real safety? |

### 3-3. Read both sides at once

Boundary bugs are only visible when QA opens both sides together:
- API route **and** hook,
- transition map **and** update code,
- file structure **and** links.

Write this explicitly into the QA agent definition.

### 3-4. Run QA incrementally

Do not wait until the whole build is done. Run QA right after a module lands so contract mismatches do not compound.

---

## 4. Integration coherence checklist template

```markdown
### Integration Coherence Verification

#### API <-> Frontend
- [ ] Every API response shape matches the corresponding hook or client type
- [ ] Wrapped responses are unwrapped correctly
- [ ] snake_case / camelCase conversions are consistent
- [ ] Immediate responses and final async result shapes are handled distinctly
- [ ] Every important API endpoint has a real caller

#### Routing
- [ ] Every href / router.push / redirect target maps to a real page
- [ ] Route groups are accounted for
- [ ] Dynamic segments are populated correctly

#### State machine
- [ ] Every defined transition is actually reachable
- [ ] Every implemented status update is allowed by the map
- [ ] Intermediate -> terminal transitions are not missing
- [ ] UI branches based on status only use reachable states

#### Data flow
- [ ] DB field names map consistently into API fields
- [ ] API fields match frontend types
- [ ] Null / undefined behavior is consistent across boundaries
```

---

## 5. QA agent definition template

```markdown
---
name: qa-inspector
description: "QA verification specialist. Validates spec compliance, integration coherence, and product quality."
---

# QA Inspector

## Core Role
Validate both implementation quality and cross-module integration coherence.

## Verification Priorities
1. Integration coherence
2. Functional specification compliance
3. Design quality
4. Code quality

## Method: Read both sides at once

| Target | Producer side | Consumer side |
|---|---|---|
| API response shape | `route.ts` and `NextResponse.json(...)` | hooks / clients and `fetchJson<T>` |
| Routing | `src/app/**/page.*` | links and navigation calls |
| State transitions | transition map | update code |
| DB -> API -> UI | schema or database fields | API fields -> frontend types |

## Team Communication Protocol
- When a defect is found, send a concrete fix request with file and line context
- Notify both owners for boundary issues
- Report pass / fail / unverified sections to the leader separately
```

---

## 6. Real bug examples

These examples motivated the guide:

| Bug | Boundary | Cause |
|---|---|---|
| `projects?.filter is not a function` | API -> hook | API returned `{ projects: [] }`, hook expected an array |
| Dashboard links all 404 | File path -> href | Missing `/dashboard/` prefix |
| Theme image missing | API -> component | `thumbnailUrl` vs `thumbnail_url` mismatch |
| Theme selection never saves | API -> hook | Endpoint existed, hook did not |
| Generation page spins forever | State transition -> code | Missing `template_approved` transition |
| `data.failedIndices` crash | Immediate response -> frontend | UI read background result fields too early |
| View-slides page 404 after completion | File path -> href | `/projects/` should have been `/dashboard/projects/` |
