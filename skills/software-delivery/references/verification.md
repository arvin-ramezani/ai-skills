# Verification, diagnosis, and review

## Criteria and test boundaries

For each criterion record ID and source, observable outcome, scope/state, expected and negative cases, method, responsible role and evidence. Quantitative criteria identify endpoints, units, range, relevant states and exceptions. Challenge proxies that can pass when the behavior fails; treat them as specification gaps. Do not invent thresholds.

Select lean behavior-based regression checks at the lowest meaningful level for important outcomes, failure, authorization and integration risks. Avoid duplicated framework/private-call assertions that are not contract. Independent test writers author tests only, derive expected behavior from approved contracts, and never run suites during authoring; production writers cannot edit any automated test artifact. A separate verifier independent of both writers executes authorized checks on the integrated candidate. Apply the [authorship acceptance check](roles.md#production-and-test-authorship) before accepting test changes. Author self-checks are not independent verification. Execution remains NOT RUN absent actual execution proof. Respect [test-authoring/correction exclusions](routing.md).

For every implemented UI change, including narrow low-risk fixes, apply the [visual-first route](ui-ux.md#visual-first-delivery-and-test-approval) before dispatch: new/changed UI tests and extended UI verification require separate explicit scope approval after owner visual acceptance. Minimal authorized existing smoke checks and exploratory rendered QA are not new automated test authoring. Do not turn an exploratory script into a regression suite or run broader suites, browser matrices or benchmarks as a workaround. The minimum safe preview is not a final verification verdict. Mandatory non-UI and final gates remain in force.

## Database-backed test safety

Mandatory whenever integration or E2E touches a persistent application store, regardless of vendor or data model. Test authority does not include live operations.

1. Use a test-only environment or engine-appropriate isolated boundary and explicit test configuration, including in CI. Provision a missing disposable test target only with authorization; otherwise block. Never use development, staging, production, shared human-work data/stores, or production dumps. Positively identify target as test-only before execution and guard destructive reset/seed; abort when identity or safety cannot be established.
2. Initialize from actual production-equivalent migrations/schema, constraints, indexes, TTL, and engine configuration. No hand-written substitute that changes behavior. Recreate disposable state if structure/config is uncertain, after the target guard. Prefer real engine/service where behavior is material; an emulator is acceptable only if faithful for the contract tested.
3. Before each mutating case, verify test-only target, clear/replace/isolate mutable state, and seed minimal deterministic fixtures; then run. Control time/randomness, avoid external mutable dependencies and order dependence. Teardown can aid hygiene, not replace pre-test isolation. Suite-level reset only for read-only cases after setup or independently isolated per-test namespaces. Suite reference data must be immutable to tests.
4. Choose the simplest safe engine-specific strategy: rollback only if all operations stay within the controllable transaction/session; guarded reset/reseed, fresh disposable store or verified per-test partition otherwise. Exercise E2E through the real app and control persistent state outside the browser. Browser/process isolation alone is insufficient. Give parallel mutators isolated data or serialize them; do not share mutable records. If investigating leaks, retest individually and in varied order when authorized.
5. Record test target and positive test-only proof (no secrets), production-equivalent configuration/initialization, reset/seed strategy and frequency, mutating parallelism and isolation or serialization, and remaining shared-state/cleanup risk. A green command without controlled start state and complete safety evidence does not pass. Block unsafe execution and leave any insufficient result unverified/blocked until evidence or a safe rerun exists.

## Evidence by gate

| Gate | Actual evidence |
| --- | --- |
| Static checks | Exact command, version/environment, candidate, exit/output, status, limitations. Diff hygiene is not a suite. |
| Test authoring | Distinct actual author identity, scoped test diff and provenance, criterion, test file/case, coverage and exclusions; distinct from production edits and execution. |
| Automated execution | Command, version/environment, exact candidate, pass/fail/skip counts and reasons, failing case/output and DB safety proof when applicable. |
| Exploratory browser QA | Running candidate, browser/environment, observed actions, states and outcome; don't claim an unused runner. |
| Visual verification | Actual renders, viewport/states, endpoints and method, approved baseline/reference, comparisons and limitations. |
| UI/UX review | [Separate independent fidelity and experience judgment](ui-ux.md), not a screenshot or automated count. |
| Code review | Exact diff/source, contracts and actual tests/evidence; risk, findings and independent verdict. |
| Specialist review | Scoped security, accessibility, architecture, integration or performance evidence and distinct verdict where applicable. |
| Owner acceptance | Separate exact-candidate decision with applicable limitations disclosed. |

Use the full candidate revision and relevant environment. For uncommitted work record working diff/tree and prove correspondence or rerun on published HEAD. For reconstructed source verify commit/tree/blob identity and environment correspondence; equal-looking screenshots are insufficient. Re-read live refs before verdict and publication. Reopen affected gates on change; carry unaffected evidence only with documented impact/provenance justification under applicable policy. Missing, stale, partial or conflicting evidence cannot be a PASS; name excluded/unavailable checks with reasons and effects.

## Failure and review

Independently diagnose failures as production, test, both, design/spec gap, environment, flaky, ambiguous or insufficient evidence before correction. Return expected/actual, current candidate, command/state and raw evidence, responsible author, affected gates and next authorized check. Preserve valid assertions and failure history. Follow [correction controls](workflow.md#worker-lifecycle-and-corrections).

Findings must record stable ID, class, severity for confirmed defects, exact candidate and location/rendered state, evidence, impact and violated contract or risk, required outcome, verification and responsible owner. Include viewport, state and crop for UI when available.

- **Confirmed in-scope defect:** correct or obtain authorized safe disposition; cannot waive mandatory gates.
- **Specification/acceptance gap:** resolve with authoritative criteria and renewed review/approval if material; don't quietly redefine the contract.
- **Inherited/out-of-scope concern:** disclose impact and acceptance implication; don't expand scope automatically.
- **Design proposal or subjective trade-off:** present options and evidence; get approval for material decisions.
- **Unverified risk:** state what is unknown and evidence needed, not a confirmed defect or pass.

Each required independent review returns PASS (no required adjustments in its scope), CHANGES REQUIRED, or BLOCKED; plan uses APPROVED in place of PASS. Technical, design, security and owner gates remain separate. Post actionable GitHub findings where authorized and available, inline when possible; update existing threads and resolve only independently confirmed corrections. Never claim formal platform approval when only an independent session's verdict is available. Reverify and re-review affected gates at the updated exact candidate.
