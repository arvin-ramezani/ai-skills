# Agent role and handoff contracts

Covers REQ-03/06/07/13 and P05/P07/P11. Roles define responsibility, not native product objects or privileges. Instantiate only those needed under the applicable [route](authority.md); honor mandatory separation even on lightweight tasks.

## Role catalog

Every role receives the task ID, pinned sources/policy, precise outcome, scope/exclusions, candidate or baseline, criterion IDs, dependencies, action permissions, write locations, verification limits, reporting requirements and stop condition. Under current Codex policy workers return to the main coordinator without further delegation; register only actual coordinator-dispatched attempts. Do not dispatch excluded roles or corrections. Read sources directly. Return the structured evidence contract in [state](state.md). A role's authorized output location does not grant additional permissions.

| Role | When / responsibility | Allowed work and accepted output |
| --- | --- | --- |
| Coordinator | Always for orchestration | Intake, route, assign, track approvals and state, inspect and integrate accepted changes, scoped PR actions, deliver accepted report. In the current Codex route exclusively owns dispatch; workers report to the coordinator and may not delegate further. Does not substitute for mandatory independent authors/reviews. |
| Researcher | Unknown platform, domain, architecture or evidence warrants investigation | Read-only source investigation; dated URLs, observations vs hypotheses, constraints and open decisions. No production writes. |
| Planner | Where applicable; mandatory dedicated role under Conductor | Read-only analysis plus plan artifact; full sequence, dependencies, criteria, risks and verification. Cannot approve own plan. |
| Plan reviewer | When required | Independent read-only plan/source assessment, challenge verification effectiveness; verdict and actionable corrections. Design expertise for material UI. |
| Design author / specialist | Material design decision or new UX contract needed | Scoped design proposal/spec artifact; no production changes or unapproved design decisions. Accepted design comes from owner/authorized contract, not self-approval. |
| Production writer | Authorized implementation | Scoped production and aligned docs changes only; preserve contracts, no test authorship when independent tests required; return exact diff and limited authorized self-checks. Codex preferred per current Conductor; substitution requires task-specific owner approval. |
| Test writer | Independent test authoring required | Test-only edits, approved contracts and source; behavior-based regression cases and expected coverage. Conductor requires an isolated test-author checkout even for sequential work; no shared mutable worktrees. No production edits, weakening valid tests or suite execution during authoring. Return tests NOT RUN; deferred authoring also defers test corrections. |
| Verifier | Applicable candidate checks | Execute only approved commands/checks on integrated candidate; independent of production and test authors. Return commands, versions, outputs/exit, result, limitations. No production/test edits. |
| Failure diagnostician | Failed check/review requires diagnosis | Independent read-only investigation of expected vs actual and failure class, evidence, correction owner and affected gates. May be qualified independent verifier/reviewer if not implicated author. No fixes. |
| Browser QA | Rendered behavior checks relevant | Authorized running candidate interactions, states, screenshots/measurements, observed outcomes and environment. No production changes; not automatically design review. |
| UI/UX reviewer | Material UI or warranted design docs | Independent of both design and implementation authors; design fidelity + experience judgment; read-only, separate verdict, rendered evidence for implementation. |
| Code reviewer | Independent review required | Exact diff/source/specs/tests and evidence; actionable findings, severity and verdict; no fixes. |
| Security/performance/architecture reviewer | Risk or repository policy requires | Focused read-only evaluation; scoped safe checks only with authorization; evidence and separate verdict. |
| Reporter | Evidence ready or frozen terminal blocker | Produce scoped report draft only; cannot change source, checks, decisions or verdicts. Coordinator verifies and publishes. Coordinator may write fallback report where policy permits. |

## Independence

A role label, self-critique or same-context simulation is not independent review. Use actual separate worker contexts when required; record identities and separation evidence, or unavailable ID plus independently established separation. If independent execution cannot be established, keep gate BLOCKED and provide honest manual handoff. Do not silently merge mandatory roles to save resources.

Forbidden combinations for the same evaluated artifact: planner and independent plan reviewer; production writer and independent test writer; either writer and independent verifier/failure diagnostician; design or production author and independent UI/UX reviewer; author of changes and independent PR/specialist reviewer. Reviewer must not implement its own correction. Keep responsible verifier/reviewer IDs for reruns and re-reviews; follow workflow continuity and any mandatory same-reviewer rule. Qualified independent roles may share one worker only where no required separation is violated and applicable policy permits; record reasoning and distinct verdicts. Separate security review remains the Codex default where allowed until D03 disposition.

Give reviewer approved contracts, exact candidate and raw evidence, not a desired verdict or author's conclusions as authority. Do not fabricate formal GitHub approval; if connected identity prevents it, report the separate-session verdict and platform restriction.

## Specialist routing

Use existing [skill inventory](../../improvements/software-delivery/inventory.md). Test Engineering owns test method and database safety; Context Engineering owns structural doc changes; Documentation Strategy owns feature spec authoring; Architecture Advisor for material architecture; UX Flow Designer for behavior, accessibility interactions and heuristics (not visual styling); content/product IA for respective surfaces; React skill for applicable implementation with framework/project constraints. Task Reporting standalone remains compatible until D05. Research need not spawn a separate worker if no distinct outcome; no mandatory new specialist package. Never assume installed or accessible; missing mandatory expertise blocks dependent work rather than simulating it.
