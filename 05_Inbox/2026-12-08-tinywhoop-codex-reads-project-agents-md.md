---
date: 2026-12-08
from: TinyWhoopPlayground, процессный этап P5 «Общий AGENTS.md» (тег `process-p5`)
kind: practice
status: accepted 2026-12-10
---

> **Владелец, 2026-12-08:** сделать этапом 4 ревью `CLAUDE.md` TinyWhoop, после этапа 3 «общие скилы»
> ([claude-md-refactoring.md](../Projects/TinyWhoopPlayground/01_Specs/claude-md-refactoring.md), «Stage 4»). Статус
> остаётся `open`, пока правка не перенесена в оба файла.
>
> **Применено в TinyWhoopPlayground, процесс P7 (тег `process-p7`), 2026-12-10** — по принятому владельцем предложению,
> с текстом, исправленным после пробы: правила называет `AGENTS.md` проекта (условие ниже, «`CLAUDE.md` — строка
> `@AGENTS.md`», требовало открыть `CLAUDE.md`). `Games/AGENTS.md` и `Games/CLAUDE.md` — коммит `f5f2331` в
> `C:\Projects\Games`; протокол ревью Codex — коммит этого этапа в `Docs`. Сверх предложения: строка 18 `Games/AGENTS.md`
> (обязанности «in CLAUDE.md») и строка 6 `Games/CLAUDE.md`.
> [Отчёт](../Projects/TinyWhoopPlayground/02_Journal/process/stage-p7-codex-agents-md.md).

# Вести ревьюера Codex к AGENTS.md проекта: у проекта на общем AGENTS.md файл `CLAUDE.md` — только заглушка `@AGENTS.md`

**Почему.** С P5 все инструкции TinyWhoop — архитектура, команды, правила кода, процесс, ревью — лежат в `AGENTS.md`.
`CLAUDE.md` теперь одна строка `@AGENTS.md`: только так Claude Code читает AGENTS.md под общим `Games\CLAUDE.md`
([урок](../04_Lessons/2026-12-05-tinywhoop-parent-claude-md-hides-project-agents-md.md)). Два общих файла по-прежнему
посылают Codex в `CLAUDE.md` проекта:

- `C:/Projects/Games/AGENTS.md`, «Current role»: «Read … the project's CLAUDE.md for architecture, commands and
  rationale»;
- [codex-review-workflow.md](../00_Reference/codex-review-workflow.md), «Как загружаются инструкции»: «Локальные
  инструкции также поручают прочитать соответствующие `CLAUDE.md`». Ожидаемый ответ первого чата там — «общий
  AGENTS.md, общий CLAUDE.md, локальные файлы и правила игры».

Проба B этапа ([отчёт](../Projects/TinyWhoopPlayground/02_Journal/process/stage-p5-agents-md.md), «Проверка», критерий 1)
показала: Codex сам получает `AGENTS.md` проекта целиком, до первого инструмента. Буквальное исполнение ничего не
ломает — Codex прочтёт строку `@AGENTS.md`. Но указатель ложный: архитектуры в `CLAUDE.md` уже нет. Ревьюер, который не
нашёл её там, может решить, что правил у проекта нет.

**Что именно сделать.**

- В `Games/AGENTS.md` заменить строку на: «Read C:/Projects/Games/CLAUDE.md for the shared knowledge map, and the
  project's AGENTS.md — or its CLAUDE.md, where the project keeps its rules there — for architecture, commands and
  rationale». Число строк файла не меняется, потолок — 60.
- В `codex-review-workflow.md`, «Как загружаются инструкции», написать: «Локальные инструкции поручают прочитать
  `CLAUDE.md` проекта, если правила лежат в нём. У проекта на общем `AGENTS.md` (`CLAUDE.md` — строка `@AGENTS.md`)
  правила уже в `AGENTS.md`». Ожидаемый ответ первого чата: «общий AGENTS.md, общий CLAUDE.md, AGENTS.md проекта (или
  его CLAUDE.md), правила игры».

**Чем рискуем, если не сделать.** Каждый проект, перешедший на общий AGENTS.md, получит от общих файлов указание на
пустую заглушку. Ревьюер Codex потратит ход на поиск правил или сочтёт, что их нет. Первый такой проект — TinyWhoop с
2026-12-08, после слияния P5 в `develop`.
