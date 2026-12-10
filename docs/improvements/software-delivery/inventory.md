# Baseline inventory and ownership

Snapshot: main at `6b9141248ee8d1426c2c87c2b88cdabebf20313b`. This inventory is descriptive, not a replacement for any existing skill.

## Existing skills

| Skill | Current owner responsibility | Reuse / boundary |
| --- | --- | --- |
| [codex-orchestration](../../../skills/codex-orchestration/SKILL.md) | Delivery coordination, native delegation, role handoffs, session recovery, integrated verification, report adapter | Main migration source; preserve explicit invocation, permissions and honest fallback |
| [test-engineering](../../../skills/test-engineering/SKILL.md) | Risk-based test strategy, behavior tests, diagnosis and test review | Test writer/verifier use as applicable; orchestration assigns execution permission; preserve mandatory [database safety](../../../skills/test-engineering/references/database-testing.md) |
| [task-reporting](../../../skills/task-reporting/SKILL.md) | Standalone English HTML report or worker handoffs | Keep standalone interface compatible until reporting decision approved |
| [context-engineering](../../../skills/context-engineering/SKILL.md) | Documentation authority, routing, restructuring/preservation | Own document structure; avoid duplicate canonical rules |
| [doc-strategy-engineer](../../../skills/doc-strategy-engineer/SKILL.md) | Feature specs, documentation strategy and optional memory lifecycle | Author specs, not orchestration runtime state authority |
| [software-architecture-advisor](../../../skills/software-architecture-advisor/SKILL.md) | Requirement-driven architecture, integrations and ADRs | Invoke for material architecture risk, not routine coding |
| [ux-flow-designer](../../../skills/ux-flow-designer/SKILL.md) | Journeys, states, accessibility interactions and heuristic review | Use for flow/behavior; explicitly excludes typography, spacing and visual polish |
| [content-strategy-architecture](../../../skills/content-strategy-architecture/SKILL.md) | Public content architecture, positioning and UX handoff | Public surfaces only; not final UI |
| [product-information-architecture](../../../skills/product-information-architecture/SKILL.md) | Functional application IA and role visibility | Not authorization enforcement, database design or final UI |
| [react-19](../../../skills/react-19/SKILL.md) | React 19 TypeScript and Compiler-aware work | Add relevant framework/project guidance for Next.js-specific work |

Finding: no dedicated visual design-quality skill in this snapshot. A UI/UX review role needs explicit visual criteria and suitable expertise, not an assumption that UX Flow Designer covers visual styling. A new specialist skill is not automatically required.

## Orchestration source map

- [Codex entry](../../../skills/codex-orchestration/SKILL.md): invocation, default roles, actual execution routing, evidence, corrections and reporting.
- [Conventions](../../../skills/codex-orchestration/references/conventions.md): opt-outs, role ordering, verification failure and reviewer resumption.
- [Capabilities](../../../skills/codex-orchestration/references/capabilities.md) and [sources](../../../skills/codex-orchestration/references/sources.md): dated client evidence (2026-11-13), not current guarantees.
- [Lifecycle](../../../skills/codex-orchestration/references/session-lifecycle.md): session creation, messaging permissions, waits, continuation and recovery.
- [Shared state](../../../skills/codex-orchestration/references/shared-state.md): explicit coordinator-owned state, isolation of external resources, cross-host handoffs.
- [Prompt patterns](../../../skills/codex-orchestration/references/prompt-patterns.md): scoped executor, worker and reviewer prompts.
- [Reporting](../../../skills/codex-orchestration/references/reporting.md) and [standalone worker contract](../../../skills/task-reporting/references/worker-output-guide.md): criterion-linked evidence, separate unexecuted/missing/conflicting states and HTML output.
- Owner-supplied ORCHESTRATION-v0.3.md: inspected actual Sections 1–12; file SHA-256 `07af56e78973bb9f9b974304c7eefaea7061d9525cdaebd344bcbed0ebb6cc44`. Historical status in file: proposed replacement pending owner approval. Subsequent explicit owner instruction (2026-12-10) adopted v0.3 for future tasks and remaining verification/review stages, preserving existing approvals, task boundaries, execution history and repository state. This is the governing Conductor baseline; runtime compliance is unverified, and the shared framework is still a proposal. Original policy and authorization remain owner-controlled, not committed publicly.

## Packaging and repository conventions

The [catalog README](../../../README.md) defines portable, self-contained skills under skills/, with installed copies under .agents/skills/ globally or per project. Do not maintain competing vendor copies. Native discovery is not guaranteed on every platform.

- [Installer](../../../scripts/install_skill.py): copies the selected skill directory, replacing that destination only; it is optional existing tooling.
- [Packager](../../../scripts/package_skill.py): checks SKILL.md frontmatter and direct relative links, rejects escaping/missing references, produces a root-level SKILL.md ZIP. This is structural validation, not semantic or runtime validation.
- Existing agent metadata lives in agents/openai.yaml for several skills; check metadata consistency if used. Do not require platform-specific metadata for a neutral package without justification.
- No root AGENTS.md at the audited tree. [Context Engineering policy](../../../skills/context-engineering/references/policy.md) supplies one-owner and navigation guidance. Existing [forward-test matrix](../content-product-ia-forward-test-matrix.md) distinguishes author-reported manual scenarios from independent or automated verification.
- No new scripts or executable dependencies are needed for the Phase 1 documents or proposed first runtime workflow. Manual copy/retrieval of pinned Markdown remains a valid distribution route.

## Concurrent work (provisional, not merged authority)

| PR | Observed draft HEAD | Implication for Phase 2 |
| --- | --- | --- |
| [#13](https://github.com/arvin-ramezani/ai-skills/pull/13) | f996fd01dae8040f19188fda480347cb434b35fa | Prerequisite-based scheduling, coordinator acceptance, stale writer containment, candidate-specific gates and isolated report drafts; preserve/reconcile if accepted |
| [#12](https://github.com/arvin-ramezani/ai-skills/pull/12) | b82f94d1c32672b9bf85f83c925623e08ec836c6 | Dark readable HTML report preference; preserve presentation separately from evidence semantics if accepted |
| [#7](https://github.com/arvin-ramezani/ai-skills/pull/7) | Open at discovery | Context Engineering scanner regression coverage; outside delivery audit changes |

PRs #12 and #13 both affect the reporting adapter. Re-read their final accepted diffs and resolve any overlap before editing that area. Do not retarget, cherry-pick or merge either in this phase.
