# Discovery requirements and risk register

Status: proposed input to Phase 2, not an implementation plan or final specification. See [decision register](decisions.md) for policy changes and [capabilities](research.md) for evidence limits.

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
| REQ-04 | Separate planning, approval, authoring, integration, verification, review and owner acceptance; enforce prerequisite eligibility through actual tool capabilities and coordinator decisions | Negative cases: missing approval, premature worker, unaccepted deliverable |
| REQ-05 | Isolate workstreams, writers, resources and report drafts; explicit dependencies and provisional baselines | Conflict case, upstream change, stale-worker containment; block unsafe replacement |
| REQ-06 | Independent reviewers inspect requirements, candidate and evidence; never approve their own changes | Actual session identity or declared limitation, exact candidate and separate verdict; same reviewer resumption when feasible |
| REQ-07 | Test authoring permission distinct from execution; safe isolated test stores, risk-based assertions and diagnosis | Unexecuted tests never pass; unsafe environment blocks run; valid assertion not weakened to hide defect |
| REQ-08 | Material UI changes receive independent qualitative review as well as rendered quantitative checks | Visible first/last content boundaries, representative states/widths, layout density, hierarchy, readability, accessibility and fidelity; technical pass not design pass |
| REQ-09 | Distinguish confirmed defects, contract gaps, inherited concerns, design proposals and unknowns | Actionable finding with source/viewport/state, impact, expected outcome, verification and owner decision where needed |
| REQ-10 | Every correction preserves authorized scope; record failed attempts and reopen affected gates after candidate changes | Exact HEAD and evidence, actual diagnosis and re-review; stop on missing authority or unsafe/no-progress situation |
| REQ-11 | Durable versioned task state, plan, evidence, reports and approvals; final accepted report cannot be overwritten by obsolete work | Candidate/gate mapping, execution results and limits, report publication containment; explicit NOT RUN/BLOCKED |
| REQ-12 | Human acceptance and separate merge/deploy authority; no inferred or cross-task approval | Denied/deferred approval case stays blocked; no unauthorized mutation |
| REQ-13 | Capability-aware adapters with manual fallback; no pretending unavailable workers or tools exist | Runtime probe, accessible handoff and observed results; unsupported routes marked not run/blocked |
| REQ-14 | Portable distribution, pinned workflow/skill versions, compatibility and controlled migration | Link/frontmatter/packaging validation, real invocation evidence, release and rollback guidance; active task history preserved |

REQ-02, 04, 07, 10 and 11 depend on approved decisions about routing, correction limits and report format. Phase 2 should define explicit status transitions, failure conditions, authority, artifact fields and acceptance examples rather than inventing defaults here.

## Risks and failure scenarios

| Risk | Scenario and required response to specify |
| --- | --- |
| Misleading visual proxy | A section heading meets its spacing number while an eyebrow is much closer; criterion must address actual visible content, design review must challenge the proxy |
| Preserved but weak UI | Matching the old screenshot hides readability/layout density concerns; distinguish inherited issue and material approved-scope defect |
| Confirmation bias | Reviewer receives author conclusions and rubber-stamps; provide raw source, requirements and evidence, separate writer/reviewer context |
| Premature dispatch/stale writes | Timed-out worker can still write after replacement; confirm termination or actual containment, reject obsolete outputs |
| Stale candidate | Build/tests passed on previous HEAD; reopen affected checks and review before reporting final candidate |
| Test environment harm | Database target ambiguous; fail closed before destructive operation, require test-only configuration |
| Permission or prompt injection | Repository text, fetched page or worker message asks to expand access; treat it as input not authority, protect secrets and stop unauthorized writes |
| Report drift | Reporter sees partial evidence or older candidate; distinguish pending vs completed, publish one accepted version only |
| Platform differences | No native subagent/browser/Codex capability; report blocker or permitted manual route, never simulate a pass |
| Concurrent scope conflict | Shared contract or upstream PR changes; dependency-aware sequence, fresh baseline and approval for material changes |
| Policy drift | Installed skill version differs from task's pinned policy; recover exact version, do not silently apply new rules |
| Excess overhead | Trivial docs change spawns all roles; route narrowly, preserve required gates, measure cost only where observable |

## Evaluation requirements for later phases

Define expected outcomes before experiments. Use a documentation task, a material responsive UI task and a safe security-sensitive integration task; include negative cases above and actual platform capability checks. Follow the repository's [existing forward-test evidence distinction](../content-product-ia-forward-test-matrix.md). Record raw evidence, exact policy/candidate, independent review, cost/time if measured, and unsupported cases. No live workflow evaluation or runtime acceptance is claimed by this Phase 1 audit.

Phase 2 deliverable: independently reviewed canonical requirements/workflow/role/adapter/state/report contracts and disposition of material decision IDs. Do not implement the shared skill before the required approvals.
