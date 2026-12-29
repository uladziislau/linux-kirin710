# kernel module

# Ядро p30lite (kirin710 / Huawei MAR-LX1M)

Слой ядра отделён от `stage0/`-сборки: здесь только патчи-дельты и provenance, всё воспроизводимо
поверх upstream-деревьев Linux. Прошивка не выполняется — только сборка и упаковка на хосте.

## Что лежит

- `patches/` — 9 патчей дельты `v6.12.117 → if-kurt/linux-kirin710 @ e45520c5` (контекст fork:
  `e45520c5844ac29f0fe97c0af08bc52ceb84b9e4`, `daily-37`): DTS marie, `drivers/misc/kk-hi1102-port`
  (14 МБ), kirin710-драйверы, MMC (DW K3/DW/QUIRK + eMMC write-gate), panfrost/GPU, DWC3 USB,
  clocksource/cpufreq/cpuidle/psci/mfd/watchdog, block/blkdev, README форка.
- `patches-7.4/0001-kirin710-marie-on-linux-7.4.patch` — единый патч порта этой же дельты на
  upstream `v7.4` (sha256 `3282410f82e51a099addab3b2a7cbd13bcc0f6acf0bf76ed33c8fdfe1a6abb44`).
- `PROVENANCE.md` — источники, коммиты, хеши tarball'ов, лицензия.

## Исходники и сборка (деревья в `stage0/src`, сборка в `stage0/build`)

| Дерево | Что это | Коммит |
|---|---|---|
| `stage0/src/linux-kirin710` | форк `if-kurt/linux-kirin710`, база v6.12.117 | `e45520c5844ac29f0fe97c0af08bc52ceb84b9e4` |
| `stage0/src/linux-6.12.123` | upstream v6.12.123 + `patches/` (3 конфликта сняты) | `181939beadc8` поверх `334ada6a3fc9` (v6.12.123) |
| `stage0/src/linux-7.4` | upstream v7.4 + `patches-7.4/` (конфликты сняты) | `d61b1f1381ad` поверх `8718f53d6fd4` (v7.4) |

Конфиг — минимальный headless (как в `stage0/build/linux-kirin710/.config`), лежит в каталоге
сборки (`O=...`): `CONFIG_LOCALVERSION` (`-kk-g0`, `-kk-g1`, `-kk-g2`),
`CONFIG_INITRAMFS_SOURCE="<корень-p30lite>/initramfs/initramfs.list"`,
`CONFIG_KK_EMMC_YAZMA=y`, `CONFIG_KK_DWMMC_NO_LOW_PWR=y`, `CONFIG_MMC_DW_K3=y`,
`CONFIG_KK_KIRIN710_CPUFREQ=y`, `CONFIG_ARM_SP805_WATCHDOG=y`, `CONFIG_SERIAL_AMBA_PL011=y`.
**`CONFIG_DRM is not set`** — panfrost/GPU и kirin710 DRM в этой конфигурации не компилируются
(патчи порта для них сняты, но сборкой не проверены; включать DRM отдельно).

Сборка (пример для 7.4; для 6.12.123 — те же команды с другими деревьями/каталогом):

```sh
cd <корень-p30lite>  # <mobile.oss>/devices/huawei/p30lite
stage0/bin/cross-ns make -C stage0/src/linux-7.4 O=$PWD/stage0/build/linux-7.4 ARCH=arm64 -j12 Image
stage0/bin/cross-ns make -C stage0/src/linux-7.4 O=$PWD/stage0/build/linux-7.4 ARCH=arm64 -j12 \
    hisilicon/kirin710-huawei-marie-birlesik.dtb
platform/marie/boot/pack-kernel-partition.sh \
    stage0/build/linux-7.4/arch/arm64/boot/Image \
    stage0/build/linux-7.4/arch/arm64/boot/dts/hisilicon/kirin710-huawei-marie-birlesik.dtb \
    stage0/stock/kernel-9.1-header-normalized.img \
    stage0/out/kk-7.4-kk-g2.img
python3 stage0/p30ctl.py --image stage0/out/kk-7.4-kk-g2.img inspect
```

Бут-образ: 25 165 824 Б, `ANDROID!` v1, payload gzip (`shim` + встроенный DTB с bootargs из
`platform/marie/boot/kernel-cmdline.conf` + arm64 `Image`), адреса 0x80000/0x7c00000/0xf00000/0x7a00000.

## Собранные образы (хост; НЕ прошивались)

| Образ | Ядро | Размер | sha256 |
|---|---|---|---|
| `stage0/out/kk-6.12.123-kk-g1.img` | 6.12.123 `-kk-g1` | 25 165 824 | `bbe4b6e632e79437e33241e23c8f640d3e652749225c84db7b824a15b6de1937` |
| `stage0/out/kk-7.4-kk-g2.img` | 7.4.0 `-kk-g2` | 25 165 824 | `e2f0b3b70202fad94151e177fdce03ddae6d2b0990a1e138a5a6ee62d0deffd6` |

Оба прошли `p30ctl.py inspect` (OK) и проверку распаковкой payload: ARM64 Image + DTB + bootargs.
Для 7.4: `Linux version 7.4.0-kk-g2+`, Image 19 091 464 Б, DTB 16 148 Б, встроенный initramfs
`usr/initramfs_data.cpio` 18 270 720 Б.

## Что изменено при порте на v7.4 (конфликты)

- panfrost: `pfdev->dev` → `pfdev->base.dev`; `panfrost_reset(pfdev, true)`;
  `drm_sched_start(sched, 0)`; enum `drm_gpu_sched_stat` без `NOMINAL` (`RESET`/`NO_HANG`);
  `scheduled_jobs` удалён из `struct panfrost_device`; переименования `panfrost_jm_*`.
- MMC: DW MMC 7.4 перешёл на hrtimer `wd_timer` (наш таймер-latency-хунк перенесён на него);
  `DW_MMC_CARD_NO_LOW_PWR` теперь в `host->flags`, `mmc_of_parse()` в `dw_mci_init_host` без
  `slot` — helper `kk_dwmmc_no_low_pwr(host, ret)` упрощён; DW K3 — `k3_priv *priv = host->priv`
  в `dw_mci_hs_set_timing`, `execute_tuning(host, opcode)`, `kk_k3_sdio_tuning(host, opcode)`;
  `sdhci-of-dwcmshc`: наш Kirin710-блок вынесен после `dwcmshc_hpe_set_clock` (upstream-строка
  `clk |= (1 << SDHCI_DIVIDER_SHIFT)` сохранена).
- `block/ioctl.c`: `kk_bdev_yaz_kapi(bdev, bic->start, bic->len, …)` (в 7.4 функция работает с
  `bic->start/len`); `block/fops.c`/`blkdev.h` — конфликты сняты (пределы очередей/прототипы);
  `block/core.h`, `blk_mode_t` — учтены новые сигнатуры.
- `cpufreq`: символ `cpufreq_generic_attr` в 7.4 удалён — строка `.attr` убрана из
  `kk_cpufreq_driver`; остальные конфликты (clocksource sp804, mfd, watchdog sp805, psci,
  dt_idle_states, dwc3, mmc core, Kconfig/Makefile) сведены вручную.

## Проверка применимости (MacBook Air, 2026-12-28)

Исходники уже присутствуют локально (`stage0/src/linux-6.12.123`, `stage0/src/linux-7.4`, gitignored); новых скачиваний не было. Reverse dry-run (`git apply --check -R`) подтвердил, что:

- `patches/0001-arch-arm64-dts-kirin710-marie.patch` .. `0009-README-fork.patch` применены к `stage0/src/linux-6.12.123` (base upstream `v6.12.123`, `334ada6a3fc9`).
- `patches-7.4/0001-kirin710-marie-on-linux-7.4.patch` применён к `stage0/src/linux-7.4` (base upstream `v7.4`, `8718f53d6fd4`).

Серии не смешивать: 0001..0009 — для 6.12.123 (дельта 6.12.117→kirin710 fork), 7.4/0001 — отдельный порт на 7.4.

## Следующие шаги

- Проверить сборку с включённым `CONFIG_DRM`/panfrost (код портирован, но не компилировался).
- Выбор версии ядра (6.12.123 LTS-ветка vs 7.4) — за владельцем/координатором; образы лежат
  в `stage0/out/`, прошивка только после согласования через item #52 и при `FB LockState: UNLOCKED`.
