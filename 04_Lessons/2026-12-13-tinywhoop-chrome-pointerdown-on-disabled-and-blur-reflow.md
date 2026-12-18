---
date: 2026-12-13
source: TinyWhoopPlayground, этап TE06 (коммиты c761e5e, 3d224bd, 1103f55, тег stage-te06)
tags: [ui, input, testing]
applies: веб-приложения с редактируемыми полями, кнопками действий рядом со списком и pointer-жестами в Chrome
status: new
---

# В Chrome `mousedown` сдвигает кнопку через `blur → reflow`, а `<button disabled>` всё равно получает `pointerdown`

**Что было.** В панели редактора при фокусе в поле переименования обычный щелчок мышью по кнопкам списка пропадал: на `mousedown` Chrome переводил фокус на кнопку, `blur` фиксировал новую длину текста, раскладка переносила или схлопывала строки выше, и `mouseup` попадал мимо кнопки (без `click`). Перенос на `pointerdown` вскрыл ещё три ловушки Chrome: `<button disabled>` всё равно получает `pointerdown` (хотя не получает `click`), перенос действия на `pointerup` без сверки версии состояния срабатывает после промежуточного `Ctrl+Z`, а при зажатых ЛКМ+ПКМ отпускание ПКМ после отвода ЛКМ шлёт `pointerup` с `button = 2` того же `pointerId` (см. [отчёт TE06](../Projects/TinyWhoopPlayground/02_Journal/editor/stage-te06-points-alternatives.md), [ревью Claude TE06](../Projects/TinyWhoopPlayground/02_Journal/editor/reviews/stage-te06-claude.md) и [ревью Codex TE06](../Projects/TinyWhoopPlayground/02_Journal/editor/reviews/stage-te06-codex.md)).

**Почему важно другим.** Любой интерфейс с коммитом полей по `blur` рядом с динамическим списком и любыми pointer-кнопками столкнётся с потерянными кликами при рефлоу, а наивный переход на `onPointerDown` сломает отмену уводом курсора, поведение `disabled` и многокнопочные/многоуказательные жесты.

**Как применить.** Если нужно удержать раскладку от `blur` до завершения клика: в `pointerdown` сначала выходить по `e.button !== 0` и `e.currentTarget.disabled`, затем звать `e.preventDefault()` и сохранять `pointerId` + версию/эпоху состояния; на `window.pointerup` проверять совпадение `pointerId`, `up.button === 0`, неизменность версии/эпохи и попадание в `getBoundingClientRect()`, а `blur` и действие выполнять только после этих проверок (с `pointercancel` и клавиатурным `onClick` при `detail === 0`).

## Подтверждения
