# Workflow, transitions and integration

Covers REQ-04/05/10/12, P02/P03/P08/P12. [Authority](authority.md) owns approval policy; [roles](roles.md) owns role separation; [state](state.md) owns evidence records. This draft proposes coordinator acceptance and write-containment safeguards also considered in provisional PR #13; they are not claims that PR #13 is merged.

## Stage eligibility

The coordinator owns acceptance and dispatch. A worker result is accepted only after inspecting its authorized scope, actual output, candidate, required evidence and assigned acceptance criteria. Worker turn completion, idle, timeout or process exit alone is not acceptance. Mark a stage PENDING, RUNNING, ACCEPTED, FAILED, BLOCKED or NOT APPLICABLE/NOT RUN as defined in state; never unlock a required dependent stage from missing evidence. No dependent worker starts merely to wait.

| Stage | Entry / transition on acceptance |
| --- | --- |
| Intake / research | Task and read scope known; inspect sources, baseline, capability, dependencies and material unknowns. Parallelize independent research only. |
| Plan | Inputs sufficient; planner returns scope, decisions, risk route, criteria, dependencies, authorized test/check scope, checkpoints, rollback and evidence method. |
| Independent plan review | Complete plan available; reviewer returns verdict. Changes return to planner; BLOCKED pauses dependents. |
| Owner plan approval | Complete independently reviewed plan, findings and decisions delivered when required; explicit approval of version unlocks authoring. |
| Authoring | Applicable approvals and stable contracts; scoped production writer and independent test writer where required. Parallel only with stable interface, isolated ownership/resources. |
| Integration | Accept each writer's output; inspect actual diffs, scope, tree/commit identity, conflicts and contract correspondence; coordinator alone integrates accepted outputs. |
| Verification | Stable integrated candidate, no unsafe competing writer; independent verifier runs authorized checks and records evidence. Failed check → independent diagnosis. |
| Reviews | Required verification sufficient; independent code and applicable specialist/design reviews evaluate exact candidate. Preserve policy-specific ordering (Codex code before security). Findings → diagnosis/correction; no automatic acceptance. |
| Correction | Independent diagnosis identifies responsible writer; only approved in-scope fix. Material changes go back through plan/approval. Reintegrate, rerun affected checks and re-review exact new candidate. |
| Reporting | Evidence coherent and required applicable gates resolved for acceptance-ready; for terminal blocker, freeze candidate/evidence and disclose pending gates. No obsolete worker can alter the candidate, evidence or final report. |
| Owner acceptance | Present exact candidate, separate gate verdicts, limitations and required human actions. Stop; no implied merge/deploy. |

For explicitly omitted optional stages record reason and remaining mandatory gates. Use risk-appropriate coherent capability checkpoints, including owner-specified per-page gates; final integrated verification/review remains necessary. Do not split by file/layer/size merely to multiply reviews.

## Workstream and writer isolation

Each task has stable ID, pinned policy, plan/approvals, role attempts, isolated branch/worktree, artifacts, PR and acceptance gate. Inspect conflicts across shared files/tokens, APIs, schemas, data, migrations, generated outputs, dependencies and deployment settings. Do not reuse another task's approvals, gates or evidence. Use actual separate write ownership; worktrees alone do not isolate ports, databases, caches, containers or external services. Allocate or serialize shared resources. Preserve unrelated/untracked files.

Use one coherent end-to-end PR. A stacked PR is justified only by a real dependency: record parent ref/SHA, accepted vs provisional baseline, integration order and dependent acceptance condition. A draft specification may depend on a provisional reviewed parent; implementation/final conflicting contract acceptance waits for reconciliation. On upstream movement/merge inspect live refs, ancestry, tree, diff and contracts (including squash). Invalidate affected evidence, get authorization for material integration changes; no silent retarget/rebase/cherry-pick or other-workstream mutation.

If a worker fails, cancels, times out or becomes stale, record attempt and reject late output. Before replacement/integration/report publication, confirm termination of the worker and spawned writers or demonstrate their writes are confined away from the replacement and final destinations. A separate path, role instruction or stop request is not proof. If containment is unknown, block affected work; continue safe independent tasks. Coordinator is sole owner of shared staging and accepted final report.

## Correction controls

Classify failures independently: production, test, both, design/spec gap, environment, flaky, ambiguous or insufficient evidence. Route to responsible author; never weaken valid assertions or redefine a metric to green. Preserve original failures, attempt history and exact candidate. Reopen all affected gates; a security fix may reopen earlier code review. Resume original independent reviewer when feasible; replacement must be genuinely independent with full scope/evidence and reason. No reviewer implements their own fix.

D02 is open: Conductor limit remains two cycles per identified issue across stages unless explicitly overridden for this task; do not reset count by relabeling or swapping worker. Codex retains progress-based correction per existing conventions. Both stop on unsafe/no-authority/no-progress conditions. Proposed shared progress-based default cannot supersede either before approval. Distinct new findings have distinct IDs. Report unresolved material risks instead of endless loops.

Recovery: read pinned state, inspect actual live refs and worker attempts, reconcile stale results/writes and gates, resume smallest eligible pending stage; never replay accepted mutations blindly.
