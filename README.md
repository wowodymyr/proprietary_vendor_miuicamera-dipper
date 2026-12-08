# MiuiCamera for Xiaomi Mi 8 (dipper)

MiuiCamera 4.5 (from a HyperOS 1 dipper port) as a prebuilt for AOSP-based
Android 15 builds (PixelOS 15 / LineageOS 22.2 trees). It replaces Aperture.

## Usage

Clone to `vendor/miuicamera-dipper`, then in the device tree:

```make
# device.mk
$(call inherit-product, vendor/miuicamera-dipper/device.mk)

# BoardConfig.mk
include vendor/miuicamera-dipper/BoardConfig.mk
```

`system.prop` exposes the aux cameras and the SAT (wide + tele) logical
camera 3 to `com.android.camera`; without it the app only opens camera 0
and 2X is a crop. `ro.miui.notch=1` keeps its top bar below the notch.

SAT with tele also needs the vendor `com.qti.chi.override.so` manufacturer
check patched (`beq` -> `b` at 0x3fd68), see the dipper vendor tree.

## APK changes

`prebuilt/MiuiCamera.apk` is the stock APK with `classes2.dex` rebuilt from
the smali patches in `patches/` and the resources rebuilt with the icon
patch, re-signed with the AOSP test key (v2 + v3):

- `0001-Always-use-OIS-for-video.patch`: 1080p video used EIS, which crops
  but does not stabilize on this HAL.
- `0002-Use-the-classic-Google-Camera-launcher-icon.patch`: white adaptive
  icon with the classic Google Camera glyph (apply on an `apktool d -s`
  tree, so dex stays untouched).

To redo the dex part: `apktool d` the stock APK, apply the patches to the smali tree,
`apktool b`, copy only the changed `classes*.dex` into the stock APK (it
keeps compressed dex and uncompressed JNI libs), `zipalign -P 16 4` and
`apksigner sign`. For the icon: `apktool d -s` that APK, apply 0002,
`apktool b` (keeps resources.arsc and the JNI libs stored), `zipalign -P 16 4`,
`apksigner sign` with the test key.
