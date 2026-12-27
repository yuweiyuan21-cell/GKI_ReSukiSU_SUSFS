# fuxi binder AK3 (5.15.167)

- Base: ACK android13-5.15-2024-11_r11 (5.15.167, bf0a81a7f319)
- Patches: android13-5.15 binder backport set (28 patches, 0004-0031)
- Build config: gki_defconfig, LTO=thin, BUILD_CONFIG=common/build.config.gki.aarch64
- Zip: fuxi-binder-5.15.167-ak3.zip (AnyKernel3 gki-2.0)

Flash in a custom recovery / Kernel Flashing app:
  1. Backup current boot partition.
  2. Flash the zip (AnyKernel3 installs into `boot`).
