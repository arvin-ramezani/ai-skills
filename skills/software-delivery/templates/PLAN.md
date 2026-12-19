# Plan — <task ID, version / hash>

Use the [planning contract](../references/planning.md); scale detail to risk. Keep the plan self-contained and distinguish verified facts from proposals.

- Repository, exact baseline SHA, branch/PR, plan version and task ID:
- Observable outcome and authorized scope / exclusions / behavior to preserve:
- Authorities (exact references), baseline, dependency status and assumptions:
- Applicable technical documentation: target version evidence, material API/pattern source references, applicability/fallback and unresolved gaps (or justified N/A); link shared evidence under [documentation policy](../references/technical-documentation.md):
- Verified current behavior, relevant flow, reusable patterns, source paths/symbols and gaps:
- Route / material risks / resolved decisions with rationale and constraints / unresolved decisions and blockers:
- Technical contracts: interfaces, inputs/outputs, schema, rules, authorization, validation, states, errors, compatibility and invariants:
- Implementation mapping: verified paths/symbols, current responsibility, required change and reusable patterns; proposed new paths labeled:
- Dependency-ordered checkpoints: required changes, constraints, completion criteria and permitted checks:
- Execution boundaries: permitted routine choices, escalation triggers and prohibited changes:
- Completion handoff: actual diff, criterion status, evidence, deviations, blockers and exact candidate:
- Minimal eligible roles, sequence, parallel independent work, checkpoints, worktree/file/resource ownership, role independence, prerequisites, gate invalidation and stop conditions:
- Production author and independent verifier (actual IDs when assigned), exclusive write scopes and prohibited counterpart changes; test-change disposition (not needed, pending/declined approval, or authorized and needed). Only for necessary authorized test changes, record a distinct test-author context and disjoint scope before test assignment; unavailable required-role disposition:
- Authorized commands/environments and separate authoring/execution limits:
- For every implemented UI change: authorized initial viewport scope (desktop by default, or explicitly authorized alternative), proportionate minimum safe preview checks and independent rendered assessment, exact draft/private preview authority, access/revision verification and visual acceptance checkpoint. Additional viewport scope decided only after initial visual acceptance. No automated visual tests for visual-only delivery; any necessary later UI test or extended verification remains pending separate post-visual scope approval. Record mandatory final gates/non-UI prerequisites, deferred dimensions and justified no-work dispositions.
- Risk-based verification: each criterion mapped to evidence, including alternative methods if no new tests; separate owner authorization for all new/changed automated tests and discretionary extended execution; visual tests only on specific owner request. Mandatory gaps block final readiness.
- Web changes: route visibility/index intent, scoped mandatory semantic HTML, applicable technical/on-page SEO and accessibility criteria; evidence and justified exclusions:
- Evidence and artifact delivery, rollback or safe recovery:

| Criterion ID and source | Observable outcome / negative cases / states | Method, endpoints/units/ranges as applicable | Role and evidence |
| --- | --- | --- | --- |

- Independent reviewer and verdict on exact plan; findings, decisions, resolved corrections:
- Complete plan delivery reference:
- Owner approval status, actual instruction/reference and UTC, exact version, scope and conditions:
