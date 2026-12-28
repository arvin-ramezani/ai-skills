# Versions and compatibility

## 0.8.2 — scannable documentation candidate

- Require one independent rule per bullet, with its condition and observable outcome together; number rules when order matters and use bullets for multiple field definitions. Prefer concise prose for single concepts, and tables only when they help. Preserve exact schemas and every normative requirement.
- Reject dense multi-rule prose in applicable existing reviews even when technically correct. Preserve all artifact boundaries, roles, approvals, security and verification gates. No additional gate, artifact or automatic migration of existing pins.

## 0.8.1 — documentation clarity candidate

- Require plain, direct, concise wording for specifications, interface contracts, implementation plans and reports. Separate conditions and outcomes, retain required precision and invariants, and reject materially unclear or unnecessarily complex writing in existing reviews.
- Preserve artifact boundaries and all existing roles, approvals, security and verification gates. No additional review stage or mandatory artifact; existing pins are unchanged until an authorized migration.

## 0.8.0 — scoped artifact boundaries candidate

- Separate specifications, shared interface contracts and implementation plans by purpose. Choose only the artifacts needed for the authorized outcome, including specification- or contract-only creation and revision; retain all applicable approvals and gates.
- Reuse accepted canonical sources and qualified compatible planning/design and independent review contexts; avoid duplicated requirements, mandatory new roles and document-driven implementation authorization. Preserve security invariants, coordinator/author independence, verification and test-authorization policies.
- Proposed only; historical specification snapshots and existing task pins remain unchanged. Review and explicit adoption are separate; no automatic migration or activation.

## 0.7.0 — compact planning contract candidate

- Default to four sections, retaining the technical decisions and verification detail required by complexity and risk.
- Keep execution history in task state and review one complete replacement artifact when the plan changes. Preserve independent workers, approval gates, testing and security policies.
- Proposed only; no automatic migration or activation.

## 0.6.1 — dispatch, planning and review evidence candidate

- Honor authorized planning exceptions in dispatch and allow bounded correction planning without repeat owner approval.

- Separate planning contexts from production authors, require explicit implementation worker dispatch and independent code/security verdicts, and record actual candidate-bound evidence before closing gates.
- Keep approved plans closed for routine implementation-review corrections. Route findings to authors and affected re-verification; request fresh owner approval only for material changes.
- Add requirement-level readiness challenges for races, failures and acceptance evidence; record progress and decisions in living plans and define a shallow-plan regression evaluation.
- Require a complete task-specific plan artifact, source-grounded implementation map and acceptance matrix. Independently review the exact artifact and present it in full before owner approval; block summaries or inaccessible plans.
- Preserve prior pins and approvals. No automatic migration or activation.

## 0.6.0 — coordinator-only and implementation-ready planning candidate

- Clarifies native production-worker eligibility on the authorized platform and requires a separate worker for final report drafting. The coordinator validates and publishes reports, and blocks unavailable reporting rather than authoring it.

- Enforces coordinator-only delivery across supported routes, including dedicated planning and production workers and worker-owned corrections. Explicit bounded invocation permits necessary native delegation within actual permissions; missing capability blocks affected stages or requires a permitted authorized genuine handoff.
- Adds risk-proportionate repository investigation, a self-contained implementation plan contract and independent readiness review. Preserves existing approval, test authorization, UI/UX, verification and independence safeguards.
- Proposed policy amendment; prior pins remain unchanged. Independent review, package checks, native runtime evaluation and explicit adoption remain separate.

## 0.5.0 — version-aware documentation candidate

- Requires focused technical documentation retrieval and inspection before applicable planning, authoring, corrections and independent verdicts. Prefer Context7 when actually available, confirm target and served versions, and fall back to official version-matched evidence when necessary.
- Reuse shared documentation references within existing task evidence and require independent source inspection and applicability conclusions. Unresolved material gaps block affected work; documentation is not execution evidence. No new role, test phase, external dependency or route change.
- Proposed minor policy version; existing gates, author separation, native orchestration and active task pins remain unchanged. Review, runtime evaluation and explicit adoption remain separate.

## 0.4.0 — desktop-first and stage-bound orchestration candidate

- Closes approved unchanged plan gates, prohibits implementation code/security review during planning, and makes specialist selection, duplicate dispatch prevention, correction routing and evidence reuse explicit. Allows provisional independent static code inspection during verification only with frozen inputs; final PASS and dependent reviews require satisfied applicable prerequisites, without mandatory-order bypass.
- Defaults visual-only delivery to desktop implementation (or explicitly authorized alternative initial viewport scope), minimum static/browser verification and proportionate independent rendered UI/UX assessment for every change. Verify preview access/revision, correct findings or owner rejection and obtain initial visual acceptance before deciding additional viewport scope. No routine automated visual tests or test phase; preserve mandatory safeguards and assess overall authorized experience.
- Supports task-level and worker-level concurrency through actual native Conductor capabilities with isolation, independent gates and conflict serialization. No external orchestration infrastructure or mandatory alternative apps; existing optional adapters and prior pins remain intact.
- Proposed minor version for behavior changes; not released, activated or migrated. Exact-candidate review and native runtime evaluation remain separate.

## 0.3.0 — visual-first UI delivery candidate

- Introduces a risk-proportionate intermediate safe draft/private-preview checkpoint for every implemented UI change, including narrow fixes, before comprehensive UI verification, followed by explicit exact-candidate owner visual acceptance and a separate owner approval of proposed UI test authorship and extended verification scope.
- Defaults to no automated visual tests unless specifically requested by the owner; requires separate authorization for any new/changed automated tests, and risk-based evidence for every applicable criterion across all project stages. Keeps mandatory security, data, legal and repository safeguards, independent authorship and release gates.
- Removes the test-author assignment prerequisite from no-new-test and pre-approval production routes; preserves independent verification and distinct author contexts for necessary authorized test changes.
- Requires scoped semantic HTML and risk-based technical/on-page SEO applicability for web changes, without automatic specialist audits or new tests.
- Proposed minor policy version only; no release, activation, or migration of existing task pins.

## 0.2.1 — independent authorship enforcement candidate

- Makes the existing production/test separation an explicit entry-point invariant and checks actual author identities, exclusive write scope and diff provenance before integration, including corrections and resumed goals. No-new-tests and delegation exclusions do not authorize mixed authorship.
- Clarifies that existing permitted self-checks are not test authoring or independent verification. Missing independent test-author capability blocks that stage, rather than allowing self-authored tests.
- This is a proposed patch revision, not a released or adopted version. Active tasks retain their governing pins until explicitly migrated; other skills and historical specification snapshots are unchanged.

## 0.2.0 — standalone governance candidate

- Reconciles missing Conductor governance safeguards into this package, including separate workstream and worker ownership, qualified independent reviews, and required Markdown delivery. When explicitly adopted, its pinned entry, references, selected adapter and templates stand alone; no separate orchestration policy attachment is needed.
- Preserves the shared D06 task-specific writer route and limits standing Dot authorization to a verified owner-and-Dot binding. Maintains exact PR and sensitive-action authorization boundaries.
- Distinguish the exact reviewed candidate revision from the label. This entry is not a tag, release, owner acceptance, activation, or permission to migrate existing tasks. Legacy skill interfaces remain unchanged.

## 0.1.0 — initial candidate

Exact previously accepted package baseline: `4d2825bc26b1142b3e2a1c1ec9a18c9890b69e0d`.

- Introduces one self-contained Software Delivery entry, focused policy references, thin host adapters, and Markdown state, plan, report and log templates.
- Documents exact-version retrieval, optional installer and neutral archive paths for controlled distribution. A package version is not a published release or active policy.
- Clarifies that explicitly authorized Conductor-on-Dot tasks use native Dot workers, not Codex. The general D06 default and separate host adapters are unchanged.
- Retains `codex-orchestration`, `test-engineering`, `task-reporting`, and other existing skills unchanged. No alias, wrapper, migration or mandatory sibling dependency.

## Choosing an interface

| Interface | Compatibility boundary |
| --- | --- |
| `software-delivery` | Explicitly select this package for an adopted, pinned task. Canonical Markdown with optional HTML from the same evidence. See [entry](SKILL.md). |
| `$codex-orchestration` | Continue to use the existing separately versioned legacy entry when it governs the task. This candidate does not redirect that invocation or reinterpret its workflow/reporting defaults. |
| Standalone `task-reporting` | Current HTML interface and evidence contracts stay unchanged. Optional specialist use does not alter this package's canonical outcome. |

Host discovery, uploads, native delegation, separate desktop work and command execution vary. [Codex](adapters/codex.md), [Conductor](adapters/conductor.md), and [ChatGPT](adapters/chatgpt.md) describe conditional routes, not verified account support. Static checks and disposable package tests do not establish end-to-end invocation; use exact-candidate evidence to distinguish exercised capabilities from NOT RUN.

## Upgrade and rollback

1. Record the human version and exact immutable source SHA plus skill path, and identify the selected installed/retrieved copy. Keep a recoverable copy of the prior verified package and any task pins. Do not use “latest” as a reproducible version.
2. Examine changes and upstream/compatibility impact before replacement. Verify the selected package and actual route in isolation; explicitly authorize adoption only after review and evidence. Obtain separate authority before migrating active tasks or changing legacy consumers.
3. For an approved active migration, record prior and new pins, authority, impact and reason. Keep scope, approvals, findings and prior evidence intact; reopen and rerun affected gates. Keep unaffected tasks on their original pins. If pin recovery fails, block its dependent work unless there is a reviewed, explicitly approved migration.
4. To roll back, obtain explicit authority for the affected scope and restore only the earlier verified package/copy and exact pin. Check discovery or retrieval selects it, reassess affected gates, and retain prior approval and evidence records. Do not undo unrelated source changes or silently alter task history.
