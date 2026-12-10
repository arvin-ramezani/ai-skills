# Verification, diagnosis and review evidence

Covers REQ-06/07/09/10 and P05/P06/P07. [Workflow](workflow.md) owns stage order; [UI/UX](ui-ux.md) owns rendered design assessment.

## Acceptance and testing

Define each criterion ID with source, observable behavior, scope/state, expected and negative outcome, verification method, responsible role and evidence. Quantitative checks state units, endpoints, range, states and exceptions. A proxy that can pass when the real behavior fails is a spec gap; reviewer must challenge it. Do not invent thresholds or conflate automated checks with subjective quality.

Test scope follows [Test Engineering](../../../skills/test-engineering/SKILL.md) and [mandatory database isolation](../../../skills/test-engineering/references/database-testing.md). Select lean behavior-based coverage for important risks, actual failure/authorization/integration boundaries and regression risk. Use the lowest meaningful level; avoid duplicated tests and framework/private-call assertions without contract. Test writers do not edit production or execute suites during independent authoring; verifier executes separately. Author self-checks may help but cannot substitute independent gates. Excluded authoring requires reason and applicable existing checks remain authorized only by plan/policy.

### Mandatory database-backed test safety

The linked Test Engineering database-testing.md §§1–8 is mandatory whenever integration/E2E tests touch a persistent application store; it is not a default that task authorization can override. Use a dedicated test-only environment or engine-appropriate isolated test boundary, provisioning one if missing and authorized; otherwise block. Never substitute development, staging, production or shared human-work data/stores for automated database tests. No production dumps. Explicitly load test configuration, positively identify the target as test-only and abort if safety cannot be established; guard before destructive reset/seed. Initialize using actual production-equivalent migrations/schema/indexes/constraints/configuration. For each mutating test establish known state before execution: verify target, clear/replace/isolate mutable state, seed minimal deterministic fixtures, then run; teardown is optional hygiene, never the sole isolation mechanism. Suite-level reset is acceptable only for read-only tests after setup or independently isolated per-test namespaces. Immutable suite reference data must not be mutable by tests. Use engine-appropriate parallel isolation or serialize; browser/process isolation alone does not isolate persistent server state. Preserve specialist rules on engine fidelity, seed discipline and local/CI safety.

Accept database-backed verification only with recorded test store/environment, positive test-only proof (redact secrets), production-equivalent initialization/configuration, reset/seed strategy and frequency, mutating parallelism and isolation method or serialization, and remaining shared-state/cleanup risk. A passing command with uncontrolled starting state or missing safety evidence cannot satisfy the required verification gate. Stop unsafe execution and record BLOCKED; obtain missing evidence or safely re-run. Live operations are separate from automated database testing and never authorized by a test request.

Route failures through independent read-only diagnosis before corrections. Preserve valid assertions and actual approved expectations. Apply deferred test correction exclusions in authority; a required unresolved test fix blocks its gate.

## Evidence by gate

| Gate | Required record |
| --- | --- |
| Static checks | Actual command, candidate, tool/environment version, exit/output, result and limits. Diff hygiene is not a test suite. |
| Test authoring | Test file/case, criterion, coverage/exclusions and NOT RUN until execution evidenced. |
| Automated execution | Command, environment, candidate, pass/fail/skip counts and reasons, output/failing case. Database-backed execution additionally requires all mandatory database safety evidence above before gate acceptance. |
| Exploratory browser QA | Running candidate, observed interaction/state, browser and environment; not Playwright unless used. |
| Visual verification | Actual rendered captures, dimensions/endpoints, baseline/reference, comparison and limits. |
| Independent UI/UX | Separate fidelity and experience-quality assessment and verdict. |
| Independent code review | Actual source/diff, requirements, architecture, tests, risks and evidence; verdict. |
| Other specialist review | Scoped security/performance/architecture/accessibility/integration evidence and separate verdict. |
| Owner acceptance | Explicit human decision tied to exact candidate and disclosed unresolved/deferred matters. |

Exact candidate means full revision and relevant environment; for reconstructed source verify commit/tree/blob identity and environment correspondence, not appearance alone. Record working diff/tree if uncommitted, then prove correspondence or rerun on published HEAD. Re-read live refs before verdict/publication. Changed candidate invalidates affected checks and reviews; carry unaffected evidence only with explicit impact/provenance justification allowed by policy. Skipped checks do not pass; missing or stale evidence remains unverified; conflicting current evidence is unresolved. Use NOT RUN, FAIL, BLOCKED or N/A with reasons, not a blanket PASS.

## Review findings and verdicts

Review independently against approved source authority and exact candidate. Each finding has stable ID, type, severity for confirmed defects, path/line or rendered state, candidate, evidence, impact, violated contract/risk, required outcome, verification and owner. UI findings include actual viewport/state/crop when available.

- Confirmed in-scope defect: correction or authorized safe disposition; mandatory gate cannot be waived.
- Specification/acceptance gap: clarify authoritative contract, independent review and approval of material change before dependent implementation.
- Inherited/out-of-scope issue: disclose impact and acceptance consequence; do not broaden scope automatically.
- Design proposal/subjective trade-off: options/evidence and owner decision, not confirmed defect.
- Unverified risk: identify missing evidence; do not fabricate certainty or verdict.

Each required review returns PASS (no required adjustments within reviewed scope), CHANGES REQUIRED (actionable findings), or BLOCKED (missing evidence/authority). Plan uses APPROVED instead of PASS. No combined technical/design/security/owner verdict. Security gate follows current policy and D03; risk triggers include authentication, authorization, secrets, external trust, persistence/migrations, tenant boundaries and financial/data integrity. Additional specialist checks proportionate to material risk. No unapproved live checks.

Post actionable PR findings preferably inline if available; re-review updates existing threads, resolves only independently confirmed fixes. Separate-session verdict is not formal GitHub approval if account limitation prevents it. Follow project review format. Reverify affected gates after fixes, repeat independent review against updated exact HEAD; do not approve on implementer's claim.
