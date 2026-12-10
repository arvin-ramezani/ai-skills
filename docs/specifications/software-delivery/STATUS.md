# Software Delivery Framework status

Roadmap: [Issue #14](https://github.com/arvin-ramezani/ai-skills/issues/14). This index resolves the disposition of historical documents; it neither changes their text nor activates a policy.

| Phase | Authority and disposition |
| --- | --- |
| 1 — Discovery | [Historical discovery](../../improvements/software-delivery/README.md), independently reviewed in [PR #15](https://github.com/arvin-ramezani/ai-skills/pull/15), merged at [5c1d5fc](https://github.com/arvin-ramezani/ai-skills/commit/5c1d5fc1d95b0a61aa680de0a708ebc01359ea92). |
| 2 — Specifications | [Approved specification snapshot](https://github.com/arvin-ramezani/ai-skills/tree/92242e662655fb8ce713a560dd68df773f8a160d/docs/specifications/software-delivery), integrated in [PR #16](https://github.com/arvin-ramezani/ai-skills/pull/16) at [92242e6](https://github.com/arvin-ramezani/ai-skills/commit/92242e662655fb8ce713a560dd68df773f8a160d). |
| 3 — Shared skill and adapters | [Package source](../../../skills/software-delivery/SKILL.md). Use the delivery PR and its exact commit and gate evidence on the roadmap to determine review and acceptance status. |
| 4 — Distribution and controlled updates | [Installation and retrieval](../../../skills/software-delivery/INSTALL.md) and [version/compatibility](../../../skills/software-delivery/CHANGELOG.md). Distribution is not runtime acceptance or authorization to activate the skill. |
| 5 — Evaluation | Deferred; real-project evaluations and end-to-end client invocation are not completion claims of the Phase 3–4 delivery. |
| 6 — Maintenance | Deferred; no recurring monitoring, release publication or automatic rollout is established here. |

## Which source governs?

- [Owner decision record](https://github.com/arvin-ramezani/ai-skills/pull/16#issuecomment-7585058375): all recommended D01–D11 choices and their conditions were approved at exact reviewed Phase 2 HEAD `05a2877e9bef711432b67cebca259787d5ef1997`. The [decision register at that HEAD](https://github.com/arvin-ramezani/ai-skills/blob/05a2877e9bef711432b67cebca259787d5ef1997/docs/specifications/software-delivery/decisions.md) preserves the historical OPEN wording; use the subsequent owner record to determine decision disposition.
- [Accepted integration and Phase 3 planning handoff](https://github.com/arvin-ramezani/ai-skills/issues/14#issuecomment-7585184543): the Phase 2 merge tree is identical to the approved reviewed tree, `031310a4d12f4ed8a37f9abf35a8ef56e500c0b2`. This record also explains accepted versus provisional sources.
- [PR #12](https://github.com/arvin-ramezani/ai-skills/pull/12) and [PR #13](https://github.com/arvin-ramezani/ai-skills/pull/13) were unmerged at the implementation baseline. The shared skill draws dependency and write containment safeguards from approved Phase 2, not PR #13's branch, and adopts no provisional dark HTML default from PR #12. Recheck actual upstream status before any future legacy changes.
- The approved Phase 2 snapshot and approval links are requirements provenance, not runtime dependencies. The self-contained skill governs a task only after explicit adoption of a pinned version. Legacy interfaces remain unchanged until separately reviewed, verified and authorized migration.
