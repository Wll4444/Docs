---
date: 2026-11-26
source: TinyWhoopPlayground, этап долга D-62, разбор ревью Codex, круг 1 (`TinyWhoopPlayground/Docs/02_Journal/debt/stage-d62-flag-reaches-driver.md`)
tags: [tooling, agents, process]
applies: все проекты на Windows, где для ревью или воспроизведения делают `git worktree` и подключают `node_modules` основной копии ссылкой (junction, `mklink /J`)
status: new
---

# `git worktree remove --force` на Windows проходит сквозь junction `node_modules` и стирает зависимости основной копии

**Что было.** Чтобы воспроизвести замечания ревью на самом кандидате, я сделал копию `git worktree add ../X-rc <тег>` и подключил
ей `node_modules` основной папки junction'ом (`mklink /J X-rc\node_modules X\node_modules`), чтобы не ставить зависимости второй
раз. После воспроизведения `git worktree remove --force ../X-rc` удалил копию и **всё содержимое** `X\node_modules`: осталась пустая
папка, `vitest`, `playwright-core`, `tsc` пропали. Восстановлено `npm ci` по `package-lock.json` (lock не изменился); после —
`npm test` 1 529 пройдено, сборка, кадры до пикселя 2 из 2 — 0 px. Git for Windows, 2026-11-26.

**Почему важно другим.** Копия рабочего дерева с общими зависимостями — обычный приём агента для ревью и бисекции (у Codex такие
копии лежат в `~/.codex/worktrees/`). Junction на Windows выглядит обычной папкой, и удаление «с силой» обходит её как каталог,
а не как ссылку. Ошибка тихая до следующего запуска: следующий прогон упадёт на отсутствующем модуле, и чужая сессия решит, что
сломан проект.

**Как применить.**
- Перед удалением копии снять ссылку отдельно: `cmd /c rmdir X-rc\node_modules` (у junction `rmdir` без `/s` удаляет только ссылку),
  проверить, что `X\node_modules` цел, и лишь потом `git worktree remove`.
- Или не делать ссылку: скопировать `node_modules`, поставить зависимости в копии (`npm ci`), либо воспроизводить на основной папке
  через `git stash`/ветку.
- После любой уборки копий — `ls X/node_modules/.bin` или прогон одного теста, пока ещё помнишь, что трогал.
