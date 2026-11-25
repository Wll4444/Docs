---
date: 2026-11-25
from: TinyWhoopPlayground, план конструктора трасс (TE00)
kind: other
status: accepted 2026-11-25
---

Принято владельцем 2026-11-25 («надо внести изменения ещё до начала работ»). Применено в `C:/Projects/Games/AGENTS.md`,
коммит `c18b99a` корневого репозитория: две строки под заголовком.

# Общий AGENTS.md должен сказать, что он — роль Codex, а роль другого агента задаёт проект

**Почему.** С 2026-11-25 `AGENTS.md` читают два агента. В TinyWhoop владелец поручил Gemini в Antigravity исполнять этапы
плана конструктора трасс (`TinyWhoopPlayground/Docs/01_Specs/editor_master_plan.md`, O5, O7). Antigravity читает
`AGENTS.md`, отдельного `GEMINI.md` нет. Общий `C:/Projects/Games/AGENTS.md` начинается с «Current role: independent
reviewer … Claude Code implements changes» и запрещает агенту правку кода и закрытие этапа. Проектный `AGENTS.md`
TinyWhoop теперь разводит роли (раздел «Which agent you are»). Но если Antigravity прочитает общий файл первым или
отдельно, он получит роль ревьюера. Ровно так в Nature 2026-11-18 Codex-исполнитель не закрыл ни одного этапа
([урок](../04_Lessons/2026-11-18-nature-codex-implementer-follows-reviewer-scope.md)).

**Что именно сделать.** В `C:/Projects/Games/AGENTS.md`, сразу под заголовком, одна строка, например: «This file sets
**Codex**'s role. Another agent (e.g. Gemini in Antigravity) takes its role from the project's AGENTS.md, section «Which
agent you are»; for it only «Context and knowledge» below applies». Потолок файла — 60 строк, сейчас ниже.

**Чем рискуем, если не сделать.** Gemini, прочитав общий файл, будет считать себя ревьюером: код без отчёта и тегов,
или отказ править код. Это стоит захода Claude на закрытие каждого этапа — то есть того, что пилот исполнителя и
проверяет (план, H4).
