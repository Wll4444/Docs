---
date: 2026-11-27
source: TinyWhoopPlayground, этап TE02 (`stage-te02`, коммит `2d2ecb0`)
tags: [tooling, testing]
applies: проекты на Vite с dev-плагинами, пишущими рабочие файлы под корнем проекта при `host: true`
status: new
---

# `server.fs.deny` в плагине Vite заменяет встроенный список запретов целиком

**Что было.** При закрытии файловой раздачи черновиков по LAN через хук `config()` плагина Vite 8 (`server.fs.deny`) обнаружилось, что `resolveServerOptions` (`mergeWithDefaultsRecursively`) **заменяет** массивы вместо слияния ([отчёт TE02](../../TinyWhoopPlayground/Docs/02_Journal/editor/stage-te02-track-save.md), находка 7). Возврат `server: { fs: { deny: ['**/drafts/**'] } }` без встроенных правил Vite стирает защиту по умолчанию для `.env`, `.env.*`, `*.{crt,pem,...}`, `.npmrc`, `.yarnrc.yml` и `**/.git/**`.

**Почему важно другим.** При включённом `server.host: true` плагин, который «добавляет» один путь в `server.fs.deny`, чтобы скрыть рабочие файлы от локальной сети, молча открывает по LAN `.env` и `.git`.

**Как применить.** В хуке `config(userConfig)` плагина брать `Array.isArray(userConfig?.server?.fs?.deny) ? userConfig.server.fs.deny : VITE_DEFAULT_FS_DENY` и дописывать свои шаблоны поверх него; в интеграционном тесте на живом Vite проверять `403` не только на закрываемых файлах (включая `?raw`, `?import` и `/@fs/`), но и на контрольном `/.env`.

## Подтверждения

- 2026-11-27, TinyWhoopPlayground, этап TE02 — проверено на живом Vite 8.2.2 (`server.config.server.fs.deny` содержит все 9 шаблонов, `/.env` и пути черновиков возвращают `403`, основная трасса — `200`).
