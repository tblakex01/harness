---
name: harness
description: "Builds and evolves a harness for a domain or project. Use when the user asks to build, design, engineer, extend, audit, repair, or synchronize a harness; define specialist agents; generate the skills those agents use; or maintain an existing harness in `.claude/agents/`, `.claude/skills/`, and `CLAUDE.md`."
---

# Harness — Agent Team & Skill Architect

Harness is a meta-skill that builds a domain-specific harness, defines the agents inside it, and generates the skills those agents use.

**Core principles**
1. Generate agent definitions in `.claude/agents/` and skills in `.claude/skills/`.
2. Use **Agent Teams as the default execution mode**.
3. Register a **harness pointer** in `CLAUDE.md` instead of duplicating the whole harness there.
4. Treat the harness as an evolving system. Update agents, skills, and `CLAUDE.md` as feedback accumulates.

## Workflow

### Phase 0: Audit the current state

When this skill triggers, inspect the existing harness before doing anything else.

1. Read `project/.claude/agents/`, `project/.claude/skills/`, and `project/CLAUDE.md`.
2. Route into one of three paths:
   - **New build**: no agent or skill directories exist, or they are empty -> run the full workflow from Phase 1.
   - **Existing expansion**: an existing harness needs new agents, skills, or architecture changes -> run only the required phases using the matrix below.
   - **Maintenance**: the user is auditing, repairing, or synchronizing an existing harness -> jump to Phase 7-5.
3. Compare the actual agent and skill files against the orchestrator and `CLAUDE.md` pointer to detect drift.
4. Summarize the audit to the user and confirm the execution plan.

**Expansion phase selection matrix**

| Change type | Phase 1 | Phase 2 | Phase 3 | Phase 4 | Phase 5 | Phase 6 |
|---|---|---|---|---|---|---|
| Add agent | Skip, reuse Phase 0 results | Placement only | Required | Only if the agent needs new skills | Update orchestrator | Required |
| Add or edit skill | Skip | Skip | Skip | Required | Only if wiring changes | Required |
| Change architecture | Skip | Required | Only affected agents | Only affected skills | Required | Required |

### Phase 1: Analyze the domain

1. Understand the requested domain or project.
2. Identify the dominant task types: generation, review, editing, analysis, verification, and so on.
3. Use the Phase 0 audit results to find overlap or conflicts with existing agents and skills.
4. Explore the codebase to understand the stack, data model, and major modules.
5. Detect the user’s technical level from the conversation and adjust language accordingly. Do not drop terms like `assertion` or `JSON schema` on less technical users without explanation.

### Phase 2: Design the team architecture

#### 2-1. Choose the execution mode

**Agent Teams are the default.** If two or more agents benefit from collaboration, start by designing a team. Direct messaging (`SendMessage`) plus a shared task list (`TaskCreate`) materially improves output quality through discovery sharing, challenge, and gap filling.

| Mode | Use when | Characteristics |
|---|---|---|
| **Agent Teams** (default) | Two or more agents need collaboration, real-time coordination, or shared intermediate artifacts | `TeamCreate` + `SendMessage` + `TaskCreate` |
| **Subagents** (alternative) | A single agent can do the work, or each worker only needs to return a result to the main agent | Direct `Agent` calls, parallelized with `run_in_background` |
| **Hybrid** | Different phases have different coordination needs | Mix Team and Subagent modes by phase |

**Decision order**
1. First ask whether this can and should be a team. If there are two or more collaborators, the answer is usually yes.
2. Choose Subagents only when agent-to-agent communication is structurally unnecessary and the team overhead would exceed the benefit.
3. Choose Hybrid when the execution mode should change across phases, and state that explicitly in the orchestrator.

See `references/agent-design-patterns.md` for the full comparison and pattern decision guidance.

#### 2-2. Choose the architecture pattern

Break the work into specialist areas, then choose the team structure:
- **Pipeline**: sequential dependent tasks
- **Fan-out / Fan-in**: independent parallel tasks that later merge
- **Expert Pool**: selective invocation based on context
- **Producer-Reviewer**: generation followed by critique
- **Supervisor**: a central agent manages state and dynamic assignment
- **Hierarchical Delegation**: top-down recursive delegation

See `references/agent-design-patterns.md` for full examples and tradeoffs.

#### 2-3. Decide when to split agents

Use four dimensions: specialization, parallelism, context load, and reuse potential. The detailed rubric lives in `references/agent-design-patterns.md`.

### Phase 3: Generate agent definitions

**Every agent must exist as `project/.claude/agents/{name}.md`.** Do not encode a role only inside an `Agent` prompt. The file is required because:
- the agent becomes reusable in later sessions,
- team communication rules become explicit, and
- the harness cleanly separates **who** does the work from **how** the work is done.

Even if you use built-in types such as `general-purpose`, `Explore`, or `Plan`, still create an agent definition file that captures role, principles, and protocol. The built-in type belongs in the `subagent_type` argument; the file still defines the agent.

**Model setting:** all agents use `model: "opus"`. Always specify it explicitly in `Agent` or team-member definitions.

**Team reconfiguration:** only one team can be active per session, but you may disband and recreate teams between phases. If a pipeline needs different specialists in different phases, persist the prior team’s artifacts to files, delete the team, then create the next one.

Each agent definition must include:
- core role,
- working principles,
- input/output protocol,
- error handling,
- collaboration guidance.

If the agent runs in Team mode, also include `## Team Communication Protocol` with:
- who can message whom,
- what kinds of messages should be sent,
- what work the agent may claim or request.

See `references/agent-design-patterns.md` for the structure template and `references/team-examples.md` for full examples.

**Required rules for QA agents**
- Use `general-purpose`, not `Explore`, because QA often needs search, scripts, and sometimes fixes.
- QA should prioritize **boundary cross-checking**, not simple existence checks. Compare API responses against hooks, route files against links, and state maps against actual transitions.
- Run QA incrementally after each module lands, not only at the very end.
- Use `references/qa-agent-guide.md` when a harness includes QA.

### Phase 4: Generate skills

Create each agent skill in `project/.claude/skills/{name}/SKILL.md`. Use `references/skill-writing-guide.md` for the detailed authoring patterns.

#### 4-1. Skill structure

```text
skill-name/
├── SKILL.md
│   ├── YAML frontmatter (name, description required)
│   └── Markdown body
└── Bundled resources (optional)
    ├── scripts/     Deterministic repeatable code
    ├── references/  Large or conditional documents
    └── assets/      Templates, example files, images
```

#### 4-2. Write a pushy description

The description is the only trigger surface. Claude tends to be conservative, so descriptions should be explicit and slightly pushy.

Bad:
- `"Skill for PDF documents"`

Good:
- `"Reads PDF files, extracts text or tables, merges, splits, rotates, watermarks, encrypts, decrypts, and performs OCR. Use this skill whenever the user mentions a .pdf file or asks for a PDF deliverable."`

Always describe both:
- what the skill does,
- when it should trigger,
- and, where useful, when it should *not* trigger.

#### 4-3. Skill body principles

| Principle | Guidance |
|---|---|
| Explain why | Prefer rationale over bare `ALWAYS` / `NEVER` rules. Models handle edge cases better when they understand the reason. |
| Stay lean | Keep `SKILL.md` under 500 lines. Move detail into `references/` when needed. |
| Generalize | Do not overfit to a single test case. State principles that cover related inputs. |
| Bundle repetition | If tests repeatedly generate the same helper script, move it into `scripts/`. |
| Use directive tone | Skills are instructions. Write in clear imperative prose. |

#### 4-4. Progressive Disclosure

Manage context in three layers:

| Layer | Loaded when | Size target |
|---|---|---|
| Metadata (`name` + `description`) | Always | ~100 words |
| `SKILL.md` body | When the skill triggers | <500 lines |
| `references/` | Only when needed | Unbounded |

Rules:
- If `SKILL.md` approaches 500 lines, split detail into `references/` and leave a pointer explaining when to read it.
- Add a table of contents to any reference file longer than 300 lines.
- Split framework or domain variants into separate reference files so agents only load what applies.

#### 4-5. Connect agents to skills

- One agent may own one or many skills.
- Multiple agents may share a skill.
- Skills capture **how** to do work; agents capture **who** does it.

See `references/skill-writing-guide.md` for examples, formatting patterns, and the shared evaluation schema.

### Phase 5: Integrate and orchestrate

The orchestrator is a special skill that coordinates the whole system. If Phase 4 defines what each agent does, Phase 5 defines who collaborates with whom, in what order, and how data moves between them.

Use `references/orchestrator-template.md` for concrete templates.

**When extending an existing harness:** update the existing orchestrator rather than creating a second one. New agents must be reflected in:
- team membership,
- work assignment,
- data flow,
- and trigger keywords in the orchestrator description.

#### 5-0. Pick the orchestrator pattern

**Agent Team pattern (default)**
- The orchestrator uses `TeamCreate` to form a team.
- It uses `TaskCreate` to register tasks.
- Team members coordinate directly through `SendMessage`.
- The leader monitors progress and synthesizes results.

**Subagent pattern (alternative)**
- The orchestrator calls `Agent` directly.
- Parallel runs use `run_in_background: true`.
- Results flow back only to the main agent.

**Hybrid pattern**
- Mix modes by phase. Common combinations:
  - parallel gathering via Subagents -> consensus integration via Team,
  - team generation -> independent Subagent verification,
  - explicit team teardown and recreation between phases.

For Hybrid mode, each orchestrator phase must start with an explicit execution mode marker such as `**Execution Mode:** Agent Team`.

#### 5-1. Define the data-passing protocol

Every orchestrator must state how data moves between agents.

| Strategy | Mechanism | Applies to | Best for |
|---|---|---|---|
| Message-based | `SendMessage` | Team | Real-time coordination, feedback, lightweight state |
| Task-based | `TaskCreate` / `TaskUpdate` | Team | Dependency management and shared progress |
| File-based | Read and write agreed paths | Team + Subagent | Large structured artifacts and audit trails |
| Return-value-based | `Agent` return message | Subagent | Collecting results directly in the main agent |

Recommended defaults:
- **Team mode**: task-based + file-based + message-based
- **Subagent mode**: return-value-based + file-based
- **Hybrid**: choose the combination per phase

File-based rules:
- create `_workspace/` under the working directory,
- name artifacts `{phase}_{agent}_{artifact}.{ext}`,
- write only final outputs to the user-facing destination,
- keep `_workspace/` for later verification and audit.

#### 5-2. Define error handling

Every orchestrator must define realistic failure handling. Default policy:
- retry once,
- if the retry fails, continue with the missing area explicitly called out,
- never silently discard conflicting data; preserve sources and report the conflict.

See `references/orchestrator-template.md` for the full error-handling matrix.

#### 5-3. Size the team

| Work size | Recommended members | Tasks per member |
|---|---|---|
| Small (5-10 tasks) | 2-3 | 3-5 |
| Medium (10-20 tasks) | 3-5 | 4-6 |
| Large (20+ tasks) | 5-7 | 4-5 |

More members increase coordination overhead. A focused team of three usually beats a scattered team of five.

#### 5-4. Register a harness pointer in `CLAUDE.md`

After the harness is ready, add a minimal pointer to `CLAUDE.md`. `CLAUDE.md` loads every session, so it only needs to say:
- what the harness is for,
- what skill to trigger,
- and the change history.

Template:

````markdown
## Harness: {domain}

**Goal:** {one-line harness goal}

**Trigger:** When the user asks for {domain}-related work, use `{orchestrator-skill-name}`. Direct answers are still fine for simple questions.

**Change history:**
| Date | Change | Target | Reason |
|---|---|---|---|
| {YYYY-MM-DD} | Initial setup | Whole harness | - |
````

Do **not** duplicate the full agent list, skill list, directory tree, or execution rules in `CLAUDE.md`. Those belong in the actual harness files.

#### 5-5. Support follow-up work

The orchestrator must handle more than the first run.

1. Include follow-up keywords in the orchestrator description:
   - rerun, rerun just this part, update, revise, improve, refine, based on the previous result
2. Add a context check step near the top of the orchestrator:
   - `_workspace/` exists + user asks for a partial edit -> partial rerun
   - `_workspace/` exists + user supplies fresh input -> move the old workspace aside and start a new run
   - no `_workspace/` -> initial run
3. Add re-entry guidance to each agent:
   - read prior outputs when they exist,
   - apply user feedback to the affected section only when the request is scoped.

### Phase 6: Verify and test the harness

Use `references/skill-testing-guide.md` for the detailed methodology.

#### 6-1. Structural verification

Check that:
- all agent files exist in the correct place,
- every skill has valid frontmatter (`name`, `description`),
- references between agents, skills, and the orchestrator are consistent,
- no `.claude/commands/` files were created.

#### 6-2. Execution-mode verification

- **Agent Team**: validate communication paths, task dependencies, and team size.
- **Subagent**: validate I/O routing, `run_in_background`, and result collection.
- **Hybrid**: validate phase-by-phase execution mode declarations and ensure data crosses phase boundaries correctly.

#### 6-3. Skill execution tests

For each generated skill:
1. Write 2-3 realistic test prompts that sound like something a real user would actually say.
2. When useful, compare a **with-skill** execution against a **without-skill** baseline.
3. Evaluate outputs qualitatively and, where possible, quantitatively using assertions.
4. Generalize the feedback into the skill, then rerun tests.
5. If repeated helper code appears across tests, bundle it into `scripts/`.

#### 6-4. Trigger verification

Test each skill description with:
- 8-10 **should-trigger** queries,
- 8-10 **should-not-trigger** queries.

The best negative cases are near misses, not obviously unrelated prompts. Also check for collisions with existing skills.

#### 6-5. Dry-run test

Review the orchestrator end to end:
- are the phases in a logical order,
- do data handoffs exist between every phase,
- does every agent consume outputs from a prior step,
- do fallback paths actually make sense?

#### 6-6. Test scenarios

Add `## Test Scenarios` to the orchestrator with:
- at least one normal-flow scenario,
- at least one failure scenario.

### Phase 7: Evolve the harness

Harnesses are not static deliverables. They should evolve.

#### 7-1. Collect feedback

After each run, ask for feedback:
- what should improve,
- what roles should change,
- what steps felt redundant or missing.

If there is no feedback, move on without forcing the issue.

#### 7-2. Map feedback to the right artifact

| Feedback type | Update |
|---|---|
| Output quality | The relevant skill |
| Agent role | The relevant `.claude/agents/*.md` file |
| Workflow order | The orchestrator |
| Team composition | Orchestrator plus agent files |
| Missing trigger | Skill description |

#### 7-3. Record change history

Record all meaningful changes in the `CLAUDE.md` change history table:

```markdown
**Change history:**
| Date | Change | Target | Reason |
|---|---|---|---|
| 2026-04-05 | Initial setup | Whole harness | - |
| 2026-04-07 | Added QA agent | agents/qa.md | Output quality feedback |
| 2026-04-10 | Added tone guide | skills/content-creator | "Too stiff" feedback |
```

#### 7-4. Propose evolution proactively

Do not wait only for the explicit phrase "update the harness." Propose harness evolution when:
- the same feedback appears twice,
- the same kind of failure repeats,
- the user keeps bypassing the orchestrator manually.

#### 7-5. Maintenance workflow

When Phase 0 routes into maintenance, follow this sequence:

**Step 1: Audit**
- compare the files in `.claude/agents/` against the orchestrator’s agent list,
- compare the files in `.claude/skills/` against the orchestrator’s skill list,
- report the mismatches.

**Step 2: Apply incremental changes**
- add, edit, or remove agents and skills one change at a time,
- after each change, immediately update the change history.

**Step 3: Sync `CLAUDE.md`**
- append the date, change, target, and reason.

**Step 4: Verify**
- rerun structural validation,
- rerun trigger validation if trigger text changed,
- rerun skill execution or dry-run tests for large architectural edits,
- confirm final alignment between `CLAUDE.md` and the actual harness files.

## Deliverables checklist

- [ ] Agent definitions exist in `project/.claude/agents/` for every agent, including built-in types
- [ ] Skills exist in `project/.claude/skills/`
- [ ] A single orchestrator skill exists and includes data flow, error handling, and test scenarios
- [ ] The execution mode is explicit: Agent Team, Subagent, or Hybrid
- [ ] All agent invocations specify `model: "opus"`
- [ ] `.claude/commands/` was not created
- [ ] The new harness does not conflict with existing agents or skills
- [ ] Skill descriptions are pushy enough to trigger correctly, including follow-up keywords
- [ ] `SKILL.md` files stay below 500 lines unless detail is moved into `references/`
- [ ] 2-3 test prompts per skill were executed
- [ ] Trigger verification was completed
- [ ] A harness pointer was registered in `CLAUDE.md`
- [ ] The `CLAUDE.md` change history reflects agent and skill edits
- [ ] The orchestrator includes a context check that distinguishes initial runs, follow-ups, and partial reruns

## References

- `references/agent-design-patterns.md`
- `references/team-examples.md`
- `references/orchestrator-template.md`
- `references/skill-writing-guide.md`
- `references/skill-testing-guide.md`
- `references/qa-agent-guide.md`
