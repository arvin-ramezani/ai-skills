# Implementation-ready planning

Apply whenever the planning stage is required. Scale depth to risk and complexity; do not create a mandatory research fan-out or repeat an approved unchanged plan.

## Investigation and synthesis

The coordinator establishes the authorized outcome, source pin, baseline, risk and worker capabilities. Assign a dedicated actual planner context. For material independent unknowns, the coordinator may dispatch read-only researchers or qualified specialists concurrently when safe; the planner may investigate directly for simpler work. Workers return evidence to the coordinator, who routes it to the planner and resolves dependencies. No worker delegates further.

Inspect applicable repository instructions, approved requirements and decisions, architecture, existing source and tests, integration boundaries and version-matched documentation. Trace actual behavior through relevant entry points, data flow, state and failure paths. Identify reusable patterns, exact paths/symbols and gaps. Separate verified facts, assumptions, proposals and unresolved decisions. Research handoffs identify baseline, source locations, findings, applicability, conflicts and limitations; do not substitute summaries for material source inspection.

The planner's assignment ends at the plan handoff or plan correction. It may inspect source and existing tests read-only, but cannot implement production or run implementation checks. The coordinator must provide the full reviewed plan or a readable full artifact before asking for owner approval. Dispatch production to a distinct eligible worker after approval.

The planner synthesizes one coherent plan using [PLAN](../templates/PLAN.md). Resolve routine engineering choices within approved authority; escalate material product, architecture, security, data-integrity or scope decisions to the owner. Block dependent planning/authoring on unresolved material contradictions or missing evidence. Do not invent approvals, APIs, paths or contracts. Use the [technical documentation policy](technical-documentation.md).

## Required plan production

The planner delivers the complete task-specific plan in the [template](../templates/PLAN.md), as readable Markdown or full text when file output is unavailable. Use an authorized task artifact location, outside canonical project documents unless explicitly requested. Return the artifact reference, version and baseline plus a brief handoff. A chat summary, list of intended changes or worker completion message is insufficient. Do not write review findings into canonical documents.

The coordinator opens the actual artifact and checks each applicable section for concrete repository evidence and decisions. Reject missing sections, placeholders, vague instructions such as preserve concurrency without an ordering contract, or unverified paths presented as facts. Return specific gaps to the planner for correction. The coordinator must not invent or write missing plan content. If no artifact route exists, require the full plan in the worker response and retain it in the task context.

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

The coordinator sends the complete exact plan and accessible source evidence to a distinct plan reviewer. The reviewer must open the full artifact and verify its version and baseline. If only a summary is available, return BLOCKED and request the actual artifact. Review each applicable template section against source evidence; record covered sections, omissions, essential findings and the exact plan version in the verdict. Missing implementation mapping, material contracts, ordered checkpoints or criterion-to-verification mapping require CHANGES REQUIRED. An APPROVED verdict on an approach summary cannot approve a full plan. The reviewer independently inspects material sources and checks all applicable output-contract items, actual repository grounding, traceability, architecture/security/design risks, negative paths, dependency ordering, reuse, verification sufficiency and whether a fresh production worker can execute without resolving material decisions. Return APPROVED only when ready; CHANGES REQUIRED with essential actionable findings for correctable deficiencies; BLOCKED for missing prerequisites or unresolved material decisions. No implementation verdict or edits. The coordinator routes corrections to the planner and reuses the reviewer where possible. The coordinator compares the verdict's artifact reference and version with the full artifact to be presented. On mismatch or insufficient review, keep the gate blocked. Present the full reviewed plan or a readable link plus the independent verdict and unresolved decisions in the original conversation. Record exact plan version and separate owner approval under [authority](authority.md). Do not dispatch dependent authoring before applicable gates close.

## Evaluation scenarios (not runtime evidence)

- Simple task: planner investigates directly, produces a proportionate complete plan, distinct reviewer checks it.
- Complex task: independent research evidence is consolidated into one plan; conflicts and missing material contracts block dependent work.
- Rejected plan: planner corrects findings; reviewer reassesses the exact revised plan.
- Fresh production worker: receives approved plan and source references without prior conversation; material ambiguity is escalated, not guessed.
- Missing native worker: affected stage blocks or uses an expressly authorized genuine handoff where permitted; coordinator never substitutes.
- Production correction: actual production worker owns edits; coordinator inspects provenance and integrates; no test author if tests are not authorized/needed.
