---
project: Nature
path: C:\Projects\Games\Nature
kind: песочница / шаблон ландшафта
stack: R3F + Rapier + Zustand
started: 2026-09-25
updated: 2026-12-27
---

# Nature

Это не игра, а песочница для рельефа, биомов и растительности. В ней один участок
процедурной земли, зонд, который можно на него бросить, четыре вида камеры и полный
измерительный харнесс, унаследованный от Golf. На выходе получаются переиспользуемые и
**измеренные** куски (функции высот, поля биомов, рассадка, инстансная растительность) и
знание о том, сколько они стоят. Предназначены они для прототипов, которым нужен ландшафт.

**Статус:** работа идёт по [мастер-плану](../Projects/Nature/01_Specs/master_plan.md). Последний закрытый этап и
следующий — в [файле статуса](../Projects/Nature/02_Journal/status/main.md), история — в
[журнале](../Projects/Nature/02_Journal/README.md).

## Где что

- `C:\Projects\Games\Nature\AGENTS.md`
- [master_plan.md](../Projects/Nature/01_Specs/master_plan.md)
- [nature-rules.md](../Projects/Nature/06_Reference/nature-rules.md) — правила только этого проекта
- [debt.md](../Projects/Nature/01_Specs/debt.md)
- [codex-implementation.md](../Projects/Nature/06_Reference/codex-implementation.md) — порядок для Codex-исполнителя
  ([урок](../04_Lessons/2026-11-18-nature-codex-implementer-follows-reviewer-scope.md))

## Что можно взять

- **Heightfield**: [heightfield.md](../Projects/Nature/06_Reference/heightfield.md).
- **Биомы, рассадку, траву** вместе с ценой каждого шага:
  [этап 2](../Projects/Nature/02_Journal/stage-02-biomes.md),
  [этап 3](../Projects/Nature/02_Journal/stage-03-vegetation-scatter.md),
  [этап 4](../Projects/Nature/02_Journal/stage-04-grass.md).
- **`scripts/diff.mjs`**: какая доля пикселей изменилась между двумя скриншотами и **где**
  именно. Перенесён в Template (`harness-d`, 2026-09-30) — брать оттуда.
- **Скан «где может стоять прибор»** (`npm run scan`, П-2): критерии точек и поз камеры как
  данные, вердикты общие с тестами, поиск по ним. Для наследника с камерой, выбранной по
  рельефу: [отчёт П-2](../Projects/Nature/02_Journal/stage-p2-scan.md). Запускает TypeScript
  из `src/` через `runnerImport` Vite, без нового пакета.
- **Поле ветра** (этап 4b): `getWind(x, z, t)` из дорожной карты — чистая функция с порывами,
  сносимыми ветром, без знания рельефа; её копия в GLSL на целочисленном хеше, сверка копий на
  GPU (`--scenario=wind`) и качание растений с тенью. Для Облаков (#20) и Буера (#21):
  [отчёт этапа 4b](../Projects/Nature/02_Journal/stage-04b-wind.md).
- **Звук ветра** (П-5): петля синтезированного розового шума с бесшовным переходом,
  голос как чистая функция скорости ветра (`windVoice`), привязка по кадру к полю у глаза,
  проверка петли харнессом (запрошенное в записи, RMS выхода — вердикт без записи). Для
  Облаков (#20) вместе с полем: [отчёт П-5](../Projects/Nature/02_Journal/stage-p5-wind-sound.md).
- **Каскадные тени без аддона CSM** (этап 5): каскады, подогнанные к камере (чистые функции с
  тестами), и одна вставка в шейдер, которую проходит каждый материал с `onBeforeCompile`;
  харнесс проверяет порядок каскадов на GPU. Для Golf (тени деревьев вдоль фервея, этап 8) и
  любого наследника с лесом: [отчёт этапа 5](../Projects/Nature/02_Journal/stage-05-shadows.md).
- **Время события — шаг физики** (П-4): удар несёт номер шага своего броска, запись сверяет
  шаги точно, `--stall=ms` показывает, что затык страницы число не двигает. Новее, чем в
  Template и Golf: [отчёт П-4](../Projects/Nature/02_Journal/stage-p4-sound-steps.md).
- **Частота GPU рядом с замером** (П-6): `scripts/gpuClock.mjs` — семплер `nvidia-smi`, частота
  к каждому окну, цена парного A/B только по ровным парам, проверка свободного GPU до прогона.
  Для любого проекта, который пишет время GPU в запись: [отчёт П-6](../Projects/Nature/02_Journal/stage-p6-gpu-clock.md);
  предложение о переносе в Template — в Inbox. С П-7 — `heldStep` (ступень до таблицы и внутри
  окна: отсчёт «GPU idle» — отказ) и закреплённый Chromium из `playwright-core` (`npm run browser`,
  версия в записи): [отчёт П-7](../Projects/Nature/02_Journal/stage-p7-clock-step.md).
- **Общий разбор флагов** (П-8): `scripts/cli.mjs` с `cli.test.mjs` — флаг, съеденный npm в PowerShell, даёт отказ, а не
  прогон без него; имена проверяет настоящий `npm run`. Образец — TinyWhoop, здесь ещё флаги с `no-` и нет готовой
  команды: [отчёт П-8](../Projects/Nature/02_Journal/stage-p8-cli-flags.md); перенос в Template — в Inbox.
- **Тест ссылок** (Б-4): `scripts/links.mjs` с `links.test.mjs` — относительная ссылка `.md` в никуда и `CLAUDE.md` в
  репозитории краснят `npm test`: [отчёт Б-4](../Projects/Nature/02_Journal/stage-b4-doc-links.md). Чего не видит — D-38 … D-43.

## Происхождение

Этап 0 сделан из Golf, всё специфичное для гольфа вырезано.
