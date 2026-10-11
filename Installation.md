# Installation

## Requirements

- Unlocked bootloader
- `adb` and `fastboot` (Android platform-tools)
- The LCR image: `recovery-LCR-lavender.img` from the [latest release](https://github.com/bitplugg/lcr/releases/latest)
- A copy of your stock `vbmeta.img` (recommended, for AVB)

## Steps

1. Reboot to the bootloader:

   ```sh
   adb reboot bootloader
   ```

2. Flash the recovery:

   ```sh
   fastboot flash recovery recovery-LCR-lavender.img
   ```

3. If your device enforces Android Verified Boot (AVB), disable verity/verification:

   ```sh
   fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
   ```

4. Boot straight into recovery:

   ```sh
   fastboot reboot recovery
   ```

## Notes

- Unlocking the bootloader wipes all user data.
- Some regions disable `fastboot boot`; flashing to the `recovery` partition is the supported path.
- Keep a backup of your `vbmeta`, `boot` and `recovery` partitions before flashing.

## Verify the download

```sh
sha256sum -c recovery-LCR-lavender.img.sha256
```
