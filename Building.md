# Building

LCR builds on top of the TWRP minimal manifest (`twrp-14.1`).

## CI

Every push to `main` runs the **Build LCR Recovery** workflow, which:

1. Syncs the TWRP minimal manifest
2. Copies the LCR device tree, theme and scripts
3. Applies the LCR theme and splash
4. Bundles the latest Magisk APK into the ramdisk
5. Builds `recoveryimage` and uploads the artifact

Tagging `v*` (or running the workflow with a `tag` input) publishes a GitHub Release.

## Local build

```sh
mkdir -p ~/android && cd ~/android
repo init --depth=1 -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git -b twrp-14.1
repo sync -c -j"$(nproc)" --no-clone-bundle --no-tags

mkdir -p device/xiaomi
cp -r /path/to/lcr/device/xiaomi/lavender device/xiaomi/lavender
cp -r /path/to/lcr/theme theme
cp -r /path/to/lcr/scripts scripts
python3 scripts/apply_theme.py bootable/recovery

source build/envsetup.sh
lunch twrp_lavender-ap2a-eng
mka recoveryimage
```

The image lands at `out/target/product/lavender/recovery.img`.

## Environment notes

- The lunch combo must be three-part: `<product>-<release>-<variant>` (here `twrp_lavender-ap2a-eng`).
- Low-memory hosts: build with `-j2` and `GOGC=20` to avoid OOM during soong bootstrap.
