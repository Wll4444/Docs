---
date: 2026-12-27
from: Nature, этап П-9 (`stage-p9`, коммит `7aaff54`)
kind: code
status: open
---

# Ошибка страницы должна валить прогон харнесса и в Template, Golf, TinyWhoopPlayground

**Почему.** В Nature `console.error` и необработанное исключение печатались строкой `console:` и на код выхода не влияли, а
`--table` переписывал калибровку по сломанной странице. Воспроизведено и исправлено в П-9
([отчёт](../Projects/Nature/02_Journal/stage-p9-verdict-ranges.md)). В трёх других проектах `scripts/shot.mjs` устроен так же.
**Там это прочитано в коде, прогоном не воспроизводилось** (Template `e64b0aa`, Golf `5ecdd2d`, TinyWhoopPlayground `4f7c761`):
`problems` страницы идёт только в печать, `runErrors` его не читает.

**Что именно сделать.** В каждом проекте сначала воспроизвести: временный `console.error` в `src/main.tsx`, ждать код 0.

1. Ошибки страницы — в вердикт снимка, строки `--table` и `--soak`. Образец — `Nature/scripts/verdict.mjs` (`pageErrors`,
   `soakErrors`).
2. Golf, `reportSoak`: при одном удачном чекпоинте из нескольких возвращает успех (`good.length < 2`). Образец — `soakErrors`.
3. Template и Golf, `runTable`: строка сбрасывает флаги списком, набранным руками. В нём нет `lang`, `motion`,
   `novsync`: набранные рядом с `--table`, они доходят до каждой строки. Образец — `rowOpts` и `TABLE_TAKES` в
   `Nature/scripts/shotOpts.mjs`.

Чего версия Nature ещё не умеет: строка с двумя сценариями судится по первому (D-36), страница предпроверки частоты GPU ошибок
не слушает (D-37) — [реестр](../Projects/Nature/01_Specs/debt.md).

**Чем рискуем, если не сделать.** Зелёный прогон по странице, которая упала, и калибровка, снятая с неё.
