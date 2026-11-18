---
date: 2026-10-07
from: TinyWhoopPlayground, этап 4a
kind: code
status: open
---

# Риг камеры Template — держать камеру Canvas, а не текущую; прибор «какой камерой нарисован кадр» — в харнесс Template

**Почему.** Урок [2026-10-07-tinywhoop-camera-rig-hijacks-current-camera](../04_Lessons/2026-10-07-tinywhoop-camera-rig-hijacks-current-camera.md):
риг, ставящий `useThree((s) => s.camera)`, перехватил в TinyWhoop вторую камеру (FPV-линзу) и поставил её в позу вида
сбоку. В `Template/src/components/CameraRig.tsx` тот же приём (строка `const camera = useThree((s) => s.camera)`), и
каждый новый прототип наследует спящий дефект — он проснётся в день, когда прототип добавит вторую камеру.

**Что именно сделать.**
- `Template/src/components/CameraRig.tsx`: брать камеру один раз — `const camera = useRef(get().camera).current` (или
  своя `<perspectiveCamera>` с `set`/возвратом), метить её `userData.view`. Образец и юнит «риг не трогает камеру,
  ставшую камерой страницы после него» — `TinyWhoopPlayground/src/components/CameraRig.tsx`, `CameraRig.test.tsx`.
- По желанию — в харнесс Template: обёртка `gl.render`, которая запоминает камеру отрисовки корневой сцены, и проверка
  драйвера «кадр нарисован тем видом, что запрошен» (`TinyWhoopPlayground/src/dev/CameraProbe.tsx`, `cameraWatch.ts`,
  `cameraProblems` в `scripts/shot.mjs`). Попутно она меряет, сколько раз за кадр рисуется сцена: в TinyWhoop на тире
  `high` — трижды (пост-обработка), на `low` — раз.

**Чем рискуем, если не сделать.** Прототип, добавивший вторую камеру, получит правдоподобную картинку не тем глазом и
будет искать ошибку в новой камере; тесты и сборка этого не видят.

Применено в Nature, Б-2, коммиты `f16f916` (тег `stage-b2-rc`) и `de29b95`, 2026-11-18, исполнитель — Codex. Исправление
TinyWhoop (`useRef(get().camera).current`) не взято как есть: риг Nature получает свою `<PerspectiveCamera>` через
ref-callback, сам назначает её активной и метит `userData.view`, `OrbitControls` привязаны к ней явно. Сверх
предложения ревью нашло, что `makeDefault` у Drei при снятии безусловно возвращает старую камеру и сбросил бы вторую
камеру наследника. Риг теперь возвращает только свои объекты. Проверка — `src/components/CameraRig.test.tsx` (на старом
риге 5 из 10 красные), `npm run diff` четырёх видов — 0 пикселей. Прибор `CameraProbe` не взят: он понадобится вместе со
второй камерой. Template не тронут. Отчёт — `Nature/Docs/02_Journal/stage-b2-camera-rig.md`.
