# Path of Exile 2 — базы предметов (JSON)

Списки надеваемых баз Path of Exile 2, извлечённые из установленного клиента игры (не из poe.ninja и не из PoB). Формат — JSON.

## Файлы

| Файл | Баз | Что внутри |
|---|---:|---|
| [`bases/bases-80.json`](bases/bases-80.json) | 61 | Базы с `DropLevel >= 80` (29 Runeforged, 2 Runemastered; включая новые классы щитов) |
| [`bases/bases-all.json`](bases/bases-all.json) | 1852 | Все надеваемые базы без фильтра `DropLevel` (523 Runeforged, 244 Runemastered; включая TrapTool и щиты TowerShield/Targe/CrestShield) |
| [`bases/bases-endgame-flasks.json`](bases/bases-endgame-flasks.json) | 93 | 61 endgame-база (80+) + 32 Life/Mana/Utility Flask |
| [`bases/bases-flasks-charms.json`](bases/bases-flasks-charms.json) | 32 | 9 Life + 10 Mana (включая `Anemic Flask`) + 13 Utility Flask |

## Таблица цен

- Простая HTML-таблица с сортировкой по колонкам и фильтрами по ilvl, классу, поиску и стоимости базы (min / p4 / медиана, диапазон, выбор валюты: chaos / divine / exalted): **https://gafgafgaf5612.github.io/poe2-bases/**
- Исходник таблицы: [`index.html`](index.html); компактные данные: [`prices/latest.json`](prices/latest.json).
- В таблице 509 баз: все базы, которыми пользуются ≥100 персонажей в poe.ninja (все классы, уровень 90–100), сверенные с клиентским `bases-all`; ilvl 79–83. Цены — скан trade2 по лотам в **chaos и exalted** (каждая валюта ищется отдельно, лоты пересчитываются в chaos по курсу и только потом сортируются, поэтому 1 ex встаёт раньше 1c), **только лоты, выставленные за последние 12 часов** (более старые отсеиваются); валюту отображения можно переключить (chaos/divine/exalted, пересчёт по курсу из отчёта).
- По умолчанию включён фильтр «≥ 10 лотов»; снимите галочку, чтобы увидеть все строки, включая тонкие рынки и базы без лотов.

## Моды для Transmute / Augment

- Какие натуральные моды на magic-предметах стоят денег и на каких базах: **https://gafgafgaf5612.github.io/poe2-bases/mods/**
- Исходник: [`mods/index.html`](mods/index.html); данные: [`mods/latest.json`](mods/latest.json) — строки «мод × база» (тир, уровень мода, p4/min в chaos, сколько лотов выставлено, пол по категории) и пары модов после аугмента.
- Цены — trade2, Magic, не corrupted, instant buyout, только лоты не старше 12 часов; chaos/exalted/divine искались отдельно и пересчитаны по курсу. p4 — 4-й самый дешёвый лот. Это цены выставления, не продаж; шансы модов в 1.0 не опубликованы.
- Меньше 8 выставленных лотов на базе — «тонкий рынок», по умолчанию скрыт.

## Источник и снимок

- Клиент: Path of Exile 2, `Bundles2/_.index.bin`, SHA-256 `54e351e41af084d7a425dd2566285ece5ff8f0ceed04c5207e1c4e489e69e59f` (размер 142 913 843 байта, mtime `2026-12-24T12:23:09.577Z`).
- Таблицы: `data/balance/baseitemtypes.datc64` — 5 957 строк × 365 байт, `data/balance/itemclasses.datc64` — 124 строки × 150 байт; схема upstream v7.
- В списки входят только надеваемые классы предметов; `[DNT]`/`[DNT-UNUSED]` исключены.
- `metadata` в каждом файле хранит `indexSha256`, `generatedAt`, `counts`, `tables` и параметры отбора.
- `DropLevel` — свойство базы (`dropLevel`, `dropLevels`, `minDropLevel`), а не item level конкретного предмета; цен в этих файлах нет.
- Имена баз не уникальны: у части имён есть несколько `variants` с разными `dropLevel`/`classIds`.

## Обновление

Файлы в `bases/` копируются из локального проекта `pricesbases` командой `node scripts/publish-bases.mjs` после пересборки списков из клиента.
