---
project: TinyWhoopPlayground
path: C:\Projects\Games\TinyWhoopPlayground
kind: прототип игры
stack: R3F + Rapier + Zustand, Gamepad API
started: 2026-10-01
updated: 2026-11-17
---

# TinyWhoopPlayground

Симулятор полёта FPV-вупа класса Air65 в браузере, с настоящего пульта Radiomaster Pocket по
USB (EdgeTX USB Joystick → Gamepad API). Acro с рейтами Betaflight, четыре мотора с микшером,
автоарм по газу, свободный полёт в комнате с препятствиями, черепаха, синтезированный звук
моторов. Раунда нет. Главный вопрос — хочется ли летать дальше после пяти минут с пультом.
Идея — [03_Ideas](../03_Ideas/tinywhoop_flight_playground_plan.md).

**Статус** (2026-11-17): текущий план — Playground ([PG01…PG14](../../TinyWhoopPlayground/Docs/01_Specs/playground_master_plan.md)); PG01 «Замеры форм» закрыт (`stage-pg01`, ревью Codex — два круга; коллайдер и правило каждого класса формы площадки измерены в Rapier: [правила форм](../../TinyWhoopPlayground/Docs/01_Specs/playground_layout.md)), PG02 «Формы в контракте» — кандидат `stage-pg02-rc2` (ревью Codex, круг 1: R1–R5 исправлены, в т. ч. невидимая оболочка купола; круг 2 — ожидается) (2026-11-18: формы в контракте уровня, ревизия по построенной коллизии, судьи и трассы знают формы; закрыт D-85 — защита камеры оставляла её внутри кольца шины); последний закрытый — PG01.

## Где что

- `C:\Projects\Games\TinyWhoopPlayground\CLAUDE.md` — слои, замеры, процесс и что это за игра; правила кода по
  областям (R3F, физика, звук, состояние) — `.claude/rules/*.md`, грузятся по путям (этап P2).
- `Docs/01_Specs/master_plan.md` — видение, решения с авторами, автоматы ввода и полёта,
  формулы (рейты, моторы, микшер), этапы 1–8, риски.
- `Docs/06_Reference/tinywhoop-rules.md` — правила только этой игры; первое, что там есть, —
  факты о пульте EdgeTX как USB-джойстике.
- `Docs/01_Specs/debt.md` — реестр долга: D-01…D-11 перенесены из Template (T-07, T-11…T-13,
  T-15…T-21).

## Что можно взять

- Харнесс, который находит тело **по метке с поколением** на `RigidBody.userData`, а не по
  форме: стейдж и «тело уже на новом спавне» читаются из движка одним способом
  (`src/components/droneWorld.ts`, `src/dev/E2EPhysicsProbe.tsx`).
- Покой как счёт шагов в чистом редьюсере и заморозка в покое (с этапа 3 — часть
  `src/game/flightCycle.ts`, до него `rest.ts`); проверка заморозки — строкой «покой записан, а
  тело не fixed», потому что дрейф позы её не видит.
- **Последовательность шага как редьюсер плюс порядок вызовов в модуле без React**
  (`src/game/flightCycle.ts`, `src/components/droneStep.ts`): порядок вопросов шага и порядок
  вызовов движка гоняются в Node на настоящем Rapier и стоят под 27 мутациями
  (`scripts/mutations/stage03.mjs`).
- **Сила в Rapier — `addForce` со сбросом на каждом шаге, не `applyImpulse`** — `droneWorld.ts`,
  `applyMotors` (урок про подшаги решателя).
- Харнесс, который **играет по шагам сам**: `src/dev/loopHold.ts` (`<Physics paused>`), `stepWorld`
  и `poseAtStep` в `E2EPhysicsProbe.tsx` — предложение в Inbox
  (`2026-10-02-tinywhoop-harness-step-scripted-scenarios`).
- Моторы, выведенные из геометрии (`src/game/motors.ts`): тяга из тяговооружённости и массы, моменты
  из положений моторов, знак реактивного момента из угла мотора, газ висения из вывода; лаг — точная
  экспонента, одинаковая на любом шаге.

- **Парный A/B цены эффекта** (этап 5): `scripts/ab.mjs` (порядок ABBA, медиана A − B с крайними парами) и режим `--ab` драйвера
  `scripts/shot.mjs` — `gpu:` пар и доля пикселей с «A против A»; выключатели эффектов через стор (`src/game/tuning.ts`, `fx`) и
  проверка по композеру, который рисует (`src/dev/fxWatch.ts`, `src/components/effectsChain.ts`).
- **Контакт маленького тела в Rapier** (этап 6): масса в коллайдере без столкновений, касаются безмассовые детали (`Drone.tsx`,
  `config/drone.ts` `DRONE_CONTACT`); удар — по импульсу решателя и скорости точки до шага (`droneWorld.ts`, `contactApproach`;
  `game/impact.ts`); тряска смещением проекции (`LensShake.tsx`); камера, не уходящая за стену (`LensGuard.tsx`); crash flip
  Betaflight 2025.12 с гашением (`game/turtle.ts`).
- Прибор **отставания камеры от тела движка** (этап 5): `src/dev/lagWatch.ts` — угол между камерой без крепления и телом в
  Rapier на каждой отрисовке, делённый на угловую скорость; видит интерполяцию `@react-three/rapier`.

- Ввод с RC-пульта или геймпада через Gamepad API (этап 2): правила — `src/game/input.ts`
  (оси → стики с вычетом центра и концами по сторонам, детектор назначения по корзинам,
  автомат ввода), мост раз в кадр через `addEffect` — `src/components/inputPoll.ts`, подменный
  пульт для харнесса — `src/dev/fakeGamepad.ts`, прибор частоты и возраста сэмпла —
  `src/dev/inputStats.ts`. «Потерян» — только пропал из `getGamepads()`: неподвижный пульт
  сэмплов не шлёт.

- **Процесс уровня** (L01–L09): порядок blockout → облёт → путь ассета → загрузка → образец → оформление → бюджет → приёмка,
  контракт уровня с выведенной ревизией, детерминированный экспорт Blender из конфига с паспортом —
  [level-workflow.md](../../TinyWhoopPlayground/Docs/06_Reference/level-workflow.md); что брать и при каком условии —
  [level-reuse-proposal.md](../../TinyWhoopPlayground/Docs/01_Specs/level-reuse-proposal.md). Проверено в одном проекте.

- **Уроки проекта** — файлы `04_Lessons/*-tinywhoop-*` (60 на 2026-11-16): Rapier для маленького тела, приборы и
  харнесс, Playwright, звук, бюджет кадра, процесс. Искать по меткам, как велит `Games/CLAUDE.md`; какой этап какой
  урок дал — в журнале проекта.

Будет кандидатом: непрерывный синтезированный тон в аудиодвижке (этап 7).

## Происхождение

Копия Template после этапа `harness-e` (2026-09-30), `/new-prototype`, 2026-10-01.

