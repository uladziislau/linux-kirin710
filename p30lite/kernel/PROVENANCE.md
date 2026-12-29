# Provenance слоя ядра

## Источники

| Что | Источник | Коммит / sha256 | Лицензия |
|---|---|---|---|
| Форк ядра Kirin 710 / Huawei MAR | `https://github.com/if-kurt/linux-kirin710.git` (ветка `main`, тег `daily-37`) | `e45520c5844ac29f0fe97c0af08bc52ceb84b9e4` | GPL-2.0 (как upstream Linux) |
| База форка | upstream Linux `v6.12.117` (объект в shallow-репо форка `3edfb92cd34f439b2e2878c3544a1683871d29ee`) | — | GPL-2.0 |
| `kernel/patches/0001..0009` | сгенерированы как дельта `v6.12.117 → e45520c5` (667 файлов: 622 A, 45 M; ~400 541 строк) | — | GPL-2.0 |
| Upstream v6.12.123 tarball | `stage0/cache/linux-6.12.123.tar.xz` (kernel.org) | `392e4f76ff9c70efabf4dc6d35ed340934b8b8c58e1c02fe8e19c53d842d37d5` | GPL-2.0 |
| Upstream v7.4 tarball | `stage0/cache/linux-7.4.tar.xz` (kernel.org) | `59e4a4492710120c2bbbb4308a230137d40e5c3addfda656ef443153f02c5db6` | GPL-2.0 |
| `kernel/patches-7.4/0001-kirin710-marie-on-linux-7.4.patch` | дельта `v7.4 → d61b1f1381ad` (порт кирпича форка на 7.4) | `3282410f82e51a099addab3b2a7cbd13bcc0f6acf0bf76ed33c8fdfe1a6abb44` | GPL-2.0 |

Состояние клона форка `stage0/src/linux-kirin710` на момент фиксации: remote `origin` =
`https://github.com/if-kurt/linux-kirin710.git`, ветка `main` (`origin/main`), HEAD
`e45520c5844ac29f0fe97c0af08bc52ceb84b9e4`, тег `daily-37`, клон shallow (1 коммит в истории
HEAD), рабочее дерево чистое, тегов `v6.12.*` в форке нет (база — upstream `v6.12.117`).
Патчи серии — только исходники (DTS, драйверы, block, README), бинарных/`GIT binary patch`
блобов и стоковых firmware нет.

Деревья в `stage0/src/`: `linux-kirin710` = форк `e45520c5`; `linux-6.12.123` = upstream
`v6.12.123` (`334ada6a3fc9`) + `patches/` (коммит `181939beadc8`); `linux-7.4` = upstream `v7.4`
(`8718f53d6fd4`) + `patches-7.4/` (коммит `d61b1f1381ad`). Tarball'ы скачаны с kernel.org
(`https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.12.123.tar.xz` и
`https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.4.tar.xz`).

## Проверка целостности/применимости (2026-12-28, MacBook Air, без загрузок)

- SHA256 tarball'ов подтверждены локально: `linux-6.12.123.tar.xz` = `392e4f76ff9c70efabf4dc6d35ed340934b8b8c58e1c02fe8e19c53d842d37d5`, `linux-7.4.tar.xz` = `59e4a4492710120c2bbbb4308a230137d40e5c3addfda656ef443153f02c5db6` (совпадает с таблицей выше).
- Локальные исходники присутствуют в `stage0/src/linux-6.12.123` и `stage0/src/linux-7.4` (gitignored). Новые исходники не скачивались.
- Починены битые git alternates в gitignored кэшах (старые Xeon-пути `/home/uladzislau/p30lite/...`): `stage0/src/linux-6.12.123/.git/objects/info/alternates` → `/Users/uladzislau/p30lite/stage0/src/linux-kirin710/.git/objects`, `stage0/src/linux-7.4/.git/objects/info/alternates` → `/Users/uladzislau/p30lite/stage0/src/linux-6.12.123/.git/objects`; оригиналы сохранены рядом как `*.bak-xeon-path`. `commit-graph` отсутствовал в обоих.
- Dry-run применимости (reverse-apply к уже пропатченным деревьям): все 9 патчей `modules/kernel/patches/0001..0009` проходят `git apply --check -R` в `stage0/src/linux-6.12.123` (rc=0 на каждый). Патч `modules/kernel/patches-7.4/0001-kirin710-marie-on-linux-7.4.patch` проходит `git apply --check -R` в `stage0/src/linux-7.4` (rc=0).
- Forward dry-run на чистых worktree базовых upstream-коммитов (после фикса alternates): `git worktree add --detach /tmp/p30l612-clean 334ada6a3fc92ac51444a592934f08291f4a045c` + `git apply --check` для всех 9 патчей 6.12 => rc=0 на каждый; `git worktree add --detach /tmp/p30l74-clean 8718f53d6fd4bc5f2e9aa127391c679aaf1dcf26` + `git apply --check` для патча 7.4 => rc=0. Временные worktree удалены.
- Привязка к версиям: `patches/` (0001..0009) — дельта `v6.12.117 -> e45520c5` (if-kurt/linux-kirin710), применена поверх upstream `v6.12.123` в дереве `linux-6.12.123` (HEAD `181939b`, base `334ada6a3fc9`). `patches-7.4/0001` — порт той же дельты на upstream `v7.4` (HEAD `d61b1f13`, base `8718f53d6fd4`). Патчи не взаимозаменяемы между 6.12 и 7.4.

Модифицированные производные файлы (патчи порта, DTS, драйверы) остаются под GPL-2.0; в заголовках
исходников форка авторские уведомления сохранены. Сопутствующая документация проекта — отдельно,
не является частью GPL-кода ядра.
