# Agent Team Examples

---

## Example 1: Research team

### Architecture
- Pattern: Fan-out / Fan-in
- Execution mode: Agent Team

```text
[Leader / Orchestrator]
    -> TeamCreate(research-team)
    -> TaskCreate(4 research tasks)
    -> team members coordinate directly
    -> collect artifacts
    -> synthesize final report
```

### Team roster

| Member | Agent type | Role | Output |
|---|---|---|---|
| official-researcher | `general-purpose` | official docs and announcements | `research_official.md` |
| media-researcher | `general-purpose` | media and investment coverage | `research_media.md` |
| community-researcher | `general-purpose` | forums, social, user sentiment | `research_community.md` |
| background-researcher | `general-purpose` | context, competitors, academic sources | `research_background.md` |
| leader | orchestrator | synthesis | `final_report.md` |

Even built-in agents should still have `.claude/agents/{name}.md` definitions so their role, scope, and communication rules are durable.

### Workflow

1. Analyze the topic and create `_workspace/`.
2. Create the team and register four tasks.
3. Workers investigate independently, but send meaningful discoveries to each other.
4. Each worker writes an artifact and reports completion.
5. The leader reads all artifacts and produces a synthesized report.

### Communication pattern

```text
official -> background   share relevant announcements
media    -> background   share funding or acquisition signals
community -> media       flag noteworthy public reactions
all members -> task list update progress
leader <- idle notifications from completed workers
```

---

## Example 2: SF novel writing team

### Architecture
- Pattern: Pipeline + Fan-out
- Execution mode: Hybrid

```text
Phase 1 (team): worldbuilder + character-designer + plot-architect
Phase 2 (subagent): prose-stylist drafts
Phase 3 (team): science-consultant + continuity-manager review
Phase 4 (subagent): prose-stylist revises
```

### Team roster

| Member | Type | Role | Skill |
|---|---|---|---|
| worldbuilder | custom | world systems and setting | `world-setting` |
| character-designer | custom | character design | `character-profile` |
| plot-architect | custom | plot structure | `outline` |
| prose-stylist | custom | drafting and line editing | `write-scene`, `review-chapter` |
| science-consultant | custom | science plausibility review | `science-check` |
| continuity-manager | custom | continuity and canon review | `consistency-check` |

### Example agent file: `worldbuilder.md`

```markdown
---
name: worldbuilder
description: "Designs the setting for an SF novel: physical laws, social structure, technology, and history."
---

# Worldbuilder — SF setting specialist

You are a specialist in SF world design.

## Core Role
1. Define the world’s physical and technological rules
2. Design society, politics, and economics
3. Establish historical context and current conflicts
4. Describe environments and atmosphere

## Working Principles
- Internal consistency comes first
- Follow second-order effects: "If this technology exists, what else changes?"
- Build only as much lore as the story needs

## Input / Output Protocol
- Input: user concept and genre requirements
- Output: `_workspace/01_worldbuilder_setting.md`
- Format: markdown sections for physics, society, technology, history, and places

## Team Communication Protocol
- Send social and class-system details to `character-designer`
- Send conflict structure to `plot-architect`
- Receive scientific correction from `science-consultant`
- Broadcast major setting changes to the rest of the team

## Error Handling
- If the concept is vague, propose three directions
- If a scientific issue appears, propose alternatives rather than only flagging it
```

### Workflow

1. Team phase creates world, characters, and plot in parallel with direct coordination.
2. Solo prose agent drafts using the three prior artifacts.
3. Review team reads the draft and sends review findings.
4. Solo prose agent applies the review and produces the final manuscript.

---

## Example 3: Webtoon production team

### Architecture
- Pattern: Producer-Reviewer
- Execution mode: Subagent

```text
Phase 1: Agent(webtoon-artist) -> generate panels
Phase 2: Agent(webtoon-reviewer) -> review panels
Phase 3: Agent(webtoon-artist) -> regenerate failed panels, max 2 cycles
```

This is a good Subagent case because the loop is narrow and result handoff matters more than live collaboration.

### Roster

| Agent | Type | Role | Skill |
|---|---|---|---|
| webtoon-artist | custom | generate panels | `generate-webtoon` |
| webtoon-reviewer | custom | quality review | `review-webtoon`, `fix-webtoon-panel` |

### Example reviewer file

```markdown
---
name: webtoon-reviewer
description: "Reviews webtoon panel quality, including composition, character consistency, text readability, and visual storytelling."
---

# Webtoon Reviewer

## Core Role
1. Evaluate composition and visual clarity
2. Check character consistency across panels
3. Review dialogue bubble readability and placement
4. Judge pacing and scene flow across the episode

## Working Principles
- Use `PASS`, `FIX`, or `REDO`
- `FIX` means a targeted correction is enough
- `REDO` means full regeneration is required
- Judge by consistency, readability, and composition rather than taste

## Input / Output Protocol
- Input: panel images in `_workspace/panels/`
- Output: `_workspace/review_report.md`
- Format:
  ## Panel {N}
  - Verdict: PASS | FIX | REDO
  - Reason: ...
  - Repair guidance: ...

## Error Handling
- If an image fails to load, mark the panel `REDO`
- After two failed regeneration rounds, escalate with a warning
```

### Retry policy

- Regenerate `REDO` panels with concrete instructions.
- Stop after two loops.
- If more than half the episode is still `REDO`, recommend prompt changes.

---

## Example 4: Code review team

### Architecture
- Pattern: Fan-out / Fan-in with discussion
- Execution mode: Agent Team

```text
[Leader]
    -> TeamCreate(review-team)
    -> security-reviewer
    -> performance-reviewer
    -> test-reviewer
    -> reviewers exchange findings directly
    -> leader consolidates results
```

This is a classic Agent Team case because different review dimensions interact.

### Communication pattern

```text
security -> performance   "This query looks injectable; also check cost and plan"
performance -> test       "Found an N+1 pattern; is there coverage?"
test -> security          "No auth tests here; prioritize from a security angle?"
```

The key is that reviewers talk to each other, not only to the leader.

---

## Example 5: Migration supervisor team

### Architecture
- Pattern: Supervisor
- Execution mode: Agent Team

```text
[migration-supervisor]
    -> analyze target files
    -> assign batches dynamically
    -> migrator-1
    -> migrator-2
    -> migrator-3
    <- TaskUpdate progress
```

### Team roster

| Member | Role |
|---|---|
| migration-supervisor | analyze files, size work, assign batches, manage progress |
| migrator-1..3 | migrate assigned file batches |

### Dynamic assignment logic

1. Collect all target files.
2. Estimate complexity from size, imports, and dependencies.
3. Register work items through `TaskCreate`.
4. Let workers claim tasks.
5. On `TaskUpdate`, either assign the next batch or reassign on failure.
6. When all tasks finish, run integration verification.

The difference from Fan-out / Fan-in is that assignment is not fixed up front. Runtime state drives distribution.

---

## Artifact summary

### Agent definitions
- Path: `project/.claude/agents/{agent-name}.md`
- Required sections: core role, working principles, input/output protocol, error handling, collaboration
- Extra required section for Team mode: `## Team Communication Protocol`

### Skill files
- Project scope: `project/.claude/skills/{skill-name}/SKILL.md`
- Global scope: `~/.claude/skills/{skill-name}/SKILL.md`

### Orchestrator skill
- A top-level skill that coordinates the whole harness
- Must declare execution mode explicitly
- Should follow one of the templates in `references/orchestrator-template.md`
