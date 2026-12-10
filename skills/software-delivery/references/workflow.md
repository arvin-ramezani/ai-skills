# Delivery workflow

## Stage eligibility

Only the coordinator dispatches, accepts outputs and integrates. Workers report back without further delegation; reject and contain any unauthorized downstream work. Inspect actual scope, candidate, outputs, evidence and criteria before accepting a handoff. Accepting a valid failure report or CHANGES REQUIRED verdict never passes its gate. Worker exit, turn completion, queue/idle state or wait timeout alone proves neither.

A dependent stage starts only after **all** applicable prerequisites are met for the relevant plan/candidate: accepted deliverable, APPROVED plan review, explicit required owner approval, or sufficient evidence for gate PASS, as applicable. N/A with rationale or NOT RUN with authorized omission/deferral qualifies only if policy permits proceeding without that prerequisite, with authority, scope, residual risk and acceptance impact logged. Neither is PASS. Pending/running, FAIL, BLOCKED, CHANGES REQUIRED, missing/stale/insufficient or conflicting evidence do not unlock required gates. Do not dispatch downstream workers just to wait. Authorized diagnosis, correction, recovery and terminal-blocker reporting can address blocked states without satisfying downstream gates.

| Stage | Entry and next action |
| --- | --- |
| Intake/research | Known task and authorized read scope; verify baseline, source, risk, capability and conflicts. Parallelize only independent research. |
| Plan | Sufficient inputs; define sequence, risks, approvals, ownership, authorized checks, criteria, rollback and evidence. |
| Independent plan review | Review complete version against source and meaningful negative cases. Return changes to planner, or block dependents. |
| Owner plan approval | Where required, deliver full independently approved version and obtain exact approval as in [authority](authority.md). |
| Authoring | Required approvals and stable contracts; assign scoped production and, where required, independent test author. Parallel only with stable interfaces and safe isolated ownership/resources. |
| Integration | Inspect and accept applicable author outputs, verify actual diffs, scope, conflicts and tree/commit correspondence. Coordinator alone integrates accepted work. |
| Verification | Integrated stable candidate, accepted applicable authorship and no unsafe competing writer. Independent verifier executes only authorized checks. Failure goes to independent diagnosis. |
| Reviews | Applicable verification prerequisites passed (or policy-permitted exception as above) before independent code review. For Codex, code review PASS or policy-permitted omission before separate security review; unresolved code findings or failures block it. Other specialist/design reviews follow their approved prerequisites. Parallelize only genuinely independent eligible reviews. |
| Correction | Independently diagnose, route to responsible author within scope, reintegrate and reopen all affected gates. |
| Reporting | All applicable pre-acceptance prerequisites satisfied for acceptance-ready reporting; owner acceptance itself is subsequent. Terminal blocker can be reported with frozen evidence under [publication controls](reporting.md). |
| Owner acceptance | Deliver exact candidate, separate verdicts, limitations and needed decision; stop unless further action is separately authorized. |

Verify coherent risk-appropriate checkpoints, including owner-required per-page stages; final integrated verification and review are still required. Prefer one end-to-end capability per PR; do not split solely by file/layer/size.

## Isolation and upstream

Give each task a stable ID, pinned policy, independent approvals/evidence/gates, branch/worktree, worker ownership, artifacts and PR. For Conductor, never share a mutable worktree among agents/tasks; even sequential independent test authoring uses an isolated checkout. For concurrent Codex writers require distinct file ownership or verified worktree isolation. Read-only evidence access grants no mutable ownership. Check shared contracts, tokens, schemas, data/migrations, generated files and dependencies, deployment settings and external resources (ports, caches, databases, containers and services). Isolate or serialize conflicts. Preserve unrelated work and untracked files.

Stack only for a real dependency. Record parent ref and exact SHA, accepted vs provisional baseline, integration order and acceptance conditions. Provisional reviewed parents may inform explicitly provisional specification work; reconcile conflicting contracts before dependent implementation or final acceptance. Child cannot be independently merge-ready before required parent acceptance. On upstream movement, including squash, inspect live refs, ancestry, tree, diff and contracts; invalidate affected evidence. No silent retarget, rebase, cherry-pick or unrelated writes; obtain authority for material strategy changes.

## Worker lifecycle and corrections

Track actual attempt ID, host and cursor. REQUESTED → STARTING → RUNNING are coordinator labels, not presumed host statuses. A valid worker remains valid across a recoverable timeout or queued/idle observation: record cursor and inspect/wait again, no replacement or dependent unlock merely from timeout. NEEDS INPUT: inspect and answer within scope or escalate, resume same attempt where possible; a completed question is not a deliverable. COMPLETED: inspect actual artifacts before acceptance. FAILED: record evidence and diagnose without replaying destructive work. CANCELLED: reject partial output as deliverable.

Deliberate INVALIDATION (such as superseded candidate or unauthorized attempt) is distinct from a timeout: record reason, reject late output. Before replacement, integration or final publication where stale workers can still write, verify termination including spawned processes, or demonstrate actual containment away from replacement/final destinations. Different paths, prompts, role names and stop requests alone are not proof. Otherwise block affected work; protect shared staging and final destinations under coordinator ownership.

Independently diagnose each failure before assigning a correction. Give distinct findings stable IDs; record attempts across all stages, not per renamed finding or agent. Continue only on concrete progress; stop at any specified cap, repeated non-progress, unsafe conditions, missing authority or unresolved decision. Material changes require renewed [approval](authority.md). Reopen affected earlier gates too (a security fix may reopen code review). Retain the same responsible verifier and original reviewer for follow-ups where feasible; replacement conditions in [roles](roles.md). Rerun affected checks and independently re-review the new exact candidate. Never weaken a valid assertion or redefine a measurement to pass.

Resume from pinned state, check live refs and actual attempt status, reconcile stale outputs/writes, and continue the smallest eligible pending stage without blindly replaying accepted mutations.
