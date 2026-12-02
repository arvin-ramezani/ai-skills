# Worker handoffs for Cezar and Codex

Give this guide to the ChatGPT conversation helping you set up orchestration. Use it after the current Cezar experiments.

## Request for the orchestration chat

Help me define what each worker returns when its step finishes. I want the lead agent to collect those records automatically and give the Reporter enough evidence to produce one short English HTML report per task. Check my latest tested workflow before choosing how to pass or store records. The fields below are a proposed contract. Map them to the roles and outputs my setup actually supports.

## Shared instruction for every worker

> At the end of your step, return the task, your role, the revision you worked on, and one evidence entry per acceptance criterion you touched. Say what you did or observed, give the result, and point to the exact file and case, diff, command output, or review finding. For unfinished work, state what is missing and who should act next. Report only actions you performed or evidence you inspected. If the revision or result is unknown, say so.

The lead agent supplies the task and criterion IDs before dispatch. It can attach the run ID, step ID, or revision when the runner already knows them. Keep the evidence tied to the actual version inspected, including working-tree changes when relevant.

| Role | What to return |
| --- | --- |
| Code Writer | Behavior changed, affected criterion, and a diff or file reference. List any checks actually run. |
| Test Writer | Behavior covered, test file and case, and whether the test was written or corrected. Use `not_run` when this step did not execute it. |
| Verification step | Exact command, revision, exit status, pass/fail counts, failing case if any, and a saved output reference. A command step can supply this record directly. |
| Failure Diagnosis | Expected and observed behavior, supporting evidence, and the proposed owner of the fix. If the cause is unclear, record the missing evidence or decision. |
| Code or Test Correction | Finding addressed, change made, new revision or diff, and the check that needs to be rerun. Preserve the original failure record. |
| Independent Reviewer | Scope and revision inspected, verdict, and findings with evidence. If blocked, state what prevented review. |

## Example: what the Test Writer returns

The following values are illustrative. Replace placeholders with real references.

```yaml
task: Account registration
revision: "<revision tested or edited>"
evidence:
  - criterion: AC2
    role: test_writer
    kind: test_written
    result: not_run
    ref: "tests/registration.test.ts | rejects a duplicate email"
    revision: "<revision tested or edited>"
open_items:
  - criterion: AC2
    owner: verifier
    action: Run the duplicate-email case on this revision.
```

When verification runs, it appends a separate entry for `AC2` with `kind: test_run`, the actual result, the revision, and a reference to the command output. The Test Writer's entry stays in the history. A later successful run on the same revision can verify the criterion.

## What the lead agent passes to the Reporter

Keep the existing report input: `task`, `revision`, `criteria` (each with `id` and `behavior`), `evidence`, and `flow` when it clarifies the behavior. A flow edge has `from`, `to`, a source `ref`, and an optional `when`. Carry open items forward with their owner and next action. Preserve earlier attempts so the reader can follow a correction.

The Reporter delivers one standalone **`task-report.html` in English**. Use `lang="en"`, left-to-right text, and inline CSS. It should open offline and read well on a phone. Attach the file, provide its download link, or return its path in a local run.

Start with one sentence on the outcome and count each criterion once. Add a small diagram when a branch or correction is easier to see. Put evidence references in an expandable section and finish with any open action. A passing test needs execution evidence for the reported revision. Distinguish an explicit `not_run` from missing evidence. Keep unresolved contradictions visible and give the independent review verdict separately.

## Decision for the other chat

Identify how a later Cezar step can retrieve these records after a worker exits or resumes. Use the simplest mechanism the experiments confirm. Then give me a short, ready-to-paste completion instruction for each role in my actual workflow, plus one example of how the lead passes collected evidence to the Reporter.

[Reporting approach shown by Maximilian at 17:27](https://www.youtube.com/watch?v=Jesl78tutnY&t=1047s)


## Owner reporting preference

Use dark mode by default, regardless of system preference, unless the user requests another theme. Prioritize readability: clear typography, comfortable spacing, strong contrast for text and diagrams, and readable status labels. Keep the design simple.
