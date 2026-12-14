# Durable task records

Use a task artifact location accessible to intended readers, separate from production source unless expressly authorized. One possible layout: execution-reports/<repository>/<task-id>/ with the four Markdown records below and evidence/ for manifests, raw logs, captures and isolated drafts. Do not copy secrets or private references into public handoffs or artifacts. Preserve mandatory files even for small tasks; link shared facts rather than repeat them.

| Record | Retain |
| --- | --- |
| [STATE](../templates/STATE.md) | Coordinator-owned current snapshot: ID, goal, scope/exclusions, source authority, policy/skill pins, base/branch/PR/candidate, dependencies, risk route, gates, approvals, open decisions, actual attempts, blockers, timestamp and next owner/action. |
| [PLAN](../templates/PLAN.md) | Version/identity; goal, authorities, scope, risks, source/base/dependencies, checkpoints, ownership, criteria and methods, approved check coverage, rollback, verdict/findings and approval references. Preserve reviewed versions. |
| Approval | Approving identity and actual instruction or accessible reference with UTC timestamp, exact version/candidate/decision, scope, conditions and current status. Retain superseded or denied decisions and link the replacement or record why the approval is stale. |
| Sensitive action authorization | Separate record from owner acceptance. Retain the exact target, revision where applicable, operation, normalized material parameters, boundaries and required gate evidence per [sensitive action authorization](authority.md#sensitive-action-authorization), plus the live comparison and actual outcome or blocker. |
| Attempt | Task, role, actual session/host (unavailable if not exposed), attempt ID, scope/permissions/paths (including exclusive production or test authorship and prohibited counterpart changes), baseline or candidate, lifecycle, waits/last cursor, inspected result acceptance or rejection, invalidation reason, containment evidence, next action. |
| Evidence manifest | Criterion/gate ID, repository and full revision/tree/diff, actor/role/attempt, kind (observed / worker-reported / planned), command/method/environment, timestamp, output/exit/counts, raw evidence link, limitations, stale flag and rationale. Can be a section rather than separate file. |
| Finding | Stable ID, class/severity, candidate, location/state, evidence, impact/contract, fix and verification, owner, attempted corrections and review-thread reference. |
| [EXECUTION-LOG](../templates/EXECUTION-LOG.md) | Append-only UTC sequence of assignments, approvals, observed actions/outcomes, changes, failures, retries, corrections and evidence. Append dated amendments instead of rewriting history. |
| [REPORT](../templates/REPORT.md) | Candidate/version-linked human outcome, evidence and next decisions. Drafts get an attempt-specific destination and frozen evidence snapshot; no reporter publication right. |

For every implemented UI change, keep the intermediate candidate/preview and verified access/revision correspondence (or blocker), initial viewport scope (desktop by default or explicitly authorized alternative), smoke and limitations, independent scoped rendered verdict, owner visual decision (exact revision, including rejection/correction history), later additional viewport scope decision and authorization/visual evidence if applicable, subsequent test/extended-verification proposal and distinct owner scope approval where work is proposed (or justified no-work disposition), and final acceptance as separate state/approval records. Record denied or pending approvals, omitted checks and affected final gates. A change affecting accepted appearance or interaction behavior reopens the affected visual decision. Do not mark the intermediate checkpoint as final ACCEPTED. See [visual-first delivery](ui-ux.md#visual-first-delivery-and-test-approval).

## Worker handoff

Return task, role and actual attempt identity, candidate or exact working diff, scope touched and one result/evidence reference per assigned criterion touched. Identify omitted work and unavailable fields. For failure/correction include prior finding, what happened, actual evidence, affected gate and responsible next owner. Deliver warnings and limitations; do not imply authored tests were executed or use a green assertion count as an approval. Coordinator checks actual output authorship and diff against authorized scope and live candidate; record accepted/rejected provenance and containment for mixed or unknown authorship, and keep earlier failure evidence even if superseded. On recovery use [workflow](workflow.md), not memory of approvals or guesses about worker status.

## Status vocabulary

| Layer | Distinctions |
| --- | --- |
| Stage | PENDING (not yet eligible/accepted), RUNNING (actually dispatched), ACCEPTED (inspected valid deliverable), FAILED, BLOCKED, NOT RUN with reason, N/A with rationale. A valid failure report can be ACCEPTED while its gate fails. |
| Attempt | REQUESTED, STARTING, RUNNING, NEEDS INPUT, COMPLETED, FAILED, CANCELLED, deliberately INVALIDATED; wait timeout is an observation, not a lifecycle state. |
| Gate | Pending/unverified until sufficient evidence, then PASS / FAIL / BLOCKED / NOT RUN / N/A; plan verdict APPROVED / CHANGES REQUIRED / BLOCKED, independent review PASS / CHANGES REQUIRED / BLOCKED. Record owner decisions separately. |
| Criterion | Verified / Failed / Not run / Unverified / Conflicting evidence. Count each criterion once. |
| Task | IN PROGRESS, CHANGES REQUIRED, BLOCKED, AWAITING OWNER ACCEPTANCE, ACCEPTED (only actual acceptance of the exact candidate). Track active, queued and blocked scheduling separately where safe concurrency is unavailable. |

Before dispatch, record/reconcile the task, stage/gate, assigned scope, exact plan/candidate and live attempt; accepted unchanged gates are closed, active attempts are not duplicated. For concurrent tasks retain separate records and track shared-resource conflicts or queues. Record which evidence/gates a change invalidates, why others remain valid, and any exact-candidate correspondence; no automatic whole-workflow restart.

A passed gate, accepted worker output and satisfied prerequisite are distinct. Log policy-permitted omission separately with acceptance impact; never turn deferrals or missing evidence into PASS. If candidate changes, mark stale evidence/attempts and reopen affected gates using [workflow](workflow.md#stage-eligibility).

For every delivery retain risk classification, applicable criteria and verification methods, separate test-authoring and discretionary extended-execution decisions, and exact-candidate evidence/dispositions. Record test authoring as not needed, pending/declined approval, or authorized and needed, with evidence impact and authority where applicable. Record actual production author and verifier independently; record a distinct test-author identity and isolated write scope before assignment only for necessary authorized test changes. Do not create a fictitious role attempt or treat an unassigned test author as a production prerequisite. For web work include intended indexing classification and scoped semantic HTML/SEO evidence. A pending/declined mandatory verification remains a blocked prerequisite.
