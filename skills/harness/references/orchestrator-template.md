# Orchestrator Skill Templates

An orchestrator is the top-level skill that coordinates the whole team. Use one of three patterns:

- **Template A: Agent Team mode** — default for collaborative work
- **Template B: Subagent mode** — when worker-to-worker communication is unnecessary
- **Template C: Hybrid mode** — when execution mode changes by phase

---

## Template A: Agent Team mode

Use this first whenever two or more specialists need to collaborate.

```markdown
---
name: {domain}-orchestrator
description: "{domain} orchestrator for the agent team. {initial-run keywords}. Also use this skill for follow-up requests such as revising results, rerunning one part, updating the output, refining prior work, or improving the previous result."
---

# {Domain} Orchestrator

Integrated skill that coordinates the {domain} agent team and produces {final-output}.

## Execution Mode: Agent Team

## Team Roster

| Member | Agent type | Role | Skill | Output |
|---|---|---|---|---|
| {member-1} | {custom or built-in} | {role} | {skill} | {file} |
| {member-2} | {custom or built-in} | {role} | {skill} | {file} |

## Workflow

### Phase 0: Context check

Inspect `_workspace/` before starting:
1. If `_workspace/` does not exist, this is an initial run.
2. If `_workspace/` exists and the user asked for a partial change, rerun only the relevant agent and overwrite only the affected artifact.
3. If `_workspace/` exists and the user supplied new inputs, move the old workspace aside (for example `_workspace_YYYYMMDD_HHMMSS/`) and start fresh.
4. When rerunning partially, include the previous artifact paths in the agent instructions so each worker can read and improve prior output.

### Phase 1: Preparation
1. Analyze the input.
2. Create `_workspace/` for a fresh run.
3. Persist the input into `_workspace/00_input/`.

### Phase 2: Team setup
1. Create the team with `TeamCreate`.
2. Register tasks with `TaskCreate`.
3. Declare task dependencies explicitly where needed.

### Phase 3: Primary work
Workers claim tasks, communicate directly through `SendMessage`, and save artifacts to `_workspace/`.

Rules:
- define what information each member should message to the others,
- state where each artifact is written,
- define what the leader monitors and when it intervenes.

### Phase 4: Integration or verification
1. Wait for all required tasks to finish.
2. Read worker outputs from `_workspace/`.
3. Run the synthesis or verification logic.
4. Produce the final output.

### Phase 5: Cleanup
1. Ask members to stop.
2. Delete the team.
3. Preserve `_workspace/` for audit and reruns.
4. Report the result summary to the user.

## Data Flow

[Leader] -> TeamCreate -> workers -> `_workspace/*` -> leader reads artifacts -> final output

## Error Handling

| Situation | Strategy |
|---|---|
| One member fails | Retry once, then reassign or continue with the gap explicitly reported |
| Majority of team fails | Inform the user and ask whether to continue |
| Timeout | Continue with partial results and mark missing sections |
| Conflicting findings | Preserve both sources and explain the conflict |
| Task state drift | Inspect and update the shared task list manually |

## Test Scenarios

### Normal flow
Describe one clean end-to-end run.

### Failure flow
Describe one case where a member fails, how the leader reacts, and how the final report explains the gap.
```

**When to reconfigure teams**
- finish one phase,
- persist outputs to `_workspace/`,
- delete the current team,
- create the next team for the next phase.

---

## Template B: Subagent mode

Use this when the workers do not need to talk to each other.

```markdown
---
name: {domain}-orchestrator
description: "{domain} orchestrator for subagent-based execution. {initial-run keywords}. Include follow-up keywords for updates, reruns, refinements, and partial re-execution."
---

## Execution Mode: Subagent

## Worker Roster

| Agent | subagent_type | Role | Skill | Output |
|---|---|---|---|---|
| {agent-1} | {type} | {role} | {skill} | {file} |
| {agent-2} | {type} | {role} | {skill} | {file} |

## Workflow

### Phase 0: Context check
Use the same `_workspace/` logic as Template A.

### Phase 1: Preparation
Analyze input and create `_workspace/` if needed.

### Phase 2: Parallel execution
Launch N `Agent` calls in one message where possible.
Use:
- `subagent_type`
- `prompt`
- `run_in_background: true`
- `model: "opus"`

### Phase 3: Integration
1. Collect return values from each subagent.
2. Read file outputs when needed.
3. Synthesize the final result.

### Phase 4: Cleanup
Keep `_workspace/` and report the outcome.

## Error Handling
- Retry one failed worker once.
- If the retry also fails, continue and mark the missing area.
- If most workers fail, stop and ask whether to continue.
- If a timeout occurs, use partial results and say so.
```

---

## Template C: Hybrid mode

Use this when the right execution mode changes by phase.

```markdown
---
name: {domain}-orchestrator
description: "{domain} orchestrator in hybrid mode. {keywords}. Include follow-up keywords for reruns, updates, partial reruns, and result improvement."
---

## Execution Mode: Hybrid

| Phase | Mode | Reason |
|---|---|---|
| Phase 2 | Subagent | Independent parallel collection |
| Phase 3 | Agent Team | Consensus and conflict resolution |
| Phase 4 | Subagent | Independent QA verification |

## Workflow

### Phase 2
**Execution Mode:** Subagent
Run parallel collection and save outputs to `_workspace/02_*`.

### Phase 3
**Execution Mode:** Agent Team
Create a team that reads `_workspace/02_*`, debates conflicts, and writes `_workspace/03_integrated.md`.

### Phase 4
**Execution Mode:** Subagent
Run a QA verifier against `_workspace/03_integrated.md`.
```

**Hybrid transition rules**
- Team -> Subagent: delete the team first, then launch `Agent`.
- Subagent -> Team: persist outputs to files and point the new team at them.
- Team -> Team: delete the first team before creating the next one.

---

## Writing Principles

1. State the execution mode first. If it is Hybrid, include a phase table.
2. In Team mode, specify `TeamCreate`, `SendMessage`, and `TaskCreate` usage concretely.
3. In Subagent mode, fully specify `Agent` parameters.
4. Keep file paths explicit and use `_workspace/` consistently.
5. Make phase dependencies explicit, especially when switching modes.
6. Write realistic error handling. Do not assume every worker succeeds.
7. Include at least one normal and one failure test scenario.

## Follow-up keywords for descriptions

Descriptions must include follow-up language such as:
- rerun,
- rerun only this part,
- update,
- revise,
- refine,
- improve the previous result,
- based on the earlier output.

Without these, the harness often becomes dead code after the first run.

## Practical reference

The default Fan-out / Fan-in orchestrator shape is:
- context check,
- team or worker setup,
- parallel execution,
- artifact collection,
- integration,
- cleanup.

See `references/team-examples.md` for concrete examples.
