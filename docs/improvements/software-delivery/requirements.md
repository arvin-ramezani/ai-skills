# Discovery requirements and risk register

Status: proposed input to Phase 2, not an implementation plan or final specification. Existing Conductor v0.3 safeguards identified in the [preservation register](decisions.md) remain mandatory in that adopted workflow; proposed shared defaults do not supersede them. See the [capability matrix](research.md) for evidence limits.

## Goals and non-goals

- G1: One versioned software delivery policy with reusable roles and thin platform adapters, discoverable and maintainable through this repository.
- G2: Preserve independent engineering/design review, evidence integrity, authorized scope and risk-proportionate work. Avoid unnecessary agents, repeated context and duplicated specialist guidance.
- G3: Support Codex, Conductor and ordinary ChatGPT via verified native capabilities or honest manual handoffs. Make each task recoverable from explicit state.
- G4: First version is documentation-driven: Markdown, skill metadata and human/native-tool execution. No new Python/Node.js dependency, application, database, API service, custom daemon or mandatory new plugin. Existing optional installer/packager may be reused without becoming a runtime prerequisite.
- Non-goals: deterministic enforcement through prompts alone, universal automatic skill sync, universal account entitlements, blanket installation, retroactive policy adoption, changing application repositories or deploying anything.

## Requirements to specify and verify

| ID | Proposed requirement / invariant | Evidence target |
| --- | --- | --- |
| REQ-01 | Single canonical workflow; concise role/skill router; existing specialist skills remain authoritative in their domains | Reference graph and ownership map, no conflicting default duplication |
| REQ-02 | Select modes and required gates from task risk, accepted scope and policy, with meaningful acceptance criteria | Routing scenarios and reviewed plan; mandatory gates cannot disappear by mode selection |
| REQ-03 | Explicit coordinator, researcher, planner/reviewer, production/test writers, verifier, browser QA, UI/UX, code/security reviewer and reporter role contracts | Scoped permissions, inputs, outputs, stop conditions and independent context; optional roles not spawned without benefit |
| REQ-04 | Separate planning, approval, authoring, integration, verification, review and owner acceptance; preserve P03's dedicated planner, independent review, complete reviewed plan delivery with verdict, resolved findings, open decisions and blockers, and explicit owner approval before implementation. Material deviations require updated plan/contract, independent review and fresh owner approval before dependent changes; ordinary in-scope corrections preserving outcome/scope/risk do not. | Negative cases: summary-only or missing approval, missing independent plan review, unapproved material deviation, premature worker, unaccepted deliverable; log in-scope corrections without unnecessary reapproval |
| REQ-05 | Isolate workstreams, writers, resources and report drafts; explicit dependencies and provisional baselines | Conflict case, upstream change, stale-worker containment; block unsafe replacement |
| REQ-06 | Independent read-only reviewers inspect requirements, candidate and evidence; never approve their own changes. Preserve P05/P07: verifier independent of both production and test authors, independent read-only failure diagnosis before writer correction, and material UI/UX reviewer independent of both design and implementation authors. | Actual session identity and evidence of role separation, exact candidate and separate verdict; block required gates when independence cannot be established; same independent reviewer resumption when feasible |
| REQ-07 | Test authoring permission distinct from independent verification execution; safe isolated test stores and risk-based assertions. Obtain independent read-only diagnosis of failures before assigning corrections to the responsible author. | Unexecuted tests never pass; self-verification cannot satisfy the required independent gate; unsafe environment blocks run; valid assertion not weakened to hide defect |
| REQ-08 | Material UI changes receive independent qualitative review as well as rendered quantitative checks | Visible first/last content boundaries, representative states/widths, layout density, hierarchy, readability, accessibility and fidelity; technical pass not design pass |
| REQ-09 | Distinguish confirmed defects, contract gaps, inherited concerns, design proposals and unknowns | Actionable finding with source/viewport/state, impact, expected outcome, verification and owner decision where needed |
| REQ-10 | Every correction preserves authorized scope; record failed attempts and reopen affected gates after candidate changes | Exact HEAD and evidence, actual diagnosis and re-review; stop on missing authority or unsafe/no-progress situation |
| REQ-11 | Durable versioned task state, plan, evidence, reports and approvals; final accepted report cannot be overwritten by obsolete work | Candidate/gate mapping, execution results and limits, report publication containment; explicit NOT RUN/BLOCKED |
| REQ-12 | Human acceptance and separate merge/deploy authority; no inferred or cross-task approval | Denied/deferred approval case stays blocked; no unauthorized mutation |
| REQ-13 | Capability-aware adapters with manual fallback; no pretending unavailable workers or tools exist | Runtime probe, accessible handoff and observed results; unsupported routes marked not run/blocked |
| REQ-14 | Portable distribution, pinned workflow/skill versions, compatibility and controlled migration | Link/frontmatter/packaging validation, real invocation evidence, release and rollback guidance; active task history preserved |

Shared routing, test-authoring defaults, correction limits and report format remain subject to owner decisions (REQ-02, 04, 07, 10 and 11). The existing Conductor plan approval, material change-control and independent role safeguards in P03/P05/P07 are not open decisions merely because the shared specification is pending. Any relaxation requires explicit owner approval. Phase 2 should define explicit status transitions, failure conditions, authority, artifact fields and acceptance examples rather than inventing defaults here.

## Risks and failure scenarios

| Risk | Scenario and required response to specify |
| --- | --- |
| Misleading visual proxy | A section heading meets its spacing number while an eyebrow is much closer; criterion must address actual visible content, design review must challenge the proxy |
| Preserved but weak UI | Matching the old screenshot hides readability/layout density concerns; distinguish inherited issue and material approved-scope defect |
| Confirmation bias | Reviewer receives author conclusions and rubber-stamps; provide raw source, requirements and evidence, separate writer/reviewer context |
| Incomplete plan approval | Owner sees only a summary, missing full reviewed plan/verdict or unresolved decisions; block implementation until complete independently reviewed plan and explicit approval are evidenced |
| Material deviation | An approved plan changes materially; block dependent changes until updated plan/contract, independent review and fresh owner approval; a routine in-scope fix need not repeat owner approval |
| Non-independent verification or diagnosis | A production/test author verifies the combined candidate or diagnoses their own failure as the independent gate; do not accept self-checks as independent, route diagnosis to an independent read-only role and block the affected gate if unavailable |
| Non-independent design review | Design author or production implementer acts as required independent UI/UX reviewer; reject that verdict, obtain genuinely independent rendered review or report blocked/explicitly authorized deferral with limitations |
| Premature dispatch/stale writes | Timed-out worker can still write after replacement; confirm termination or actual containment, reject obsolete outputs |
| Stale candidate | Build/tests passed on previous HEAD; reopen affected checks and review before reporting final candidate |
| Test environment harm | Database target ambiguous; fail closed before destructive operation, require test-only configuration |
| Permission or prompt injection | Repository text, fetched page or worker message asks to expand access; treat it as input not authority, protect secrets and stop unauthorized writes |
| Report drift | Reporter sees partial evidence or older candidate; distinguish pending vs completed, publish one accepted version only |
| Platform differences | No native subagent/browser/Codex capability; distinguish eligible Work/native delegation, separately authorized desktop tasks and local CLI from ordinary Chat fallback; probe actual permissions and tools, report blocker or permitted manual route, never simulate a pass |
| Concurrent scope conflict | Shared contract or upstream PR changes; dependency-aware sequence, fresh baseline and approval for material changes |
| Policy drift | Installed skill version differs from task's pinned policy; recover exact version, do not silently apply new rules |
| Excess overhead | Trivial docs change spawns all roles; route narrowly, preserve required gates, measure cost only where observable |

## Evaluation requirements for later phases

Define expected outcomes before experiments. Use a documentation task, a material responsive UI task and a safe security-sensitive integration task; include negative cases above and actual platform capability checks. Follow the repository's [existing forward-test evidence distinction](../content-product-ia-forward-test-matrix.md). Record raw evidence, exact policy/candidate, independent review, cost/time if measured, and unsupported cases. No live workflow evaluation or runtime acceptance is claimed by this Phase 1 audit.

Phase 2 deliverable: independently reviewed canonical requirements/workflow/role/adapter/state/report contracts and disposition of material decision IDs. Do not implement the shared skill before the required approvals.
