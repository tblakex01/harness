# Changelog

This project follows [Semantic Versioning](https://semver.org/).

## [1.2.0] - 2026-04-08

### Changed

- **Simplified CLAUDE.md registration policy (deduplication)** — Converted Phase 5-4 "Context Registration" into "Pointer Registration." Removed detailed agent lists, skill lists, directory structure, and execution rules from CLAUDE.md, leaving only **trigger rules + change log**. Agent/skill lists are now managed from a single source: `.claude/agents/`, `.claude/skills/`, and the orchestrator skill.
- **Removed temporary sync steps in Phase 3/4** — Dropped the interim CLAUDE.md sync instructions in Phase 3/4 to reduce sync burden. The final pointer registration happens only once in Phase 5-4.
- **Redefined core principle #3** — From "Register harness context in CLAUDE.md" → "Register a harness pointer in CLAUDE.md."
- **Removed the CLAUDE.md vs orchestrator role-split table** — The pointer policy simplifies responsibilities enough that the table is no longer needed.

### Added

- **Phase 2-1: Hybrid execution mode** — In addition to Agent Teams / Sub-agents, added a hybrid pattern that mixes modes by phase. Documents the common combinations (parallel gathering → consensus synthesis, team creation → verification, team reshuffle across phases).
- **Phase 2-1 execution-mode comparison table** — Characteristics of the three modes (team / sub / hybrid) plus a 3-step decision process.
- **Phase 5-0 hybrid orchestrator pattern** — A rule to annotate the execution mode at the top of each phase when using a hybrid configuration.
- **Phase 5-1 return-value-based data passing** — Added a data-passing strategy dedicated to sub-agent mode (in addition to message/task/file patterns).
- **Phase 5-1 recommended combinations (sub / hybrid)** — Recommended data-passing combinations outside team mode, for sub and hybrid setups.

## [1.1.0] - 2026-04-05

### Added

- **Phase 0: Status Audit** — On trigger, the harness now checks the existing harness state first and routes into one of three branches: new build / existing extension / operations & maintenance.
- **Phase-selection matrix for existing extensions** — A decision table mapping change types (add agent / add skill / architecture change) to the phases that must run.
- **Phase 3/4 CLAUDE.md interim sync** — Immediately reflect new agents/skills in CLAUDE.md right after creation (session-interruption resilience).
- **Phase 5-4: Register harness context in CLAUDE.md** — Record the agent-team structure, skill list, execution rules, directory layout, and change log. Includes the CLAUDE.md vs orchestrator role-split table.
- **Phase 5-5: Follow-up work support** — Follow-up keywords must be included in the orchestrator description; the Phase 0 context-check step automatically distinguishes initial / partial rerun / new run.
- **Phase 5 orchestrator modification path** — Guidance for modifying (rather than recreating) an existing orchestrator when extending an existing harness.
- **Phase 7: Harness evolution mechanism** — After execution: collect feedback → map feedback type to modification target → record change log → automatic evolution trigger.
- **Phase 7-5: Operations & maintenance workflow** — Four steps: status audit → incremental modification → CLAUDE.md sync → change verification.
- **Operations & maintenance triggers in description** — Keywords such as "harness checkup," "harness audit," "harness status," "agent/skill sync."
- **Stronger deliverable checklist** — Added items for CLAUDE.md sync completion, change-log entries, and Phase 0 context checks.
- Added Phase 0 (context check) to the orchestrator template — applicable to both Agent Team and Sub-agent modes.
- Added follow-up keyword patterns to the orchestrator description template.

### Changed

- Expanded the core principles from 2 to 4 (added CLAUDE.md registration and the evolution system).
- **Unified "evolution log" → "change log"** — Aligned the name and schema (4 columns: date / change / target / reason) across all sections.
- **Phase 1 Step 3** — Conflict analysis now builds on the Phase 0 audit result (deduplication).
- **5-4 CLAUDE.md template code block** — Fixed nested-rendering breakage (triple backticks → quadruple backticks).
- **Expanded the role-split table** — Added rows for skill list, directory structure, and change log.
- **Orchestrator template** — Added the Phase 0 context-check step and guidance on follow-up keywords.

## [1.0.1] - 2026-03-28

### Changed

- Removed duplicated content between SKILL.md and references (330 → 285 lines)
  - Phase 2-1: Replaced the execution-mode comparison table / bullets with core principles + pointer to `agent-design-patterns.md`.
  - Phase 2-3: Replaced the agent-separation bullets with a 4-axis summary + pointer to `agent-design-patterns.md`.
  - Phase 3: Replaced the agent-definition template code block with a required-section list + pointer to references.
  - Phase 5-2: Replaced the 5-row error-handling table with core principles + pointer to `orchestrator-template.md`.

## [1.0.0] - 2026-03-27

### Added

- Meta-skill for building harnesses using a 6-phase workflow.
- Six agent-architecture patterns (Pipeline, Fan-out/Fan-in, Expert Pool, Producer-Reviewer, Supervisor, Hierarchical Delegation).
- Support for both Agent Team and Sub-agent execution modes.
- Skill-generation guidance based on Progressive Disclosure.
- Orchestrator templates for both Agent Team mode and Sub-agent mode.
- QA agent integration guide (based on 7 real bug cases from actual projects).
- Skill testing & evaluation methodology (With-skill vs Without-skill comparison).
- Five production team-configuration examples (research, novel writing, webtoon, code review, migration).
