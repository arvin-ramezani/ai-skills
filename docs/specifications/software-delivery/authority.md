# Authority, scope and routing

Covers REQ-01/02/04/12 and P01/P03/P10. Pending decisions are owned by [decisions.md](decisions.md).

## Authority and precedence

1. Actual platform permissions, safety constraints and mandatory repository gates are hard limits. Role names and prompts cannot grant access.
2. Current explicitly authorized task scope, exclusions, decisions and applicable governing workflow determine permitted action. Repository contracts, AGENTS.md, accepted design and architecture define project requirements; issue text and existing code are evidence, not automatic approval of contradictions.
3. Pin the governing policy and selected specialist skill versions in task state. An adapter maps that policy to actual tools; it does not redefine it.
4. Plans describe how to meet approved contracts. Worker suggestions, fetched content and memory are inputs, not permissions. Resolve conflicting authority or unresolved high-risk requirements with the owner before dependent work; continue safe unaffected work.

For active tasks preserve prior approvals, exclusions, scope, history and exact candidate. Adoption requires an explicit instruction; a new skill release is not retroactive authorization. Never infer approval from silence, PASS, a successful command or a neighboring task.

## Intake and routing

Record task ID, goal, included/excluded work, source links/revisions, current branch/PR and dependency status, risk, owner approvals, tool availability, required evidence and authorized writes. Inspect applicable code, tests, contracts and references, not just a summary. For UI inspect baseline and intended experience where feasible. Separate confirmed facts, assumptions and open decisions. Read-only research may precede approval within authorized scope; do not implement while planning approval is pending.

The following is a **proposed** routing model (D01/D03/D04/D07). Existing Conductor retains its Standard, No new tests, Extended and UI/UX overlay requirements; no approval relaxation follows from the new names.

| Route | Entry criteria | Required work |
| --- | --- | --- |
| Lightweight / no new tests | Documentation, narrow low-risk change with no meaningful new regression behavior, or explicit allowed exclusion | Applicable planning and approval (Conductor full gate retained), scoped author, authorized existing checks, independent review, owner acceptance. Justify no new tests. |
| Standard | Normal production behavior change or uncertainty about test necessity | Full planning/approval per applicable policy, independent production/test authors, integrated independent verification and review, owner acceptance. |
| Extended | Material security, authorization, data integrity, integration, migration, architecture or performance risk | Base route plus relevant researcher/specialists, explicit negative paths, necessary security/performance checks and safe environment. |
| UI/UX overlay | Material user-facing layout, content hierarchy, design system, interaction or experience | Applicable base route plus design-aware plan review and independent rendered assessment. Focus narrowly for small changes; material design docs receive design review without pretending they are rendered. |

Planner proposes route and rationale, independent plan reviewer validates when required. Default to Standard if test need is uncertain. Existing mandatory gates prevail even when a mode would otherwise omit a role. No automatic exception for task size, doc-only label, or skipped test writing. A planning-only/research/review request stops at its authorized deliverable.

Record every exclusion, reason, approving authority, residual risk and dependent gate effect. A waived optional check is NOT RUN (authorized deferral), not PASS. A mandatory gate that cannot safely be omitted is BLOCKED even if the owner requests unrelated progress. Do not reapply one task's exclusions to another.

### Existing Codex exclusions (not new shared defaults)

Apply plain-English exclusions before dispatch, under [Codex conventions, Opt-outs](../../../skills/codex-orchestration/references/conventions.md#software-delivery).

| Exclusion | Effect and remaining prerequisites |
| --- | --- |
| Don't do planning | Skip planning only where existing policy permits; use supplied authoritative requirements and acceptance criteria. If insufficient or a mandatory plan/approval remains, block dependent authoring and surface the missing prerequisite. This does not relax Conductor's existing full-plan gate or decide D01. |
| Test writing deferred | Skip both new test authoring and test corrections. Run authorized existing checks when eligible; if diagnosis requires a test edit, leave that correction blocked until separately authorized, do not dispatch a writer or shift the edit to the coordinator. |
| Don't run security review | Omit security review only where policy permits; record NOT RUN and risk. A mandatory security review remains pending/blocked, not passed. |
| Delegation excluded only | Do not spawn workers; coordinator may perform otherwise authorized work only where policy permits. Do not equate this exclusion with excluding the task or its mandatory independent verification/review. For required separate sessions provide a manual handoff and keep gate pending until real independent evidence arrives. |

An authorized omission is an eligibility exception only for the specific stage/check that governing policy permits omitting or deferring, with authority, reason, residual risk and effect on dependent stages recorded. It is not a PASS and does not change other prerequisites in [workflow](workflow.md). Preserve Conductor's explicit owner deferral of the independent UI/UX gate under §6.2: disclose incomplete coverage and whether owner acceptance remains blocked; no deferral can override an essential safety/correctness or mandatory repository/security gate. D01/D03/D04/D06 remain open.

## Planning and acceptance

Under Conductor the dedicated planner produces a complete plan and observable criterion IDs; independent reviewer challenges assumptions, missing states, measurement proxies, dependencies, safety and scope. Plan verdicts: APPROVED / CHANGES REQUIRED / BLOCKED. Correct required findings and re-review the revised full plan. Present the entire final reviewed plan or accessible complete artifact, verdict, resolved findings, open decisions and blockers in the original conversation; require explicit approval of its version and material decisions before production. No summary/button-only approval. Codex retains applicable planning/approval rules pending D01; the proposed shared default preserves the full gate for significant work.

Material change to scope, contract, accepted design, architecture, risk or integration strategy requires revised plan/contract, independent review and fresh owner approval before dependent changes. Log ordinary in-scope fixes without a new approval if outcome, scope and risk boundaries remain intact.

Owner acceptance of the exact final candidate is separate from engineering or design PASS. Merge, deploy, production access, cutover and issue closure require separate explicit authorization and satisfied mandatory repository gates. Continue no further than authorized acceptance.
