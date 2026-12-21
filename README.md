# gentoo-configs
Gentoo-configs for old HW (FX-6300 + RX 580 2048SP)

Оптимизированная конфигурация [Gentoo](https://www.gentoo.org/), собранная **полностью из исходников** под конкретное старое железо. Никаких бинарных пакетов (ни официального бинхоста, ни сторонних). Всё собирается локально с `-march=bdver2`.

## 🖥 Железо

| Компонент | Модель / Объём | Подробности |
| :--- | :--- | :--- |
| **Процессор** | AMD FX-6300 | Piledriver, 3 модуля / 6 ядер, `-march=bdver2` |
| **Видеокарта** | RX 580 2048SP | Polaris 20 (gfx803), драйвер `amdgpu` |
| **Оперативка** | 16 ГБ | DDR3-1333 CL12 |
| **Диск** | 512 ГБ | Китайский SATA2 SSD (DRAM-less), MBR |

## ⚡ Ключевые оптимизации

* **Флаги компиляции:** `-O2 -pipe -march=bdver2 -fno-semantic-interposition` для C/C++/Fortran и `-C target-cpu=bdver2` для Rust.
* **Инструкции CPU:** явно прописан полный набор `CPU_FLAGS_X86` под Piledriver, включая `aes`, `avx`, `f16c`, `bmi1`, `fma3`, `fma4`, `xop`, `sse4_2` и `sse4a`.
* **Параллельная сборка:** `MAKEOPTS="-j6 -l6"`, `NINJAOPTS="-j6 -l6"` и `EMERGE_DEFAULT_OPTS="--jobs=2 --load-average=6.5 --keep-going --with-bdeps=y"` — равномерно нагружают 6 потоков без перегруза системы.
* **Кэш и приоритеты:** включён `ccache` (лимит `30G`), сборка и кэш вынесены на отдельный scratch-раздел (`/dev/sda4`), а сам Portage запущен с пониженным приоритетом (`PORTAGE_NICENESS="3"` и `ionice -c 2 -n 7`), чтобы не мешать работе за ПК.
* **Сжатие и чистка:** сжатие пакетов/логов переведено на быстрый `zstd -3`, отключена установка документации и манов (`-doc -gtk-doc -man`, `INSTALL_MASK="/usr/share/gtk-doc"`).
* **Стек и USE-флаги:**
  * Графика: `X`, `wayland`, `opengl`, `vulkan`, `vaapi` (`VIDEO_CARDS="amdgpu radeonsi"`).
  * Звук: `pipewire` с поддержкой `pulseaudio`, `alsa` и `jack`.
  * Исключения: без `systemd` (используется `elogind`), без тяжёлых DE (`-gnome -kde -qt5`), без лишних сервисов (`-cups -scanner -modemmanager`).
  * Загрузчик: только `GRUB_PLATFORMS="pc"` под MBR/BIOS, без сборки EFI-модулей.
```[cite: 2]
