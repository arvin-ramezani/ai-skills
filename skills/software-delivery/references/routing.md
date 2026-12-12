# Risk routing and exclusions

The planner proposes the minimum complete route and the independent plan reviewer validates it when required. Default to Standard if test need is uncertain; every implemented UI change has a separate visual-first test-approval rule, including Lightweight, Standard and Extended routes. Overlay and repository gates can add work; they cannot be removed by naming a lighter mode.

| Route | Applies when | Required path |
| --- | --- | --- |
| Lightweight | Documentation, narrow low-risk change with no meaningful new regression behavior, or a permitted explicit exclusion | Applicable planning and approval, scoped author, justified no-new-test disposition, authorized existing checks, independent verification/review where applicable, owner acceptance. |
| Standard | Normal production behavior change or uncertain test need | Full planning and approval under applicable policy, independent production and, where required or authorized, test authors, integrated independent verification and review, owner acceptance. |
| Extended | Material authorization, security, persistence/migration, architecture, performance, data integrity, financial or integration risk | Appropriate base route plus warranted researchers/specialists, negative-path criteria, mandatory safeguards and risk-appropriate checks. |
| UI/UX overlay | Any implemented UI change, including narrow fixes; material design documentation | Applicable base route plus [visual-first delivery and explicit post-visual UI test approval](ui-ux.md#visual-first-delivery-and-test-approval) for implementation at every risk level. Material changes require qualified design expertise at planning and distinct independent final rendered assessment; scale the checkpoint and review effort to the change. Material design documentation requires qualified design review, without rendered claims. See [UI/UX](ui-ux.md). |

A bounded lightweight exception to the full plan gate requires explicit authorization, complete already approved criteria, no material behavior/contract/risk change, and all applicable independent review and repository gates. Neither change size nor omitted test authoring exempts planning. See [authority](authority.md#approval-and-change-control).

Security review is mandatory for security-sensitive work (for example authorization, credentials, trust boundaries, tenant isolation or data/financial integrity) and whenever required by repository policy. Otherwise route by evidenced risk. An exclusion cannot waive a mandatory security or safety gate.

Apply scope and plain-English exclusions before dispatch. Record the excluded work, reason, authority, residual risk and impact on each dependent gate. See the [prerequisite rule](workflow.md#stage-eligibility).

- **Planning exclusion:** only if governing policy permits and supplied authoritative requirements and acceptance criteria are sufficient. Otherwise block dependent authoring. Conductor's stricter plan gate still applies.
- **No new tests:** use for justified low risk, a permitted explicit exclusion, or an authorized risk-based UI disposition under the visual-first route. Pending UI test approval permits the intermediate visual checkpoint, not final acceptance with unmet mandatory gates. Deferred test authoring also defers test corrections; run only authorized eligible existing checks. If a valid diagnosis requires a test edit, block that correction until authorized and assigned to a distinct independent test author, rather than shifting it to the production writer or coordinator. No route or exclusion permits one author to change both production and tests; see [authoring boundaries](roles.md#production-and-test-authorship).
- **Security exclusion:** NOT RUN only when permitted; mandatory security stays pending or blocked.
- **Design assessment deferral:** explicit owner deferral only where permitted; disclose incomplete coverage and whether acceptance remains blocked. Never mark it PASS or waive an essential correctness/safety or mandatory gate.
- **Delegation-only exclusion:** no worker dispatch; coordinator may perform otherwise authorized non-independent work where policy permits. Provide an actual independent manual handoff when required; keep such gates pending or blocked until established.
- **Report omission:** distinct from delegation exclusion; apply [reporting](reporting.md#fallback-and-delivery).
