# Changelog

This project follows [Semantic Versioning](https://semver.org/).

## [1.2.0] - 2026-04-08

### Changed

- Simplified the `CLAUDE.md` registration policy by replacing full context registration with pointer registration. `CLAUDE.md` now keeps only trigger rules and change history; agent lists, skill lists, directory structure, and detailed execution rules remain in `.claude/agents/`, `.claude/skills/`, and the orchestrator skill as the single source of truth.
- Removed the temporary sync step from Phases 3 and 4. Final pointer registration now happens once in Phase 5-4.
- Reframed core principle 3 from "register harness context in `CLAUDE.md`" to "register a harness pointer in `CLAUDE.md`."
- Removed the `CLAUDE.md` vs orchestrator responsibility table because the pointer policy makes it unnecessary.

### Added

- Added Phase 2-1 hybrid execution mode, mixing Agent Teams and Subagents by phase. Documented common combinations such as parallel gathering -> consensus integration, team generation -> independent verification, and phase-by-phase team reconfiguration.
- Added a Phase 2-1 execution mode comparison table covering Team, Subagent, and Hybrid modes plus a three-step decision sequence.
- Added a Phase 5-0 hybrid orchestrator pattern that requires each phase to declare its execution mode explicitly.
- Added return-value-based data passing for Subagent mode in Phase 5-1 alongside message, task, and file-based strategies.
- Added recommended data-passing combinations for Subagent and Hybrid flows in Phase 5-1.

## [1.1.0] - 2026-04-05

### Added

- Added Phase 0 state audit to inspect the current harness before execution and route into new build, existing expansion, or maintenance flows.
- Added an expansion-phase selection matrix that states which phases are required for agent additions, skill additions, and architecture changes.
- Added temporary `CLAUDE.md` sync during Phases 3 and 4 so agent and skill creation was reflected immediately if a session stopped mid-run.
- Added Phase 5-4 harness context registration in `CLAUDE.md`, including team structure, skill list, execution rules, directory structure, and change history, along with a `CLAUDE.md` vs orchestrator responsibility table.
- Added Phase 5-5 follow-up support by requiring follow-up keywords in orchestrator descriptions and a context check step that distinguishes initial runs, partial reruns, and new runs.
- Added guidance for updating an existing orchestrator instead of recreating it during incremental expansion.
- Added a Phase 7 harness evolution loop: collect feedback, map it to the correct artifact, record the change, and trigger further evolution when patterns repeat.
- Added a Phase 7-5 maintenance workflow with four steps: audit, incremental change, `CLAUDE.md` sync, and verification.
- Added maintenance trigger keywords to the skill description, including harness audit, harness status, and agent/skill synchronization requests.
- Expanded the deliverables checklist to include `CLAUDE.md` sync completion, change history updates, and Phase 0 context checks.
- Added Phase 0 context checking to the orchestrator template for both Agent Team and Subagent modes.
- Added follow-up keyword patterns to the orchestrator description template.

### Changed

- Expanded the core principles from two to four by adding `CLAUDE.md` registration and harness evolution.
- Standardized terminology from "evolution log" to "change history" everywhere, including the four-column schema: date, change, target, and reason.
- Updated Phase 1 Step 3 so conflict analysis is based on Phase 0 audit results, removing duplicated guidance.
- Fixed nested rendering in the Phase 5-4 `CLAUDE.md` template by changing the sample block from triple backticks to quadruple backticks.
- Expanded the responsibility table with skill list, directory structure, and change history rows.
- Extended the orchestrator template with a Phase 0 context check and follow-up keyword guidance.

## [1.0.1] - 2026-03-28

### Changed

- Removed duplicated material between `SKILL.md` and the reference docs (330 lines -> 285 lines).
  - Phase 2-1 now points to `agent-design-patterns.md` for the full execution mode table and detailed bullets.
  - Phase 2-3 now uses a four-axis summary plus a pointer to `agent-design-patterns.md`.
  - Phase 3 now lists required agent definition sections and points to the reference templates instead of embedding the full template.
  - Phase 5-2 now keeps the core error-handling principles in `SKILL.md` and points to `orchestrator-template.md` for the full strategy table.

## [1.0.0] - 2026-03-27

### Added

- 6-phase harness-building meta-skill workflow.
- Six agent architecture patterns: Pipeline, Fan-out/Fan-in, Expert Pool, Producer-Reviewer, Supervisor, and Hierarchical Delegation.
- Support for Agent Team and Subagent execution modes.
- Progressive Disclosure guidance for skill generation.
- Orchestrator templates for Agent Team mode and Subagent mode.
- QA agent integration guide based on seven real bugs found in a production project.
- Skill testing and evaluation methodology, including with-skill vs without-skill comparison.
- Five real-world team configuration examples: research, novel writing, webtoon production, code review, and migration.
