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

## PR #17 correction trace

On 2026-12-10 the owner directed the three corrections below for the shared skill candidate and approved the independently reviewed updated plan for [draft PR #17](https://github.com/arvin-ramezani/ai-skills/pull/17). This is a task-specific delivery decision, not a rewrite of the historical approval, a change to adopted Conductor v0.3, or authority to adopt this candidate in any environment.

| Finding | Historical source and candidate contract |
| --- | --- |
| [P2-1: D06 authorization](https://github.com/arvin-ramezani/ai-skills/pull/17#discussion_r4873107382) | The pinned decision register qualified the alternative with “on unavailability”; the owner approval summary records a preferred writer and task-specific explicit authorization. For this shared candidate the later owner direction makes Codex the default, not a prerequisite outage: an explicitly authorized eligible alternative may be used regardless of Codex availability. [Writer routing](../../../skills/software-delivery/references/roles.md) preserves independent gates and the separately authorized Dot-native route. |
| [P2-2: Work Local routing](https://github.com/arvin-ramezani/ai-skills/pull/17#discussion_r4873107390) | [Work modes](../../../skills/software-delivery/adapters/chatgpt.md#eligible-work), [Codex modes](../../../skills/software-delivery/adapters/codex.md), and [installation routing](../../../skills/software-delivery/INSTALL.md#select-the-actual-route) distinguish actual capabilities and permissions. This refines the Phase 2 route and independent-context contract without changing the historical adapters. |
| [P2-3: Exact action approval](https://github.com/arvin-ramezani/ai-skills/pull/17#discussion_r4873107398) | [Sensitive action authority](../../../skills/software-delivery/references/authority.md#sensitive-action-authorization) specifies exact target and parameter binding, live comparison, and renewed approval on material change. [State](../../../skills/software-delivery/references/state.md) keeps the record separate from owner acceptance. |

See the historical [traceability matrix](acceptance.md#traceability) for REQ-01/03 (authority and role routing), REQ-04 (exact approval and material reapproval), REQ-12 (separate action permission), and REQ-13 (actual route capabilities). Scenario E11 remains part of [deferred live evaluation](acceptance.md#evaluation-scenarios-later-phases). The candidate is pending adoption; this correction makes no Phase 5, live platform, activation, merge or deployment claim.

## Standalone governance candidate

Draft PR #17 also carries the standalone `0.2.0` candidate, building on the accepted `0.1.0` baseline at `4d2825bc26b1142b3e2a1c1ec9a18c9890b69e0d`. The [package entry](../../../skills/software-delivery/SKILL.md) and its relative files are the runtime policy only after separate explicit adoption of an exact verified revision. The previously adopted Conductor policy and all active task pins remain unchanged unless separately migrated. Version identification, plan approval, exact-candidate acceptance and adoption are distinct; this page records no release, activation, or Phase 5/6 completion. See the [standalone traceability supplement](acceptance.md#standalone-candidate-traceability).
