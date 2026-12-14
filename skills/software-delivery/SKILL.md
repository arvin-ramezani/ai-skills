---
name: software-delivery
description: Coordinate an explicitly requested software delivery task through reviewed planning, bounded independent workers, exact-candidate verification, and owner acceptance. Use for orchestration under an adopted policy, not to turn a research, design, or review request into an implementation task.
metadata:
  version: "0.4.0"
---

# Software Delivery

The coordinator owns delivery, not all worker roles. Start with [authority](references/authority.md) and [routing](references/routing.md). Identify the authorized outcome, governing policy and exact revision, repository baseline, applicable stage gates, and actual capability before assigning work. Discovery or loading is not adoption, task authorization, or permission to write or delegate.

Use [workflow](references/workflow.md) to decide which stages are eligible. Ground handoffs in [role contracts](references/roles.md); save approvals, attempts, and evidence using [task state](references/state.md). Read [verification](references/verification.md) before approving a check plan or evaluating results, and [UI/UX](references/ui-ux.md) for material interface changes. Use [reporting](references/reporting.md) for notices, evidence presentation, and final delivery. Read only the adapter for your actual route: [Codex](adapters/codex.md), [Conductor](adapters/conductor.md), or [ChatGPT](adapters/chatgpt.md). Each applies the same policy with the tools and permissions actually exposed. When this exact package is explicitly adopted as governing, use its packaged references and selected adapter without a second orchestration policy; see [adoption](references/authority.md#adoption).

**Stage-bound orchestration:** Dispatch only necessary eligible roles under [workflow](references/workflow.md). An approved unchanged plan is closed; do not dispatch implementation code/security reviews on plans. Reuse qualified independent workers and unaffected evidence. Run independent tasks and eligible workers concurrently only with proven isolation and actual host support. Conductor uses its native route when authorized; no external orchestration engine, Codex or Work is required for that route.

**UI/UX delivery (including narrow UI changes):** Default to [desktop-first visual delivery](references/ui-ux.md#visual-first-delivery-and-test-approval). Implement and independently assess every UI change within the authorized initial viewport scope (desktop by default; mobile-only or another scope when explicitly authorized), correct findings and obtain owner visual acceptance before deciding any additional viewport scope. Use minimum static and direct browser evidence, not automated tests for visual-only delivery. Separate approval is required for any later test or extended verification scope. Preserve mandatory safeguards and disclose deferred dimensions; visual acceptance is not final acceptance or release authorization.

**Verification for every delivery:** Map applicable criteria to evidence and use proportionate methods; no new automated tests without separate explicit owner authorization. Visual-only tests are not routine and require a specific owner request. Apply [risk-based verification](references/verification.md#risk-based-verification-and-test-authorization) and [web quality/SEO applicability](references/ui-ux.md#web-implementation-quality-and-seo-applicability) where relevant. Mandatory checks and scoped semantic HTML are not waived by omitting automated tests.

**Mandatory author separation:** No agent/session may author or correct both production and automated test changes for the same delivery. Assign a distinct actual test-author context with a separate write scope only when necessary test changes are explicitly authorized; no test author is required otherwise. The coordinator checks authorship and actual diffs before integration, including on resume or correction. No-new-tests and delegation exclusions do not waive this boundary. Read [authoring boundaries](references/roles.md#production-and-test-authorship) before dispatch or writing.

Do not simulate missing tools, actors, evidence, or approval. Keep unaffected work moving, report the exact blocked prerequisite, and use an honest handoff if permitted. Stop at the requested deliverable or owner acceptance gate; acceptance does not itself authorize merge or deployment.
