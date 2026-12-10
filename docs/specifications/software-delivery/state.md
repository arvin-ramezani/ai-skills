# Durable task state, evidence and reporting

Covers REQ-11/12 and P06/P08/P09/P12/P13. Draft contracts, not runtime files. D05/D09 govern shared defaults. Keep Conductor's existing Markdown plan/report/log and Codex standalone HTML behavior until explicit migration. Store task artifacts outside production source unless specifically authorized; keep credentials/private inputs out of public issues, reports and logs.

## Artifact contract

Proposed task-local directory: execution-reports/<repository>/<task-id>/ with STATE.md (coordinator-owned current snapshot), versioned PLAN.md, REPORT.md, append-only EXECUTION-LOG.md and evidence/ (manifest, raw logs, visual captures, report drafts). No new database or service. Preserve Conductor mandatory artifacts; compact state may reference existing files instead of duplicating content. Use accessible verified links across hosts. No reliance on memory for exact state or approval.

| Record | Required fields |
| --- | --- |
| Task state | ID, goal, scope/exclusions, source authority, pinned policy and skill versions, base/branch/PR/current candidate, route, dependencies, required gates, owner approvals, open decisions, workers/attempts, blockers, next action/owner, timestamp |
| Plan | Version/identity, outcome, authoritative sources, inclusion/exclusions, decisions, baseline/dependencies, risks, sequence/checkpoints, role/ownership, criterion IDs and methods, authorized checks, evidence delivery, independent verdict/findings, approval record |
| Approval | Actual owner instruction or accessible reference, timestamp, exact plan/candidate/decision version, approved scope, conditions/exclusions, superseded approval if material change |
| Worker attempt | Task/role, real session ID/host (unavailable if not exposed), attempt ID, assigned scope, baseline/candidate, allowed actions/paths, status, last cursor, accepted/rejected output, invalidation reason, containment evidence, next action |
| Evidence | Criterion/gate ID, task/candidate (repository, full SHA/tree/diff), actor and role/attempt, method/command and environment, timestamp, observed result/exit/counts, evidence path/link, limitations, source type (observed, worker-reported, planned), stale/invalidated status and rationale |
| Finding | Stable ID, type/severity, exact candidate, location/state, evidence, impact/contract, required outcome, verification, owner, correction attempts and review-thread reference |
| Log entry | UTC timestamp, stage, role/session, input and actual outcome, ref/action, approvals, checks/reviews/failures/retries, decision/evidence links. Append corrections rather than rewrite history. |
| Report draft | Attempt-specific destination, task and frozen candidate identity, evidence and gate snapshot; no final publication permission for reporter |

A worker returns role/candidate, one result and traceable evidence per assigned criterion touched (test authoring not execution), unresolved action and owner. Missing fields are unknown, not invented. Coordinator checks outputs against current candidate, records acceptance or rejection, and retains earlier failure evidence. Candidate changes reopen affected gates and mark stale attempts. Before resuming, check current state, refs, artifacts, real worker status and unsafe writes; never replay completed mutations blindly.

## Status vocabulary

Stage lifecycle: PENDING (not yet eligible/accepted), RUNNING (actual dispatched work), ACCEPTED (coordinator inspected valid result), FAILED (observed failure), BLOCKED (missing prerequisite/authority/evidence), NOT RUN (explicitly unexecuted, with reason), N/A (not applicable with rationale). A completed worker turn alone is not ACCEPTED. A gate has PASS / FAIL / BLOCKED / NOT RUN / N/A and may be pending/unverified while waiting; plan review APPROVED / CHANGES REQUIRED / BLOCKED and independent review PASS / CHANGES REQUIRED / BLOCKED. Criterion evidence Verified / Failed / Not run / Unverified / Conflicting evidence, count each criterion once. Keep these levels distinct; a test pass is not a review verdict. Never claim PASS for missing, stale or conflicting evidence.

Overall task: IN PROGRESS, CHANGES REQUIRED, BLOCKED, AWAITING OWNER ACCEPTANCE, or ACCEPTED (actual exact-candidate owner acceptance). Required unresolved blockers prevent acceptance-ready. An allowed deferred gate remains disclosed as NOT RUN; specify whether it still prevents acceptance. No automatic merge/deploy.

## Report and delivery

Reporter receives frozen accepted evidence and writes only an isolated draft. Coordinator confirms no obsolete worker/process can alter candidate, evidence, draft or final destination, checks exact live HEAD, verifies content and publishes a single accepted report. Candidate change invalidates affected draft and gates; repeat only after write containment. Terminal blocker may be reported after freezing affected evidence; if containment unverified, provide provisional status in chat, keep final publication pending. Do not claim #13 is merged; these are proposed safeguards pending review.

Canonical human report proposal (D05): English Markdown REPORT.md with optional readable standalone HTML derived from same evidence; existing Codex/Task Reporting HTML contract retained until migration. For optional HTML use safe escaping, offline/mobile readability and separate approved styling policy (PR #12 provisional). No duplicate canonical evidence source. Report objective/status, exact repo/issue/PR/base/HEAD, approved scope/exclusions, changes, roles/substitution, criterion results, separate gates with evidence and limitations, findings/correction history, unresolved decisions, visual review links, next owner action/manual acceptance steps and merge/deploy status. Do not count same criterion repeatedly or convert report into a review.

Notify owner in original conversation at plan approval, material change/blocker, verification/review verdict and final delivery. Supply accessible full plan, report, log, required visual evidence, exact PR HEAD and exact needed action. Verify links where possible; if unavailable disclose and include essential content in chat. No claim of delivery or acceptance without evidence.
