# Path of Exile 2 — базы предметов (JSON)

Списки надеваемых баз Path of Exile 2, извлечённые из установленного клиента игры (не из poe.ninja и не из PoB). Формат — JSON.

## Файлы

| Файл | Баз | Что внутри |
|---|---:|---|
| [`bases/bases-80.json`](bases/bases-80.json) | 55 | Базы с `DropLevel >= 80` (26 Runeforged, 2 Runemastered) |
| [`bases/bases-all.json`](bases/bases-all.json) | 1684 | Все надеваемые базы без фильтра `DropLevel` (467 Runeforged, 223 Runemastered) |
| [`bases/bases-endgame-flasks.json`](bases/bases-endgame-flasks.json) | 87 | 55 endgame-баз (80+) + 32 Life/Mana/Utility Flask |
| [`bases/bases-flasks-charms.json`](bases/bases-flasks-charms.json) | 32 | 9 Life + 10 Mana (включая `Anemic Flask`) + 13 Utility Flask |

## Таблица цен

- Простая HTML-таблица с сортировкой по колонкам и фильтрами по ilvl, классу, поиску и стоимости базы (min / p4 / медиана, диапазон, выбор валюты: chaos / divine / exalted): **https://gafgafgaf5612.github.io/poe2-bases/**
- Исходник таблицы: [`index.html`](index.html); компактные данные: [`prices/latest.json`](prices/latest.json).
- По умолчанию включён фильтр «≥ 10 лотов» (толстый рынок); снимите галочку, чтобы увидеть все строки, включая тонкие рынки и базы без лотов.
- Данные цен: скан trade2 `Conquerors of Wraeclast`, лига/курс из `prices/latest.json`; ilvl 79–83 по одиночным уровням. В таблице 56 баз (55 endgame + `Greatsword`); DropLevel как фильтр не используется — только item level.

## Источник и снимок

- Клиент: Path of Exile 2, `Bundles2/_.index.bin`, SHA-256 `54e351e41af084d7a425dd2566285ece5ff8f0ceed04c5207e1c4e489e69e59f` (размер 142 913 843 байта, mtime `2026-12-24T12:23:09.577Z`).
- Таблицы: `data/balance/baseitemtypes.datc64` — 5 957 строк × 365 байт, `data/balance/itemclasses.datc64` — 124 строки × 150 байт; схема upstream v7.
- В списки входят только надеваемые классы предметов; `[DNT]`/`[DNT-UNUSED]` исключены.
- `metadata` в каждом файле хранит `indexSha256`, `generatedAt`, `counts`, `tables` и параметры отбора.
- `DropLevel` — свойство базы (`dropLevel`, `dropLevels`, `minDropLevel`), а не item level конкретного предмета; цен в этих файлах нет.
- Имена баз не уникальны: у части имён есть несколько `variants` с разными `dropLevel`/`classIds`.

## Обновление

Файлы в `bases/` копируются из локального проекта `pricesbases` командой `node scripts/publish-bases.mjs` после пересборки списков из клиента.
