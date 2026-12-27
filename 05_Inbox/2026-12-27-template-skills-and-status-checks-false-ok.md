---
date: 2026-12-27
from: Template, process-p2 (ревью Codex, R1, R2, R4)
kind: code
status: open
---

# Nature и TinyWhoopPlayground: забрать из Template исправления `skills.mjs` и `stageStatus.mjs`

**Почему.** Ревью Template нашло в этих скриптах случаи, когда проверка печатает OK при неверном состоянии. Все
воспроизведены в Template тестами до правки. Код тот же и у соседей: сверено `diff` 2026-12-27, различия только в
комментариях (Nature `cb8ea60`, TinyWhoopPlayground `4f7c761`). У них самих дефекты не воспроизводились.
Подробности — [ревью](../Projects/Template/02_Journal/reviews/stage-p2-codex.md), исправления — Template `212551b`.

| Дефект | Где тот же код |
| --- | --- |
| `npm run skills` при пустой или потерянной `.agents/skills/` удаляет рабочую копию `.claude/skills/` и печатает `SKILLS_OK`; источник с нарушенным форматом сначала заменяет годную копию, потом даёт код 1 | Nature, TinyWhoopPlayground |
| статус `STAGE_STATUS_OK`, когда этап закрыт на параллельной ветке или, при `last_closed: —`, на неслитой | Nature |
| тег выпуска (`v0.1.0`) считается закрытием этапа | Nature |

**Что именно сделать.**
- `scripts/skills.mjs`: `sourceProblems()` и его вызов до `writeCopy`; тест самой команды `--write`.
- `scripts/stageStatus.mjs` в Nature: `apart` и `seen` в `readRepo`/`judge`, список `CLOSING_TAGS`. Семейства там свои:
  есть `stage-01a`, `stage-b1`, `stage-p2` — список Template не годится.
  Известный предел `seen` (ревью, круг 2, R8; долг Template T-28): после слияния параллельных закрытий отказ снимает любая
  правка файла статуса, даже пустая строка. Перенося, лучше сразу сравнивать `last_closed` и «Дальше».
- `scripts/folderStatus.mjs` TinyWhoopPlayground устроен иначе, на эти случаи не проверялся: проверить.

**Чем рискуем, если не сделать.** Перенос или переименование `.agents/` молча оставит Claude без скилов.
