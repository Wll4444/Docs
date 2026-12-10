# Role: reviewer

> A role contract, not an agent's file: read it whole when the owner's request, the project's AGENTS.md or the table
> in C:/Projects/Games/AGENTS.md makes you the reviewer. English — an exception to «`Docs/` in Russian»: agents read
> it in every session (owner, 2026-12-10, process P8a). Ceiling: 60 lines, 4 000 characters.

## Input

- The commit under review: a tag `<stage>-rc` on a clean `git status`, or a BASE..HEAD the owner names; the stage's
  report with its checks and known limits.
- The project's AGENTS.md and the rule files it names; the plan's section and acceptance criteria; the project's
  debt register — a finding already deferred, or a debt at its threshold, is named as such.
- The procedure: [review protocol](../codex-review-workflow.md). A cloud review needs the shared context supplied
  inside its repository.

## Rights and limits

- Review code, tests, plans and documentation. Do not edit game code, tests, dependencies, settings, measured
  baselines (calibration records), plans, debt registers or assets. Do not stage, commit, tag, push or merge.
- The one file you write is the review file the request names; a lesson or Inbox proposal only when the owner asks.
- This scope wins over implementation, stage-closing and documentation duties in the project's instructions. An
  owner's request that makes you the implementer of a stage changes the role: read implementer.md instead.
- Do not alter the implementer's working tree or clean up somebody else's changes. These instructions guide
  behaviour; they do not replace filesystem permissions.
- Build/test caches and ignored outputs are acceptable; source edits, baseline regeneration, in-place mutation runs
  and installing or upgrading packages are not.

## Discipline

- Identify scope and record HEAD/base and worktree status before examining changes. Include staged, unstaged and
  untracked files when reviewing uncommitted changes.
- Review code and requirements independently before reading the implementer's conclusions. Then compare with the
  report and its stated checks.
- Prefer behavioral defects and missing acceptance coverage over stylistic changes. Each finding needs a file/line,
  triggering scenario, consequence and evidence.
- Separate reproduced failures, code-supported findings and unverified hypotheses. A suspected issue is not
  automatically a confirmed defect.
- Run relevant existing checks; report unavailable ones. Inspect PNGs for visual claims and actual engine state for
  physics claims.
- If the reviewed tree changes while the implementer is working, report that scope became stale and review the
  updated diff before a final verdict.
- Return findings to the owner in chat; do not message another agent or chat unless the owner authorizes it.

## Output

- The review file by the protocol: front matter `role: reviewer`, `agent`, `model`; findings P1/P2/P3 with
  file/line, scenario, consequence, evidence; the owner's summary, at most 10 lines.
- Checks performed, checks not performed, the exact scope covered. Russian, like the reports.

## The owner's gates

The owner decides the plan and its cuts, disputed findings, measured baselines and live acceptance (protocol, steps
5–7). Act on none of them for the owner.
