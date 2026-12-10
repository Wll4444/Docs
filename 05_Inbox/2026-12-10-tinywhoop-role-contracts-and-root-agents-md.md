---
date: 2026-12-10
from: TinyWhoopPlayground, план процессного этапа P8 «Роли без имён агентов и один корневой AGENTS.md» (side, ветка `process/p8a-role-contracts`)
kind: practice
status: done
---

> **Владелец, 2026-12-10, в чате плана P8:** принято, вариант А — Claude правит общие файлы и коммитит по этому
> предложению: P8a — контракты ролей, P8b — корневые файлы. Статус остаётся `open`, пока обе части не перенесены.
>
> **Применено, часть 1 (P8a):** TinyWhoopPlayground, 2026-12-10, `process-p8a` — `00_Reference/roles/`, протокол ревью,
> `README.md` (коммит этапа в `Docs`); корневой `AGENTS.md` — коммит `1a55ae4` в `C:\Projects\Games`. Часть 2 — P8b.
>
> **Применено, часть 2 (P8b), иначе, чем в п. 2 ниже:** TinyWhoopPlayground, 2026-12-10, `process-p8b`. Проба шага 0:
> корневой `CLAUDE.md` из строки `@AGENTS.md` не раскрывается (импорт выше корня проекта — внешний, без одобрения
> молча пропускается), а `AGENTS.md` Claude Code читает сам, пока в цепочке нет ни одного `CLAUDE.md`. Решение владельца
> в чате P8b — отказаться от `CLAUDE.md` совсем, всеми проектами сразу. Корень — коммит `31674a0`; Golf `5ecdd2d`,
> Darts `0700573`, Rubiks-cube `44f28cb`, Template `9e46d62`, Nature `41bb047` (`develop` каждого); `Docs` — коммит
> этапа. Остаток — [предложение о прозе проектов](2026-12-10-tinywhoop-claude-md-mentions-after-p8b.md).

# Роль агента — контрактом без имени агента, а корневые `CLAUDE.md` и `AGENTS.md` — одним `AGENTS.md` для всех агентов

**Почему.**
- Роль записана на имя агента: корневой `AGENTS.md` — «This file sets Codex's role», «Claude Code implements»; в
  протоколе ревью — строки **Claude:**, у TinyWhoop — **Gemini:**. В Nature (Б-2, Б-3) Codex по поручению «сделай
  этап» не закрыл этапы, потому что текст его имени запрещал закрытие
  ([урок](../04_Lessons/2026-11-18-nature-codex-implementer-follows-reviewer-scope.md)); каждый новый агент — заплатка
  в общих текстах (`c18b99a`).
- Корневых файлов два: Claude читает только `CLAUDE.md`, Codex — оба, и подагенты Codex читают каждый указатель
  заново ([урок](../04_Lessons/2026-12-10-tinywhoop-codex-subagents-reread-instructions.md)). Свести их в один
  `AGENTS.md` нельзя, пока в нём роль Codex «только ревью»: её получил бы и Claude.
- Направление — раздел 1 [agent-roles-and-automation.md](../00_Reference/agent-roles-and-automation.md) и «Stage 5»
  [ревью CLAUDE.md TinyWhoop](../Projects/TinyWhoopPlayground/01_Specs/claude-md-refactoring.md).

**Что именно сделать** (тексты и пробы — в
[плане P8](../Projects/TinyWhoopPlayground/01_Specs/process_p8_roles_root_agents_md.md)):

1. **P8a.** `00_Reference/roles/planner.md`, `implementer.md`, `reviewer.md` — на английском (владелец: агенты читают
   их постоянно), каждый не больше 60 строк и 4 000 символов; исключение из «`Docs/` по-русски» — строкой в шапке
   контракта. В `reviewer.md` переезжают «Current role» и «Review discipline» корневого `AGENTS.md`. В корневом
   `AGENTS.md` — таблица «роль → агент» по умолчанию (Claude Code — исполнитель и планировщик, Codex — ревьюер, другой
   агент — по поручению или `AGENTS.md` проекта). Протокол ревью: строки **Владелец:** / **Исполнитель:** вместо
   **Claude:**, в шапке нового файла ревью — `role`, `agent`, `model`; имена файлов не меняются.
2. **P8b.** Корневой `CLAUDE.md` — одна строка `@AGENTS.md`; корневой `AGENTS.md` — карта общей базы, правила записи в
   `Docs/`, таблица ролей; предел 60 строк и 4 000 символов. Тексты, называющие корневой `CLAUDE.md`, — протокол,
   `README.md`, `AGENTS.md` этой базы — ведут к корневому `AGENTS.md`. Ревью Codex реализации.

Переход каждого проекта на свой `AGENTS.md` (Template, Nature, Golf, Darts, Rubiks-cube, Cube, Docs) — не здесь:
отдельное предложение при закрытии P8b.

**Чем рискуем, если не сделать.** Следующая смена роли агента повторит случай Nature; каждый новый агент — ещё одна
заплатка в общих текстах; Codex по-прежнему читает два корневых файла в каждом журнале, а корень нельзя свести в один.
