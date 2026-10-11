# FAQ / Troubleshooting

### The device reboots to system instead of recovery
Some ROMs restore the stock recovery on boot. After flashing LCR, boot directly into recovery with `fastboot reboot recovery` before booting Android.

### "Your device is corrupt" / red warning
Disable AVB:

```sh
fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
```

### Internal storage is unreadable / encrypted
**Planned.** Crypto/decryption is not enabled yet (see [Features](Features)). You can still use LCR to wipe or format `/data`, or flash in a decrypted state. FBE metadata decryption is on the roadmap.

### Magisk install fails from LCR Tools
Ensure the bundled APK exists at `/system/etc/lcr/Magisk.apk`, or pass a path:

```sh
lcr-magisk.sh /sdcard/Magisk.apk
```

### Restore stock
Flash a stock boot/recovery/vbmeta for your exact MIUI build via fastboot.

> Always keep backups of `boot`, `recovery`, `vbmeta` and `efs`.
