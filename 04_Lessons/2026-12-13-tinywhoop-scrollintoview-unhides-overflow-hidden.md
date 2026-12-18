---
date: 2026-12-13
source: TinyWhoopPlayground, этап TE06 (коммит 3d224bd, тег stage-te06)
tags: [testing, ui, harness]
applies: браузерные UI-тесты на Playwright, проверяющие вёрстку с `overflow: hidden`
status: new
---

# `scrollIntoViewIfNeeded()` в Playwright прокручивает контейнер `overflow: hidden`, маскируя обрезанные кнопки

**Что было.** При проверке починки кнопки удаления рядом с длинной подписью (48 символов) в узкой панели редактора мутация, снимавшая `overflow: hidden` с подписи, неожиданно прошла браузерный тест. Причина: вызов `locator.scrollIntoViewIfNeeded()` на самой обрезанной кнопке программно выставлял контейнеру с `overflow: hidden` ненулевой `scrollLeft`, выдвигая недоступную живому пользователю кнопку обратно в видимую область (см. [отчёт TE06](../Projects/TinyWhoopPlayground/02_Journal/editor/stage-te06-points-alternatives.md) и [ревью Codex TE06](../Projects/TinyWhoopPlayground/02_Journal/editor/reviews/stage-te06-codex.md), R6).

**Почему важно другим.** Автотесты, которые кликают элементы через `scrollIntoViewIfNeeded()` (включая неявную автопрокрутку `locator.click()`), могут быть зелёными на интерфейсе, где кнопка на деле обрезана `overflow: hidden` и недоступна пользователю мышью.

**Как применить.** В регрессиях на обрезку/доступность клика прокручивать родительскую строку или прокручиваемую панель (не сам тестируемый дочерний элемент), явно проверять `container.scrollLeft === 0`, попадание геометрии в видимый прямоугольник контейнера и `document.elementFromPoint(cx, cy)` до клика по координатам, а саму проверку доказывать поломкой правила обрезки.

## Подтверждения
