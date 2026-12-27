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

Модифицированные производные файлы (патчи порта, DTS, драйверы) остаются под GPL-2.0; в заголовках
исходников форка авторские уведомления сохранены. Сопутствующая документация проекта — отдельно,
не является частью GPL-кода ядра.
