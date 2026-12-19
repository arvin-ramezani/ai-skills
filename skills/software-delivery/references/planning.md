# Implementation-ready planning

Apply whenever the planning stage is required. Scale depth to risk and complexity; do not create a mandatory research fan-out or repeat an approved unchanged plan.

## Investigation and synthesis

The coordinator establishes the authorized outcome, source pin, baseline, risk and worker capabilities. Assign a dedicated actual planner context. For material independent unknowns, the coordinator may dispatch read-only researchers or qualified specialists concurrently when safe; the planner may investigate directly for simpler work. Workers return evidence to the coordinator, who routes it to the planner and resolves dependencies. No worker delegates further.

Inspect applicable repository instructions, approved requirements and decisions, architecture, existing source and tests, integration boundaries and version-matched documentation. Trace actual behavior through relevant entry points, data flow, state and failure paths. Identify reusable patterns, exact paths/symbols and gaps. Separate verified facts, assumptions, proposals and unresolved decisions. Research handoffs identify baseline, source locations, findings, applicability, conflicts and limitations; do not substitute summaries for material source inspection.

The planner's assignment ends at the plan handoff or plan correction. It may inspect source and existing tests read-only, but cannot implement production or run implementation checks. The coordinator must provide the full reviewed plan or a readable full artifact before asking for owner approval. Dispatch production to a distinct eligible worker after approval.

The planner synthesizes one coherent plan using [PLAN](../templates/PLAN.md). Resolve routine engineering choices within approved authority; escalate material product, architecture, security, data-integrity or scope decisions to the owner. Block dependent planning/authoring on unresolved material contradictions or missing evidence. Do not invent approvals, APIs, paths or contracts. Use the [technical documentation policy](technical-documentation.md).

## Output contract

Provide a self-contained implementation contract usable by a fresh production worker without the planning conversation. Include the following proportionately; justify genuinely inapplicable items rather than inventing detail:

- Exact task, plan version, repository baseline, branch/PR and dependency state; observable outcome and authoritative sources.
- Verified current behavior, relevant flow, reusable capabilities and gap; scope, exclusions and behavior to preserve.
- Resolved engineering decisions, rationale and constraints; explicit unresolved decisions and blockers.
- Applicable technical contracts: inputs/outputs, interfaces/schema, business rules, authorization, validation, state transitions, errors, compatibility and invariants.
- Verified implementation mapping: repository-relative paths/symbols, current responsibility, required change and existing patterns. Label proposed new paths as proposed.
- Dependency-ordered, coherent end-to-end checkpoints with required changes, constraints, completion criteria and permitted checks. Do not split solely by file/layer/size.
- Stable observable acceptance criteria linked to requirements, negative paths and relevant regressions; evidence methods, commands/environment, expected outcomes, responsible roles and deferred/prohibited checks.
- Execution boundaries, permitted routine local choices, escalation triggers, rollback/recovery and completion handoff (actual diff, criterion status, evidence, deviations, blockers and exact candidate).

Use decision tables, flow diagrams or pseudocode only when they materially reduce ambiguity. Avoid duplicating specifications, prescribing routine syntax, or requiring a particular model. Preserve test authorization, independent authorship, UI visual-first and all other applicable gates. Planned checks are not execution permission or evidence.

## Independent readiness review

The coordinator sends the complete exact plan and accessible source evidence to a distinct plan reviewer. The reviewer independently inspects material sources and checks all applicable output-contract items, actual repository grounding, traceability, architecture/security/design risks, negative paths, dependency ordering, reuse, verification sufficiency and whether a fresh production worker can execute without resolving material decisions. Return APPROVED only when ready; CHANGES REQUIRED with essential actionable findings for correctable deficiencies; BLOCKED for missing prerequisites or unresolved material decisions. No implementation verdict or edits. The coordinator routes corrections to the planner and reuses the reviewer where possible. Record exact plan version and separate owner approval under [authority](authority.md). Do not dispatch dependent authoring before applicable gates close.

## Evaluation scenarios (not runtime evidence)

- Simple task: planner investigates directly, produces a proportionate complete plan, distinct reviewer checks it.
- Complex task: independent research evidence is consolidated into one plan; conflicts and missing material contracts block dependent work.
- Rejected plan: planner corrects findings; reviewer reassesses the exact revised plan.
- Fresh production worker: receives approved plan and source references without prior conversation; material ambiguity is escalated, not guessed.
- Missing native worker: affected stage blocks or uses an expressly authorized genuine handoff where permitted; coordinator never substitutes.
- Production correction: actual production worker owns edits; coordinator inspects provenance and integrates; no test author if tests are not authorized/needed.
