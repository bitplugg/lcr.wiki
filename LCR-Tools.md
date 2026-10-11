# LCR Tools

LCR ships a set of shell helpers in `/system/bin` (available from the recovery terminal, and from the **Advanced → LCR** menu).

| Script | Purpose |
|---|---|
| `lcr-banner.sh` | Prints the LCR ASCII banner |
| `lcr-tools.sh` | Menu / dispatcher for the other tools |
| `lcr-magisk.sh` | Installs Magisk (uses the bundled APK, `/sdcard`, or an argument) |
| `lcr-edl.sh` | Reboots to EDL (9008) mode |
| `lcr-backup-efs.sh` | Backs up the `efs` partition |
| `lcr-arb.sh` | Reports the Anti-Rollback (ARB) index |
| `lcr-devinfo.sh` | Shows device / partition info |
| `lcr-flash.sh` | Flashes an image to a partition |
| `lcr-kernel.sh` | Backs up / restores the kernel (`boot`/`recovery`) |
| `lcr-mountrw.sh` | Mounts partitions read-write |
| `lcr-partitions.sh` | Lists partitions and sizes |
| `lcr-selinux.sh` | Toggles SELinux enforcing/permissive |
| `lcr-verity.sh` | Disables/enables dm-verity |
| `lcr-wipe.sh` | Wipe helpers (cache, dalvik, data) |

## Usage

Boot into LCR, open **Advanced → Terminal**, then:

```sh
lcr-tools.sh
```

or run any script directly, e.g.:

```sh
lcr-magisk.sh
```

Magisk resolution order: explicit path argument → bundled `/system/etc/lcr/Magisk.apk` → `/sdcard`.
