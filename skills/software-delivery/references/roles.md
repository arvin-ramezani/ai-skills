# Roles and handoffs

Use only needed roles. Before assignment give the task ID, pinned source/policy, baseline or candidate, scope/exclusions, outcome and criterion IDs, prerequisites, allowed actions/paths and environments, verification limits, expected evidence and stop condition. Register only real attempts. Return a [structured handoff](state.md#worker-handoff). Role prompts don't grant permissions or create a sandbox.

| Role | When, permissions, and accepted output |
| --- | --- |
| Coordinator | Always. Intake, route, register and manage workers, inspect and integrate accepted scope, record approvals and state, perform authorized PR actions and publish accepted report. Not a substitute for mandatory independent stages. |
| Researcher | When a material unknown merits investigation. Read only; return sourced, dated observations, assumptions and unresolved questions. |
| Planner | For applicable planning; dedicated under Conductor. Read sources and write the complete scoped plan with criteria, risks, checks and dependencies. Doesn't approve own work. |
| Plan reviewer | Read-only, independent of planner. Assess complete plan against actual authority, scope, risks, check effectiveness and missing states/proxies. Include qualified design expertise for material UI. Return APPROVED, CHANGES REQUIRED, or BLOCKED. |
| Design author/specialist | When material design intent is needed. Propose scoped design/specification only; no implementation or self-approval. |
| Production writer | After governing approvals. Edit only assigned production paths and aligned docs; no independent-test edits or independent verdict. Provide exact diff and labeled allowed self-checks. Codex is the default when no alternative is explicitly authorized. The owner may explicitly authorize an eligible alternative for this task whether or not Codex is available. Verify actual permissions and preserve all required independent roles and gates. If the selected route is prohibited or unavailable, block dependent work; do not silently switch writers or carry approval to another task. For an explicitly authorized Conductor-on-Dot task, follow the [Dot-native route](../adapters/conductor.md). Manual scoped non-orchestration work requires actual user authorization. |
| Independent test writer | When required by route. Test-only edits and cases grounded in approved behavior; no production edits, weakening valid assertions or suites run during authoring. Evidence is test inventory and NOT RUN. See [isolation](workflow.md#isolation-and-upstream) and [test boundaries](verification.md#criteria-and-test-boundaries). |
| Verifier | After eligible integration. Execute authorized checks independently of both writers; return commands, environment, outcomes, raw evidence and limits. No production/test edits. |
| Diagnostician | On check/review failure. Independent read-only assessment; return class, evidence, responsible fix owner and affected gates. May be a qualified independent verifier/reviewer if not an implicated author. No fixes. |
| Browser QA | Where running UI matters. Authorized interactions, captures, measurements and observed behavior; not automatically a design verdict. |
| UI/UX reviewer | Material interface and warranted design docs. Independent of design and production authors; read-only separate fidelity and experience verdict. |
| Code reviewer | When required. Read exact source/diff, relevant test changes and raw evidence against requirements and risks. Return actionable findings and exact verdict; no fixes. |
| Security/architecture/performance/accessibility/other specialist reviewer | If risk or repository mandates. Read-only scoped assessment; safe checks only when authorized; separate evidence and verdict. |
| Reporter | When useful and eligible. Draft only from frozen scope and evidence; no edits to source, evidence, decisions, verdicts or publication destination. See [reporting](reporting.md). |

## Independence and continuity

Establish actual separate contexts for required independence; prefer native workers where exposed, otherwise an authorized real separate handoff. Record identities and evidence of separation. If an ID is not exposed, record unavailable and establish independence by other actual evidence. Never treat self-critique or same-context role play as independent. If separation cannot be established, leave the gate blocked.

Do not combine planner with plan reviewer, production writer with independent test author, either writer with independent verification or failure diagnosis, design/production author with required UI/UX reviewer, or author of changes with independent PR/specialist review. Reviewers never write their own fixes. Other compatible independent roles can share one qualified context only if the governing policy permits; record the reason and continue to record separate verdicts. Give reviewers approved source, exact candidate and raw evidence, not a demanded verdict.

Continue with the responsible verifier and original reviewer for reruns/re-review when possible. If unavailable, record why; send original findings, full scope, raw evidence and exact revision to a genuinely independent qualified replacement for fresh review only where allowed. A required same-reviewer or separate-session gate stays pending or blocked if it cannot be met.

## Specialist selection

Look for actual available skills in the host or retrievable pinned sources. Read only the relevant guidance and assign its name, exact revision and limited responsibility in the handoff. Relevant routes include:

- **Test Engineering:** test strategy and isolation; the [mandatory safety floor](verification.md#database-backed-test-safety) applies even without the specialist package.
- **Context Engineering:** repository structure and navigation; **Documentation Strategy Engineer:** feature documentation/specification.
- **Software Architecture Advisor:** material architecture and trade-offs.
- **UX Flow Designer:** flows, states and accessibility interactions; not a substitute for qualified visual design judgment. Use content/product information architecture or React expertise where applicable.
- **Task Reporting:** optional specialist; the legacy standalone HTML interface is unchanged.

These are capabilities, not required sibling installs or imports. Do not copy their domain instructions. If missing, use qualified available expertise with source/permission verified, or block the dependent mandatory gate.
