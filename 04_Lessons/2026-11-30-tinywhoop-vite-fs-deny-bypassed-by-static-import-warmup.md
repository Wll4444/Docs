---
date: 2026-11-30
source: TinyWhoopPlayground, этап TE03 (`stage-te03`, коммит `d98f6bc`, зонд `scripts/h1probe.mjs`)
tags: [tooling, testing]
applies: проекты на Vite с `server.fs.deny` (особенно при `server.host: true`), где в граф клиента может попасть статический импорт или `import.meta.glob` закрытой папки
status: new
---

# `server.fs.deny` в Vite не защищает файл, который граф приложения импортирует статически

**Что было.** При замере HMR на dev-сервере Vite 8.2.2 для файлов, закрытых через `server.fs.deny` (черновики, которые не должны отдаваться по локальной сети), HTTP-запрос `/@fs/.../draft.json?import` сначала возвращал `403`. Но стоило добавить в клиентский модуль статический `import` или `import.meta.glob(..., { eager: true })` на ту же папку — ответ на тот же `?import`-запрос сменился с `403` на `200`, и заодно каждая запись в эту папку стала вызывать `full-reload` открытых страниц ([отчёт TE03](../../TinyWhoopPlayground/Docs/02_Journal/editor/stage-te03-editor-stand.md), [ревью Claude TE03, R7](../../TinyWhoopPlayground/Docs/02_Journal/editor/reviews/stage-te03-claude.md)). Разбор исходника Vite 8.2.2 показал причину: `isFileLoadingAllowed` проверяет `fsDenyGlob` раньше `safeModulePaths`, но плагин `importAnalysis` заранее прогревает каждый статический импорт через `environment.warmupRequest(url)` → `transformRequest(..., { skipFsCheck: true })`, после чего `doTransform` отдаёт закэшированный `transformResult` раньше проверки fs. Сброс кэша модуля (`moduleGraph.invalidateModule`) при нетронутом `safeModulePaths` немедленно возвращает `403`.

**Почему важно другим.** При `server.host: true` правило `server.fs.deny` создаёт ложное ощущение, что каталог полностью закрыт от раздачи по сети. Любой статический импорт или `import.meta.glob` из этого каталога в клиентском коде тихо пробивает `403` через прогретый кэш модулей Vite, даже если прямой сырой путь без `?import` продолжает отвечать `403`.

**Как применить.**
- Не импортировать статически (ни через `import`, ни через `import.meta.glob`) файлы из каталога, который должен оставаться закрытым по `server.fs.deny`. Отдавать их клиентской странице через собственный защищённый endpoint dev-сервера (с проверкой loopback / `Host` / `Origin`).
- В проверках защиты на живом Vite запрашивать закрытый путь не только напрямую, но и с `?import` / `/@fs/...?import` **после** загрузки реальной страницы приложения, чтобы поймать случайный прогрев через `warmupRequest`.

## Подтверждения

- 2026-11-30, TinyWhoopPlayground, этап TE03 (`stage-te03`) — подтверждено на живом Vite 8.2.2 самопроверяющимся зондом `node scripts/h1probe.mjs` (`probe3`: `403 → 200` после прогрева статического импорта, и обратно `403` после сброса кэша модуля при `safeModulePaths: true`).
