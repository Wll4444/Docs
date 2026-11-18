---
date: 2026-10-08
from: TinyWhoopPlayground, этап 4d
kind: code
status: open
---

# Перенести в Template проверку «ленивого чанка» по собранному `dist/` — `scripts/chunks.mjs`

**Почему.** Любой проект, чьи dev-инструменты лежат в ленивых чанках (панель leva в TinyWhoop и Nature, оверлей `?perf=1`
в Template), держит обещание «обычная сессия этого не скачивает» только исходником: `lazy(() => import(...))`. Один статический
импорт где угодно втягивает пакет во вход, и ни один тест исходника этого не видит. В TinyWhoopPlayground проверка читает собранный
`dist/` — статическое замыкание входа не содержит подписи пакета, чанк панели есть, содержит её и достижим только динамическим
`import()` — и проверена ломкой (мутация P2: статический импорт → красная). Урок по подписи и положительному контролю —
[2026-10-08-tinywhoop-panel-and-harness-share-one-door](../04_Lessons/2026-10-08-tinywhoop-panel-and-harness-share-one-door.md).
Скрипт — `TinyWhoopPlayground/scripts/chunks.mjs` (≈ 80 строк, без зависимостей), запуск `npm run build && npm run chunks`.

**Что именно сделать.** Положить `scripts/chunks.mjs` в `Template/scripts/` с параметрами «имя чанка» и «подпись пакета»
(сейчас — `TuningPanel-*.js` и `\bleva__|levaType`, зашиты константами сверху файла); в Template подпись и имя — под `PerfOverlay`
или под то, что там ленивое. Добавить в `package.json` строку `"chunks": "node scripts/chunks.mjs"` и пункт в
`Docs/06_Reference/` Template. Подпись — не слово пакета (`leva` есть в «elevation»), а строка, которую пишет только он.

**Чем рискуем, если не сделать.** Каждый проект проверяет «панели нет в основном чанке» глазом по отчёту сборки, и первый
случайный статический импорт тянет UI-пакет всем игрокам, пока кто-нибудь не посмотрит на размер.

Применено в Nature, Б-3, коммиты `03c807e` (тег `stage-b3-rc`) и `c3345cf`, 2026-11-18, исполнитель — Codex:
`scripts/chunks.mjs`, два чанка (leva — `leva__panel__dragged|leva__root`, postprocessing — `EffectComposer.Buffer`).
**Слепое место образца**, найденное ревью Nature (R1): статический граф считает отложенным любое ребро `import()`.
Если вынести `import()` из колбэка `lazy` на верхний уровень модуля, проверка остаётся зелёной, а пакет загружается
при старте страницы. У `TinyWhoopPlayground/scripts/chunks.mjs` проверка тоже только статическая (прочитано
2026-11-18). Nature добавил второй шаг: production-сборка через `vite preview` в Chromium и запись запросов в трёх
режимах. Немедленный `import()` панели даёт exit 1. Брать в Template лучше эту версию. Template и TinyWhoop не
тронуты. Отчёт — `Nature/Docs/02_Journal/stage-b3-instruments.md`.
