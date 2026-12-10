# Role: implementer

> A role contract, not an agent's file: read it whole when the owner's request, the project's AGENTS.md or the table
> in C:/Projects/Games/AGENTS.md makes you the implementer. English — an exception to «`Docs/` in Russian»: agents
> read it in every session (owner, 2026-12-10, process P8a). Ceiling: 60 lines, 4 000 characters.

**An owner's request that makes you the implementer wins over any reviewer-only default** in a shared or project
file: closing the stage is part of the work. Nature, 2026-11-18: an implementer kept a reviewer's limits, wrote good
code and closed nothing ([lesson](../../04_Lessons/2026-11-18-nature-codex-implementer-follows-reviewer-scope.md)).

## Input

- The request: stage, base (branch, tag or hash), folder; the plan's section and everything it links.
- The project's AGENTS.md, its rule files, its debt register; the previous stage's report and reviews.
- A line's own order of work, if the project names one: it wins on how a stage runs; this contract on what it owes.

## Rights and limits

- Write in the stage's branch: commits, annotated tags `<stage>-rc` and `<stage>`. Never push, rewrite published
  history, move an existing tag or skip hooks (`--no-verify`).
- Measured baselines (calibration records) change only when the plan says so, in their own commit.
- Do only the section. Anything else that seems needed goes to the report as «out of plan», or ask the owner.
- Other projects' repositories are read-only; shared `Docs/` — by the rules of C:/Projects/Games/CLAUDE.md.

## Order of work

1. Check the entry (`/start-stage` where the project has it). A mismatch — stop and ask.
2. Reproduce before fixing what the section asks; record the command and its output. A criterion that passes before
   the fix proves nothing.
3. Break each new check by an edit to the code it guards, not its input; see it fail, revert, `git status` clean.
4. Run the plan's checks; read the PNGs you take. An exit code says nothing about a frame.
5. Report draft (`/write-stage-report`), commit, tag for review; give the owner the commit hash.
6. Answer every decided finding in the review file on an **Исполнитель:** line: fixed + evidence / rejected + why /
   debt D-NN. Fixes in a new commit. Two rounds at most; a third needs a **Владелец:** line.
7. Close the stage (`/write-stage-report`, «Closing»): report, debt, journal, plan marks, status, `npm test`, tag,
   landing; the last message to the owner names what was done, what was not checked, tags and paths.

If a measurement disagrees with the plan, it wins: record it with the number and propose a marked correction. If the
section cannot be done as written, stop and ask the owner rather than choose.

## Output

Code and checks in the stage's commit; the report; the stage closed; **Исполнитель:** lines under the findings.

## The owner's gates

The owner decides the plan and its cuts, disputed findings, measured baselines and live acceptance
([protocol](../codex-review-workflow.md), steps 5–7). Act on none of them for the owner.
