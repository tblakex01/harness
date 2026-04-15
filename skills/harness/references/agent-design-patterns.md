# Agent Team Design Patterns

## Execution Modes: Agent Teams vs Subagents

Understand the difference first, then choose deliberately.

### Agent Teams — default mode

The leader creates a team with `TeamCreate`. Team members run as independent Claude Code instances. They communicate directly through `SendMessage` and coordinate through a shared task list with `TaskCreate` and `TaskUpdate`.

```text
[Leader] <-> [Member A] <-> [Member B]
   ^           ^             ^
   +------ shared task list -+
```

**Core tools**
- `TeamCreate`
- `SendMessage({ to: name })`
- `SendMessage({ to: "all" })` for rare broadcasts
- `TaskCreate` / `TaskUpdate`

**Strengths**
- Direct peer-to-peer discussion, challenge, and verification
- Information can move between workers without routing through the leader
- Shared task state enables self-coordination
- Idle workers can notify the leader automatically
- Review gates can be inserted before risky work

**Constraints**
- Only one team may be active per session
- Teams cannot nest
- The leader is fixed
- Token cost is higher

**Reconfiguration pattern**
- persist artifacts to `_workspace/`,
- delete the current team,
- create the next team,
- let the new team read prior outputs from disk.

### Subagents — lightweight mode

The main agent spawns workers with `Agent`. Each worker returns results only to the main agent and cannot communicate with the others.

```text
[Main] -> [Subagent A] -> result
      -> [Subagent B] -> result
      -> [Subagent C] -> result
```

**Core tool**
- `Agent(prompt, subagent_type, run_in_background)`

**Strengths**
- Fast and lightweight
- Token-efficient
- Results return in the main context

**Constraints**
- No worker-to-worker communication
- The main agent must coordinate everything
- No real-time collaboration or debate

### Decision tree

```text
Do you have two or more specialists?
├─ No -> Subagent
└─ Yes -> Do they need to communicate?
         ├─ Yes -> Agent Team
         └─ No -> Subagent is acceptable
```

**Default rule:** choose Agent Teams unless you have a concrete reason not to.

---

## Architecture Patterns

### 1. Pipeline

Sequential dependent work.

```text
[Analyze] -> [Design] -> [Implement] -> [Verify]
```

Best when each step depends strongly on the previous output.

Examples:
- long-form writing workflows,
- staged product delivery,
- requirements -> design -> implementation -> QA.

Watch for bottlenecks. If one stage stalls, the whole chain stalls.

### 2. Fan-out / Fan-in

Parallel work followed by synthesis.

```text
          -> [Expert A] -
[Router] -> [Expert B] ---> [Integrator]
          -> [Expert C] -
```

Best when multiple perspectives or independent analyses should happen in parallel.

Examples:
- research,
- multi-file analysis,
- multi-angle audits.

This is one of the strongest cases for Agent Teams because discoveries from one worker can redirect another in real time.

### 3. Expert Pool

Select the right specialist on demand.

```text
[Router] -> { Expert A | Expert B | Expert C }
```

Best when the incoming work type varies and only one or a few specialists are needed for a given request.

Examples:
- code review by topic,
- support routing,
- domain-specific Q&A.

Subagents are often sufficient here because the workers do not need to form a persistent team.

### 4. Producer-Reviewer

Generate, then critique, then iterate.

```text
[Producer] -> [Reviewer] -> back to [Producer] if needed
```

Best when output quality matters and the review criteria are reasonably objective.

Examples:
- code generation,
- panel or asset review,
- content drafts with revision loops.

Set a retry cap, usually 2-3 cycles, to avoid infinite loops.

### 5. Supervisor

A central agent dynamically assigns work based on progress and state.

```text
          -> [Worker A]
[Supervisor]
          -> [Worker B]
          -> [Worker C]
```

Best when the plan changes during execution.

Examples:
- migrations,
- incident response,
- complex refactors,
- exploratory research.

This pattern fits Agent Teams well because the shared task list maps naturally onto dynamic assignment.

### 6. Hierarchical Delegation

Top-down recursive decomposition.

```text
[Lead] -> [Lead A] -> [Worker A1]
                 -> [Worker A2]
      -> [Lead B] -> [Worker B1]
```

Best when the problem decomposes naturally into multiple layers of scope.

Examples:
- large product initiatives,
- broad multi-surface implementations,
- very large research programs.

Keep the depth shallow. More than two delegation layers tends to increase delay and context loss.

---

## Compound Patterns

Real workflows often combine patterns.

| Compound pattern | Structure | Example |
|---|---|---|
| Fan-out + Producer-Reviewer | Parallel generation, individual review | Multiple translations, each with native review |
| Pipeline + Fan-out | A sequential flow with one or more parallel stages | Analyze -> implement in parallel -> integration test |
| Supervisor + Expert Pool | A supervisor dynamically picks specialists | Support or triage systems |

**Default rule for compound patterns:** prefer Agent Teams unless the isolated subtask case is very clear.

| Scenario | Recommended mode | Why |
|---|---|---|
| Research + analysis | Agent Team | Workers share discoveries and resolve conflicts |
| Design + implementation + verification | Agent Team | Strong feedback loops |
| Supervisor + workers | Agent Team | Shared task state matters |
| Producer + reviewer | Agent Team | Real-time critique reduces rework |

---

## Built-in vs custom agent types

When calling agents, the `subagent_type` parameter chooses the execution type. Team members can also use custom definitions.

### Built-in types

| Type | Access | Best for |
|---|---|---|
| `general-purpose` | Broad tool access | General work, web research, QA |
| `Explore` | Read-only | Codebase analysis and safe review |
| `Plan` | Read-only | Architecture and planning |

### Custom types

Define them in `.claude/agents/{name}.md`, then invoke them as `subagent_type: "{name}"`.

Custom agents are best when:
- the role is complex,
- the persona needs to be reused across sessions,
- collaboration rules matter,
- or the work requires a clearly defined operating model.

### Selection rules

| Situation | Recommendation | Why |
|---|---|---|
| Complex reusable role | Custom type | The agent file becomes the durable source of truth |
| Simple ad hoc research | `general-purpose` with a good prompt | Lower setup cost |
| Read-only code analysis | `Explore` | Prevents accidental edits |
| Planning only | `Plan` | Keeps the agent focused |
| Implementation work | Custom type | You usually want full tools plus durable instructions |

**Harness rule:** even when you use a built-in type, still create a corresponding agent definition file so the role and protocol are durable.

**Model rule:** use `model: "opus"` for all agents.

---

## Agent Definition Structure

```markdown
---
name: agent-name
description: "One or two sentences describing the role and the trigger keywords."
---

# Agent Name — one-line summary

You are a specialist in ...

## Core Role
1. Responsibility one
2. Responsibility two

## Working Principles
- Principle one
- Principle two

## Input / Output Protocol
- Input: what the agent reads and from where
- Output: what the agent writes and where
- Format: markdown, JSON, images, etc.

## Team Communication Protocol
- Incoming messages: who can send what
- Outgoing messages: who should receive what
- Task claims: what work the agent may claim from the shared queue

## Error Handling
- What to do on failure
- What to do on timeout

## Collaboration
- How this agent works with the others
```

---

## Agent Split Criteria

| Dimension | Split when | Merge when |
|---|---|---|
| Specialization | Domains are meaningfully different | Domains overlap heavily |
| Parallelism | Work can run independently | Work is tightly sequential |
| Context load | One role would be too heavy | Combined context remains light |
| Reuse | A role could appear in other harnesses | It is highly local to one harness |

---

## Skill vs Agent

| Concept | Skill | Agent |
|---|---|---|
| Definition | Procedure + tool usage | Role + behavioral rules |
| Location | `.claude/skills/` | `.claude/agents/` |
| Trigger | Keyword or intent match | Explicit invocation through an agent tool |
| Purpose | How to do the work | Who does the work |

Skills are procedural guides. Agents are the specialists that use them.

## Ways agents consume skills

| Method | Implementation | Use when |
|---|---|---|
| Skill tool call | Explicitly tell the agent to invoke a skill | The skill is reusable and user-triggerable |
| Inline prompt content | Embed the instructions in the agent definition | The instructions are small and agent-specific |
| Load references on demand | Read `references/` files only when needed | The material is large or conditional |

Recommended default:
- reusable -> skill tool,
- short and exclusive -> inline,
- large and conditional -> load references.
