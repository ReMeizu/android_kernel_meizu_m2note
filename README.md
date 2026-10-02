# Linux kernel for the Meizu M2 Note

Linux 3.18.19 for the Meizu M2 Note (M571, MediaTek MT6753), branch `lineage-16.0`.
MediaTek calls this platform `mt6735` in the source. It is the source of the kernel in the
[LineageOS 16 test build](https://github.com/ReMeizu/remeizu-releases/releases/tag/m2note-lineage-16.0-20261002)
of 2026-10-02.

The kernel builds, but this version has not been tested on a phone.

## Hardware

| Part | Driver |
| --- | --- |
| Display | NT35532 (Sharp, Panda) and NT35596 (AUO) panels |
| Touch | Goodix GT9xx (`MZ_GT9XX`) |
| Audio | MediaTek PCM and I2S |
| Modem | CCCI |

There is no eBPF, so this kernel cannot run Android 13.

## Building

Use the AOSP GCC 4.9 toolchain (`aarch64-linux-android-4.9`). The configuration is
`arch/arm64/configs/m2note_verified.config`, the device tree is
`arch/arm64/boot/dts/m2note.dts`.

```sh
mkdir -p out && cp arch/arm64/configs/m2note_verified.config out/.config
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-android- olddefconfig
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-android- drvgen
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-android- -j8 Image.gz-dtb
```

## License

GPL version 2, see [COPYING](COPYING). Original authorship and copyright
notices are kept. Firmware and vendor libraries are not included.
