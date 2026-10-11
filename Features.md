# Features

LCR keeps the full TWRP feature set and adds its own branding and tooling.

## Branding

- LCR splash screen and boot logo
- Custom theme (dark, accent `#A97BFF`) tuned for the 1080×2340 panel
- Terminal ASCII banner on shell start

## Recovery

- TWRP `twrp-14.1` base
- NTFS-3G, Python, resetprop, fastbootd, toolbox
- AVB disabled at build time

## Crypto / decryption (planned)

- Qualcomm decrypt services (`qseecomd`, `keymaster@4.0`, `gatekeeper@1.0`) are staged in `init.recovery`
- FBE metadata decryption, fscrypt policy 2

> **Status: planned.** Crypto is currently disabled in the build because TWRP `android-14.1` `libtar` still targets a legacy `libfscrypt` API that `system/vold` no longer provides. Decrypting `/data` is not available yet.

## Extras

- **Magisk bundled** in the ramdisk at `/system/etc/lcr/Magisk.apk`
- **LCR Tools** — see [LCR-Tools](LCR-Tools)

## Devices

| Model | Codename |
|---|---|
| Redmi Note 7 | `lavender` |
| Redmi Note 7S | `lavenderin` |
