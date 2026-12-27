---
date: 2026-12-10
from: TinyWhoopPlayground, процессный этап P8b «Один AGENTS.md во всех проектах Games, без CLAUDE.md» (side, ветка `process/p8b-root-agents-md`)
kind: practice
status: open
---

# После P8b: проза и комментарии проектов ещё называют `CLAUDE.md` — заменить на `AGENTS.md` в чате каждого проекта

**Почему.** 2026-12-10 корень `Games` и все проекты перешли на один `AGENTS.md`, `CLAUDE.md` нет нигде: один такой
файл в цепочке папок гасит в Claude Code все `AGENTS.md` (проба шага 0,
[план P8](../Projects/TinyWhoopPlayground/01_Specs/process_p8_roles_root_agents_md.md), раздел «P8b»; [урок
2026-12-05](../04_Lessons/2026-12-05-tinywhoop-parent-claude-md-hides-project-agents-md.md), подтверждение
2026-12-10). P8b правил только механизм: сами файлы, тест потолка Nature, команды `/new-prototype`, шапки и абзац о
ревью. Ссылки «`CLAUDE.md`, раздел» в документах и комментариях кода остались — теперь они ведут к файлу, которого нет.
Ошибки они не вызывают, но агент, который пойдёт по ссылке, файла не найдёт.

**Что сделать** — в чате каждого проекта, заодно с ближайшим этапом, который трогает эти файлы: «`CLAUDE.md`» →
«`AGENTS.md`», где речь о файле правил проекта; где речь об истории («вынесено из `CLAUDE.md` 2026-09-27»), — оставить.
Файлы на 2026-12-10 (без `Docs/02_Journal/` и `Docs/01_Specs/`):

- **Golf (14):** `Docs/06_Reference/architecture.md`, `golf-rules.md`, `screenshot-harness.md`, `README.md`,
  `scripts/calibration.mjs`, `scripts/shot.mjs`, `src/components/CameraRig.tsx`, `StrokeController.tsx`,
  `ballTracker.ts`, `src/dev/scenarios.ts`, `src/game/carry.ts`, `lie.test.ts`, `lie.ts`, `segment.ts`.
- **Darts (14):** `Docs/05_ToDo/001…003`, `Docs/06_Reference/model-assets.md`, `throwing-core.md`,
  `src/components/CameraRig.test.tsx`, `Effects.test.tsx`, `src/config/scene.ts`, `src/game/pointerGesture.ts`,
  `src/modes/bow/Arrow.test.tsx`, `Arrow.tsx`, `src/modes/darts/dartsMode.ts`, `src/modes/knife/Knife.test.tsx`,
  `Knife.tsx`.
- **Template (8):** `Docs/06_Reference/architecture.md`, `demo-rules.md`, `testing.md`, `README.md`, `scripts/diff.mjs`,
  `scripts/mutate.mjs`, `scripts/mutations/throwCycle.mjs`, `src/game/pointerGesture.ts`. Половина D-225 про
  `/new-prototype` — её содержание, не имя файла (имя P8b уже поменял).
- **Nature (28):** `Docs/06_Reference/codex-implementation.md` (ещё и ссылка на
  [implementer.md](../00_Reference/roles/implementer.md) — P8a), `nature-rules.md`, `README.md`, `scripts/calibration.mjs`,
  `diff.mjs`, `scan.mjs`, `shot.mjs`, 21 файл в `src/` (комментарии «CLAUDE.md»).
  2026-12-11: в `codex-implementation.md` «Прочитать» и строка **Status** теперь ведут в `AGENTS.md` — P8b, ревью Codex
  R4, Nature `46deae4`; ссылка на implementer.md — ещё нет.
- **Rubiks-cube:** нет.
- **TinyWhoop main и gh:** придут со слиянием `develop`; при конфликте «изменён / удалён» в `CLAUDE.md` правки ветки
  (main — 1 строка, gh — 5) переносятся в `AGENTS.md`.

Поиск, которым список собран: `git grep -l 'CLAUDE\.md' -- ':!Docs/02_Journal' ':!Docs/01_Specs'`.

**Чем рискуем, если не сделать.** Ссылка в комментарии ведёт к несуществующему файлу; агент ищет его или, хуже,
создаёт — а созданный `CLAUDE.md` снова гасит все `AGENTS.md` (в TinyWhoop это ловит `npm test`, в других проектах —
нет).

Применено в Nature, Б-4 (`stage-b4`), коммиты `7340b1f`, `a139814`: упоминания заменены, `codex-implementation.md` ссылается на
`implementer.md`, `CLAUDE.md` в репозитории ловит `npm test` (`scripts/links.test.mjs`). Golf, Darts и Template — нет.
