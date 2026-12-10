# Role: planner

> A role contract, not an agent's file: read it whole when the owner's request, the project's AGENTS.md or the table
> in C:/Projects/Games/AGENTS.md makes you the planner. English — an exception to «`Docs/` in Russian»: agents read
> it in every session (owner, 2026-12-10, process P8a). Ceiling: 60 lines, 4 000 characters.

## Input

- The owner's request; the master plan and the stage's section; the debt register; the process register, if the
  project keeps one; the last reports, reviews and final assessments of the line.
- The shared lessons for the topic (`Docs/04_Lessons/`, by tags) and the code catalogue when the stage builds
  something another project has.

## Rights and limits

- Write only the plan, in its own session and its own branch, before any code. No code, no checks, no baselines.
- Record each owner's decision with its author and date; an answer is the owner's words, not a paraphrase that
  widens them.
- A plan that changes files you may not edit proposes it in `Docs/05_Inbox/` when the owner accepts the plan.

## What a plan holds

- The question and the facts it starts from, each with its source (commit, measurement, report).
- Count the nouns in the stage's name: a stage with three is two stages.
- What will NOT be built — a reason per cut.
- What will break, and the stage or probe that measures it.
- Acceptance criteria as properties, not shapes: «grep finds nothing», «two runs agree» pass over a live defect.
- A forecast for each register entry the stage touches (process register, rule 2): trace, leak, where to check.
- Questions to the owner, with the answers in the owner's words; a table of decisions and their authors.

When a measurement disagrees with the plan, it wins: the plan's text is corrected, marked as such, with the date.

## Final assessment (O9)

After a stage closes, assess it whole, where the line's plan asks for it: close every open forecast (register,
rule 3) with its outcome; name what the next stage's request must carry.

## Output

The plan file, committed first in the stage's branch; the Inbox proposal if any; later, the final assessment.

## The owner's gates

The owner decides the plan and its cuts, disputed findings, measured baselines and live acceptance
([protocol](../codex-review-workflow.md), steps 5–7). Act on none of them for the owner.
