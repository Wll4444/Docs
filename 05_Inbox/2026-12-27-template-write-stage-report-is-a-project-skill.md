---
date: 2026-12-27
from: Template, process-p2
kind: practice
status: open
---

# В `02_Practices` строка `/write-stage-report` устарела: у трёх проектов это свой скил, а не общая команда

**Почему.** Строка называет каноном `~/.claude/commands/write-stage-report.md`, «одна на все проекты». С 2026-12 у
TinyWhoopPlayground (`process-p6`), Nature (`45dfd1c`) и Template (`process-p2`,
[отчёт](../Projects/Template/02_Journal/stage-p2-skills-and-status.md)) есть свои скилы `start-stage` и
`write-stage-report`, и в этих проектах они перекрывают общую команду. То же говорит абзац перед таблицей «Кто что уже
внедрил».

**Что именно сделать.** В `02_Practices/README.md`:
- канон строки — `Template/.agents/skills/write-stage-report/SKILL.md` (текст не называет проект, копия берёт его без
  правок); общая команда — для проектов без своего скила;
- новая строка: «Статус проекта — отдельным файлом с проверкой по графу тегов»; одна рабочая папка —
  `scripts/stageStatus.mjs` Template, несколько — `scripts/folderStatus.mjs` TinyWhoopPlayground.

**Чем рискуем, если не сделать.** Поправку к закрытию этапа внесут в общую команду, и до трёх активных проектов она не
дойдёт.
