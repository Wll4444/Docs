---
date: 2026-10-01
source: Nature, этап П-2 (`scripts/scan.mjs`)
tags: [tooling, harness]
applies: все проекты на Vite 6+, где Node-скрипту (харнесс, генератор, отчёт) нужен TypeScript-код игры
status: new
---

# Node-скрипт может импортировать TypeScript игры через `runnerImport` из Vite — без tsx и vite-node

**Что было.** Скану точек в Nature нужны чистые функции из `src/world/*.ts` в Node-скрипте.
Node 22 сам снимает типы только с файлов, где импорты указаны с расширениями, а `tsx` и
`vite-node` в проекте не было, и новый пакет — отдельное решение. В Vite 8, который уже стоит,
есть `runnerImport(path, { root, configFile: false })`: он прогоняет модуль через тот же
конвейер, что dev-сервер, и отдаёт его экспорты. Первый импорт занимает около 0.2 с. Сделано в
`Nature/scripts/scan.mjs`.

**Почему важно другим.** Харнессы Golf и Template держат в `.mjs` логику, которая дублирует
TypeScript игры или читает её через страницу в браузере. Где нужна чистая функция (рельеф,
правила, конфиг), её можно звать напрямую из скрипта, и тогда она одна, а не две.

**Как применить.**
- `import { runnerImport } from 'vite'`;
  `const { module } = await runnerImport('/src/…/x.ts', { root, configFile: false, logLevel: 'error' })`.
- `configFile: false`, чтобы не тянуть плагины dev-сервера, если они не нужны модулю.
- Логику держать в `.ts` (там её видят линтер и `tsc`), а в `.mjs` оставлять только флаги и
  печать.

## Подтверждения

- 2026-10-21, TinyWhoopPlayground, этап L03 — ридер журнала плейтеста (`scripts/playlog.mjs`) грузит разбор и описание уровня
  (`src/dev/trackReport.ts`) через `runnerImport` (~0.2 с) и рисует карту полёта по тому же описанию, из которого страница строит мир,
  а не по копии ([отчёт](../Projects/TinyWhoopPlayground/02_Journal/levels/stage-l03-first-flight.md)).
