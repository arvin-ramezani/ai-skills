# Rule preservation and decision register

Status: findings and recommendations for specification review, not approved global defaults. Sources: [inventory](inventory.md), [research](research.md), owner-provided v0.3 sections as numbered in that document, and Codex source paths below. Conductor v0.3 is the owner-adopted baseline; preserve it and the existing Codex workflow until an explicit shared-framework migration is approved.

## Rules to carry forward

| ID | Source anchors | Preservation requirement |
| --- | --- | --- |
| P01 | v0.3 §§1,4,12; Codex entry Ground the work / Select an execution route | Establish actual scope, source, revision, authority and capability; no fabricated delegation or permission |
| P02 | v0.3 §2; Codex shared-state Concurrent workers | Isolate task/worktree/edit ownership and external resources; serialize conflicts; distinguish provisional upstream and accepted baseline |
| P03 | v0.3 §§3–5,10; Codex conventions Software delivery | Risk-route without bypassing gates. Preserve Conductor's dedicated planner, independent read-only plan review and complete final reviewed plan (including resolved findings, open decisions and blockers) presented in the original conversation before explicit owner approval; no production implementation before approval. Independently review updated plans/contracts and obtain fresh owner approval for material deviations before dependent changes; log ordinary in-scope fixes separately, without requiring fresh approval when scope, outcome and risk boundaries remain intact. |
| P04 | v0.3 §§5–6; UX Flow Designer acceptance and evidence routing | Verify criteria measure real outcomes; include design expertise for material UI changes |
| P05 | v0.3 §§7–8,10; Codex entry Default software delivery and conventions Verification failures; Test Engineering | Separate test authoring from execution; preserve a verifier independent of both production and test authors, independent read-only failure diagnosis before responsible writers correct defects, behavior assertions and safe test environments. |
| P06 | v0.3 §§8–9; Codex reporting Worker handoff | Tie evidence and each review verdict to exact candidate, criteria, actual actions and limitations; distinct technical, design and owner gates |
| P07 | v0.3 §§6,8–10,12; Codex conventions Review corrections | Preserve read-only independent reviewers; material UI/UX reviewer must be independent of both design and production authors. Responsible writers fix; reverify and independently re-review; retain original findings, avoid duplicate threads and block mandatory independent gates if separation cannot be established. |
| P08 | v0.3 §§10–12; Codex shared-state Recovery protocol | Stop on missing authority, unsafe conditions or no progress; preserve history; resume smallest pending work, not blindly replay mutations |
| P09 | v0.3 §11; Codex reporting / Task Reporting handoff | Separate status, failed/missing/not-run evidence and outstanding gates; accessible concise report; no inferred acceptance/merge/deploy |
| P10 | v0.3 §12; repository README; Context Engineering policy | Versioned canonical instructions, one owner per concept, explicit adoption and safe update/rollback; no automatic skill discovery claims |
| P11 | v0.3 §§5,9; Codex prompt patterns / session lifecycle | Scoped handoffs with permissions, evidence, stop conditions; read-only role description alone is not a sandbox |
| P12 | PR #13 proposed prerequisites and invalidation (not merged) | Evaluate strict worker output acceptance, termination or verified write containment, rejection of stale attempts, frozen final report publication |
| P13 | PR #12 proposed report appearance (not merged) | Evaluate dark-readable HTML styling separately from format and evidence decisions |

Relative source references: [Codex conventions](../../../skills/codex-orchestration/references/conventions.md), [shared state](../../../skills/codex-orchestration/references/shared-state.md), [reporting](../../../skills/codex-orchestration/references/reporting.md), [lifecycle](../../../skills/codex-orchestration/references/session-lifecycle.md), [prompt patterns](../../../skills/codex-orchestration/references/prompt-patterns.md).

## Material decisions for owner approval

| ID | Current difference | Proposed resolution (not adopted) | Why / unresolved impact |
| --- | --- | --- | --- |
| D01 | Conductor requires P03's complete independently reviewed plan, explicit owner approval and fresh approval of material deviations; Codex plans when applicable under repo/task rules | Preserve the full Conductor gate; evaluate shared routing and any narrowly bounded lightweight exceptions for explicit owner decision | No summary-only approval, unapproved material deviation or implicit relaxation by mode selection |
| D02 | Conductor caps corrections at two per finding across stages unless overridden; Codex continues on concrete progress | Progress-based with non-progress, unsafe, resource/authority stops and recorded attempts | Owner must approve replacing cap and any spending/attempt boundary |
| D03 | Conductor specialist security risk-based; Codex defaults to code then separate security review where allowed | Mandatory security for sensitive work and repository policy, otherwise risk-routed | Default change may omit review formerly performed |
| D04 | Conductor Standard independent tests; No new tests explicit/documented; Codex default separate writers; standalone Test Engineering includes execution | Risk-based authoring; preserve independent test writer when required and authorized verifier independent of both authors; no-test decisions documented | Define mandatory minimums, delegation vs standalone behavior; preserve DB isolation |
| D05 | Conductor Markdown report/log and complete plan; Codex/Task Reporting English standalone HTML | Markdown canonical evidence/report, optional HTML presentation retaining current standalone contract until migration approved | Existing consumers/HTML design preferences and report publication ownership |
| D06 | Conductor Codex-first, explicit fallback approval; Codex adapts to available client | Default preferred writer Codex; explicit task authorization for substitution, honest manual handoff for unavailable delegation | Clarify coordinator role vs self-execution for scoped docs or implementation |
| D07 | Conductor separate UI/UX verdict for material change, Codex no dedicated visual gate | Carry v0.3 gate, including independence from design and implementation authors; distinct functional QA and visual judgment; focused review for small change | Define materiality and allowed deferral; UX flow expertise alone insufficient |
| D08 | Codex retains original reviewer; Conductor requires independent re-review without prescribing manual chat | Same independent reviewer preferred; replace only with justified independent context, raw evidence and recorded identity | No manual new-chat requirement; no simulated independence |
| D09 | Codex compact state note; Conductor separate plan/report/log | Minimum compact state plus task-specific durable evidence; define necessary artifacts by risk and mode | Avoid overhead without losing approvals, evidence or resumability |
| D10 | Current portable packages self-contained; proposed shared workflow and compatibility adapter | One canonical policy, thin runtime adapters and pinned releases; choose compatible package/migration design | Cross-package dependencies and installed copies must not drift; no new script dependency |
| D11 | Conductor v0.3 was adopted on 2026-12-10; Codex PRs #12/#13 are provisional at the audited baseline | Review/approve shared rules, then pin per-task policy and migrate only by explicit authority | Verify runtime compliance and latest accepted upstream; preserve active task scope, approvals and history; no new approval needed to recognize existing adoption |

No decision in this table is a claim that the owner has approved the changed default. Phase 2 may progress on uncontested requirements while choices remain explicit; do not finalize conflicting behavior before disposition.
