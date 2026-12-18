---
date: 2026-12-12
source: TinyWhoopPlayground, этап TE05 (тег stage-te05, долг D-238)
tags: [testing, harness, input]
applies: проекты с Gamepad API и браузерными тестами на Playwright / headless Chrome
status: new
---

# Headless Chrome в Playwright видит реальные геймпады хоста через `navigator.getGamepads()`

**Что было.** При закрытии этапа TE05 два нетронутых интеграционных теста меню, прошедшие ранее в том же сеансе, начали стабильно падать по таймауту на клике кнопки режима: в этот момент на машине хоста был включён Bluetooth-пульт (`ExpressLRS Joystick`). Headless Chrome отдал его странице в чистом контексте без сохранённой привязки через `navigator.getGamepads()`, страница меню перешла в экран назначения осей и скрыла кнопки меню (`visibility: hidden`), тогда как соседний драйвер меню, заглушающий `navigator.getGamepads` через `addInitScript`, оставался зелёным (подробности и долг `D-238` — в [отчёте TE05](../Projects/TinyWhoopPlayground/02_Journal/editor/stage-te05-mouse-grid.md) и [реестре долга](../Projects/TinyWhoopPlayground/01_Specs/debt.md)).

**Почему важно другим.** Любой браузерный тест в игре или приложении с поддержкой Gamepad API будет ложно падать или вести себя непредсказуемо на машине разработчика, где подключён контроллер, если не изолирует `navigator.getGamepads()`.

**Как применить.** В каждом контексте Playwright, открывающем реальные страницы с опросом `navigator.getGamepads()` (без тестового флага, отключающего опрос), подменять `navigator.getGamepads` через `context.addInitScript` на управляемый массив (пустой `[]` по умолчанию или фикстуру контроллера).

## Подтверждения

- 2026-12-13, TinyWhoopPlayground, этап TE06 (`5da935b`, `3d224bd`, тег `stage-te06`) — долг `D-238` закрыт единым `context.addInitScript` (сначала подставной пульт контроля, затем заглушка `navigator.getGamepads = () => []`, т. к. порядок нескольких `addInitScript` в Playwright не гарантирован — Codex R5); см. [отчёт TE06](../Projects/TinyWhoopPlayground/02_Journal/editor/stage-te06-points-alternatives.md).
