# Install, retrieve or invoke Software Delivery

This guide is for the source checkout. The neutral ZIP excludes this file. Keep its complete contents together; the workflow itself needs no Python, Node.js, plugin, service, or new executable. Installing or retrieving the skill does not install Context7 or grant a worker access. For applicable technical work, use the [documentation policy](references/technical-documentation.md) with actually available, authorized retrieval or official version-matched sources.

## Choose and record the pin

Use a reviewed full Git commit SHA (for a candidate, the exact delivery PR HEAD). Verify the checkout with `git rev-parse HEAD`; do not test a moving branch name or merely match the version string. Record the repository, full commit SHA, package path, `SKILL.md` version, and governing policy in task state. Optionally add an archive checksum to identify the copy. A checksum, retrieval or installation alone is not policy adoption. If using a ZIP, verify its bytes and source provenance against the chosen pin; the human version alone does not identify the candidate. See [versioning and rollback](CHANGELOG.md).

## Manual copy without scripts

1. Obtain the file tree at the chosen immutable Git revision, through a checkout or downloaded source. If starting with the neutral ZIP, extract into a single directory named `software-delivery`, keeping `SKILL.md` at that directory's root.
2. Copy the full directory to an isolated project's `.agents/skills/software-delivery/`. Use the same layout on Windows, macOS or Linux: `<project>/.agents/skills/software-delivery/SKILL.md`. The user-level alternative is `~/.agents/skills/software-delivery/` (PowerShell: `$HOME/.agents/skills/software-delivery/`) **only** for authorized installs in a client that supports it; not for this manual evaluation.
3. Preserve the folder structure: `SKILL.md`, `references/`, `adapters/`, `templates/` and `CHANGELOG.md`. A source copy may also contain this guide; nothing required by the runtime links to it. Do not copy just the entry point, flatten links, or keep parallel vendor-specific copies.

## Optional repository tools

From the exact source checkout's root, substitute an actual disposable project path (example shown in PowerShell; quote paths on other shells as well):

```powershell
python scripts/install_skill.py software-delivery --project "D:\sandbox\delivery-fixture"
python scripts/package_skill.py software-delivery
```

The installer **replaces the selected skill directory**, not other skills. Back up the prior verified copy before any intentionally authorized replacement. Do not use a global or active project destination for these checks. The ZIP is `dist/software-delivery.zip` with `SKILL.md` at the archive root; don't commit it. The packager checks direct entry-point links, not nested reference/anchor validity; inspect those separately when validating a package. A successful copy or ZIP build doesn't prove discovery, invocation, independent worker access, or runtime acceptance.

## Select the actual route

| Host | How to provide and invoke the chosen version |
| --- | --- |
| Codex Local (desktop, CLI or eligible IDE) | Where the actual client discovers `.agents/skills`, start from the intended project. Use the exposed skill selector or `$software-delivery` where supported. Confirm the selected copy and pin: two same-name copies are not merged. Inspect actual permissions and the [Codex adapter](adapters/codex.md#codex-local). |
| Codex Cloud | Supply the exact package through the authorized task checkout/environment. Current and Legacy differ; check actual setup, access and controls. Don't assume the package, local machine or worker tools are shared with Desktop or CLI. Invoke through an exposed selector if supported, or use the pinned handoff below. |
| Conductor on Dot | Provide the complete pinned Markdown tree in an accessible checkout or as attachments preserving the path mapping. Use the pinned handoff below for a bounded task or evaluation. Only a separate explicit adoption may select this package as governing for a wider scope. For the authorized [Dot-native route](adapters/conductor.md), verify actual capabilities and the applicable owner/Dot scope; a binding native-only route has no substitute. If retrieval fails, supply the whole verified package explicitly or block the dependent stage. Do not assume upload, auto-sync, installation or replacement of the current governing policy. |
| ChatGPT Work Cloud | Supply the pin in the authorized cloud workspace; use the eligible skill selector or approved upload when actually exposed, otherwise use the pinned handoff below. Verify actual hosted worker and artifact access. Separately enabled local access does not make this Work Local or give workers a local checkout. See [Work Cloud](adapters/chatgpt.md#work-cloud). |
| ChatGPT Work Local | Use the eligible Work desktop route on the selected computer and project with the required permissions. Make the pin available through permitted local files or as accessible attachments; use a verified selector or the pinned handoff below. Do not assume Codex is required or that a native worker inherits that local workspace. See [Work Local](adapters/chatgpt.md#work-local). |
| Ordinary ChatGPT | Attach the complete pinned Markdown or provide exact-revision repository links and ask the assistant to read needed references it can access. State the task and boundaries. Use a real manual worker handoff if native independent tools aren't exposed and policy allows it. No implied shell, parallelism, background work or installation. |

[Official Build Skills guidance](https://learn.chatgpt.com/docs/build-skills) and [ChatGPT Skills availability](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) are not account-specific proof. ZIP upload, where a workspace actually exposes it, differs from manually reading files; neither grants authorization for project actions.

## Pinned invocation handoff

For Codex Cloud, ChatGPT Work, or any other route without a confirmed selector, supply the whole pinned package in the authorized workspace or as accessible files and paste:

> Read the pinned `software-delivery/SKILL.md` entry (under `skills/` in the source checkout) and the required linked references from `<repository>` at `<full commit SHA>`. Confirm the actual loaded version, source pin, and supported execution route. Apply it only to `<bounded authorized task and permissions>`. If you cannot establish the exact source, authorized route or required independence, stop dependent work and name the missing prerequisite. Do not treat retrieval as installation, policy adoption, or migration of other tasks. When this exact package is explicitly adopted as governing, its packaged references and applicable adapter are sufficient; keep active tasks on their existing pins unless separately migrated.

## Optional owner evaluation after delivery

Use the exact reviewed candidate and a disposable project with a small documentation fixture; do not activate this policy in active environments. Explicitly authorize the bounded evaluation only, no production writes, merge or deployment. Ask the coordinator to identify the exact package copy, select and justify a route, respect a missing approval or mandatory independent context, and record actual evidence with pass/blocked/skipped states. Verify the discovered or retrieved version, native worker identity where available, and manual fallback where not. Separate what was exercised from what was just documented. End without migrating or changing other skills; retain the prior package and task history. Representative real-project campaigns remain a separate evaluation phase.
