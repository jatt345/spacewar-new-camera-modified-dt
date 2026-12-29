# Spacewar New Camera Modified DT (WIP)

> **Work in progress — NOT LunarisOS-ready yet.** This tree still needs additional work and on-device ROM build testing before it can be used as a drop-in LunarisOS device tree.

Based on [crdroidandroid/android_device_nothing_Spacewar](https://github.com/crdroidandroid/android_device_nothing_Spacewar) (17.0 branch) with stock **Nothing OS V3.2 (Spacewar_V3.2-260618-1045)** camera parity fixes.

## Huge Thanks & Credits
- **Massive thanks to MySelly (`@myselly` / [MySelly's Stuffs](https://t.me/mysellyschat))** — this entire device tree, bringup, and all the hard hardware work belongs to MySelly and the crDroid/LineageOS contributors! All original SPDX/copyright headers and commit history are preserved.
- Thanks to **crDroid Android** and **The LineageOS Project** for the upstream Spacewar tree.
- Nothing Camera and stock Spacewar V3.2 firmware belong to **Nothing Technology Limited**.

## What Changed (branch `17.0`)
Cross-checked directly against extracted stock Nothing OS V3.2 (`system.img`, `system_ext.img`, `product.img`, `vendor.img`, `odm.img`):

1. **`properties/vendor.prop`** — Removed 7 camera overrides that are **not** present in stock Nothing OS V3.2:
   - `persist.vendor.camera.mfnr.enable=0`
   - `persist.vendor.camera.mfsr.enable=0`
   - `persist.vendor.camera.ai_sharpness=0`
   - `persist.vendor.camera.sharpness=0`
   - `persist.vendor.camera.edge_enhancement=0`
   - `persist.vendor.camera.llvd.enable=0`
   - `persist.vendor.camera.enableUBWC=0`
2. **`properties/system.prop`** — Matched stock Nothing OS V3.2:
   - Updated `ro.build.nothing.feature.base` → `0xe24800001004458438124a040106b4247b97ffL`
   - Updated `ro.build.nothing.feature.diff.device.Spacewar` → `0x82000000440000401aa4142ac041a032c34800L`
   - Added `ro.camerax.extensions.enabled=true`
   - Added `vendor.camera.aux.packagelist=org.codeaurora.snapcam,com.nothing.ois.cal,com.nothing.camera`
   - Added `persist.vendor.camera.privapp.list=org.codeaurora.snapcam,com.nothing.camera`
   - Kept `camera.disable_zsl_mode=true` (confirmed stock in V3.2 `android.hardware.camera.provider@2.4-service_64.rc`)
3. **`rootdir/etc/init.Spacewar.camera.rc`** — Restored stock `/dev/cpuset/camera-daemon` setup on `sys.boot_completed=1` (`cpus 0-7`, `mems 0`, `chown cameraserver:cameraserver`, `chmod 0660 .../tasks`).
4. **`device.mk`** — Copies `privapp-permissions-NTCamera.xml` and `NTCamera-google-permissions.xml` to `$(TARGET_COPY_OUT_SYSTEM)/etc/permissions/` (matching stock V3.2). *(Note: keep this on the same partition where `NTCamera.apk` is installed.)*

Upstream `sepolicy/vendor/file_contexts` already includes `same_process_hal_file:s0` labels for all 16 `libarcsoft_*.so`, `libcamxextension_night.so`, and `libcamxextension_algo.so`.


### Additional Parity Fixes (verified on Spacewar NOS 5.0 vendor/odm)
- **`properties/system.prop`**:
  - Set `media.settings.xml=/vendor//etc/media_profiles_vendor.xml` (double slash so Qualcomm `libmedia` loads Spacewar's vendor camcorder profiles instead of falling back to generic `media_profiles_V1_0.xml`, fixing 0.6x/Macro video and 4K recording).
  - Expanded `vendor.camera.aux.packagelist` to `org.codeaurora.snapcam,com.nothing.camera,com.nothing.ois.cal,com.tools.cit,com.tools.runin,com.snapchat.android`.
- **`configs/sysconfig/hiddenapi-whitelist-NTCamera.xml`** (installed by `device.mk` to `$(TARGET_COPY_OUT_SYSTEM)/etc/sysconfig/`):
  - Added `<hidden-api-whitelisted-app package="com.nothing.camera" />` so re-signed builds allow Night Mode / Super-Resolution reflection into hidden `CameraMetadataNative.{set,getMetadataPtr}`.
- **Device identity reminder**: Do not spoof `ro.product.model` (`A063`) or `ro.product.manufacturer` (`Nothing`) (or their `vendor` equivalents) — `libmorpho_MotionSensor` crashes (`SIGILL`) and ArcSoft Night Mode fails (`ARC_SN_Init -999` / `SIGSEGV`) otherwise.

### Additional Camera Cleanup & Efficiency Refinements (verified against stock NOS V3.2 & NOS 5.0 vendor/odm)
- **`configs/public.libraries.txt`**: Removed `com.qti.chi.override.so 64` and `camera.qcom.so 64` (they live in `vendor/lib64/hw/`, not `vendor/lib64/`, and are absent in both stock V3.2 and NOS 5.0 `vendor/etc/public.libraries.txt`).
- **`configs/public.libraries.system_ext.txt`**: Removed duplicate/wrong-partition `libarcsoft_mf_superresolution.so` (it lives in `vendor/lib64/` and is already exposed via `configs/public.libraries.txt`), and changed `libencoderjpeg_jni.so 64` → `libencoderjpeg_jni.so nopreload` (matching stock V3.2 and covering both 32-bit/64-bit).
- **`configs/media/media_profiles_vendor.xml`**: Synced exact stock V3.2 / NOS 5.0 file (`55,680` bytes), restoring the missing `heaacps` `AudioEncoderCap` (`128000` bps, `44100–48000` Hz, 2ch).
- **`rootdir/etc/init.Spacewar.camera.rc`**: Changed `task_profiles` from `MaxPerformance` → `HighPerformance` and added `setprop camera.disable_zsl_mode true` on `sys.boot_completed=1` (matching stock V3.2 & NOS 5.0 verbatim).
- **`properties/vendor.prop`**: Kept `persist.vendor.camera.aux.packagelist=*` and `persist.camera.aux.packagelist=*` for AOSP/LunarisOS compatibility (so GCam/Aperture/third-party camera apps keep auxiliary lens access alongside `com.nothing.camera`).

### Lunaris-AOSP (`16.2`) Compatibility Updates
Cross-checked against `Lunaris-AOSP/vendor_lineage` and `Lunaris-AOSP/frameworks_av` (`16.2` branch):
- **`device.mk`**: Changed `inherit-product` → `inherit-product-if-exists` for `vendor/bcr/bcr.mk` so it works cleanly with `Lunaris-AOSP`'s `WITH_BCR` flag.
- **`lineage_Spacewar.mk`**: Added `TARGET_ENABLE_FP_OVERRIDE := false` so `vendor/lineage/config/lunaris.mk` does not clobber Spacewar's `BuildFingerprint` with the generic `bluejay_beta` override (builders who want it can re-enable it).
- **`lineage.dependencies`**: Added Lunaris/Lineage `breakfast` dependency list pointing `vendor/bcr` to `Lunaris-AOSP/vendor_bcr` and Spacewar hardware/kernel/vendor trees to upstream.
- Verified `soong_config_set` camera hooks in `device.mk` (`camera.override_format_from_reserved`, `libcameraservice.ext_lib`, `camera.package_name`) match `Lunaris-AOSP/frameworks_av` (`16.2`) verbatim.
- Verified `ro.control_privapp_permissions=enforce` safety: `privapp-permissions-NTCamera.xml` and `hiddenapi-whitelist-NTCamera.xml` are installed to `system/etc/` alongside `NTCamera.apk`.

### In-Camera Glyph & Recording Light Support
- **`sepolicy/vendor/genfs_contexts`**: Added `u:object_r:sysfs_glyph_cam:s0` labels for `aw210xx_led/all_white_leds_br` (matching existing `video_leds_effect` and `rear_cam_leds_effect` labels already allowed in `sepolicy/private/ntcamera_glyph.te`).
- Paired with `com.nothing.spacewar.GlyphBridge` wired into `LedController` inside `NTCamera.apk` (recording light scene `1` → `video_leds_effect`; fill light / countdown timer scenes `2/3/4/5/7` → `all_white_leds_br`; `releaseAllSession()` → `allOff()`).

## Builder Instructions (Lunaris-AOSP `16.2`)

> **Important:** Do **not** commit proprietary APKs (`NTCamera.apk`) to public GitHub repos. Obtain the patched `NTCamera.apk` + `privapp-permissions-NTCamera.xml` privately from the maintainer's camera pack.

### 1. Sync Lunaris-AOSP
```bash
repo init -u https://github.com/Lunaris-AOSP/android -b 16.2 --git-lfs
repo sync -c --no-clone-bundle --no-tags -j$(nproc --all)
```

### 2. Clone this device tree
```bash
rm -rf device/nothing/Spacewar
git clone -b 17.0 https://github.com/jatt345/spacewar-new-camera-modified-dt device/nothing/Spacewar
```

### 3. Set up `vendor/nothing/camera`
- Start from `crdroidandroid/vendor_nothing_camera-Spacewar` (so `NTCamera-google-permissions.xml` is kept).
- Replace `proprietary/system/priv-app/NTCamera/NTCamera.apk` and `proprietary/system/etc/permissions/privapp-permissions-NTCamera.xml` (which includes `<hidden-api-whitelisted-app package="com.nothing.camera" />`) with the files from the maintainer's pack.
- Keep `NTCamera.apk` on the **`system`** partition so it matches `privapp-permissions-NTCamera.xml` and `hiddenapi-whitelist-NTCamera.xml`.
- In `Android.bp`: use `presigned: true`, `privileged: true`, `overrides: ["Aperture", "Camera2", "Snap"]`, `dex_preopt: { enabled: false }`, and `optional_uses_libs: ["libcdsprpc.so", "libOpenCL.so"]`.

### 4. Build
```bash
. build/envsetup.sh
breakfast Spacewar
mka bacon
```

> **Note if `checkpolicy` fails on Android 16.2:** `sepolicy/private/ntcamera_glyph.te` includes `platform_app_36` (from upstream `17.0`). If `mka` reports `unknown type platform_app_36`, change `{ priv_app platform_app platform_app_36 }` to `{ priv_app platform_app }`.

> **Note if building kernel on Android 16.2:** BoardConfig.mk sets `TARGET_KERNEL_CLANG_VERSION := r596125` (from upstream `17.0`). If that clang prebuilt isn't in `prebuilts/clang/host/linux-x86/`, switch it to the version shipped in your Lunaris-AOSP tree.

### 5. On-device test checklist
- [ ] Cold boot succeeds with `ro.control_privapp_permissions=enforce` (no privapp bootloop)
- [ ] `0.6x` / `1x` / `2x` lenses work in Photo & Video
- [ ] Portrait mode captures & saves cleanly
- [ ] Video `1080p ↔ 4K` and `30 ↔ 60 FPS` switches clear the viewfinder blur cleanly
- [ ] Night mode & Super-Resolution work without hidden-API or ArcSoft crashes
- [ ] In-camera recording light (`video_leds_effect`) & Glyph fill light / timer (`all_white_leds_br`) toggle cleanly
- [ ] Snapchat (`com.snapchat.android`), GCam, and Aperture still see auxiliary lenses
## Notes
- This repo contains **device tree source & commits only** (no prebuilt closed-source APKs committed).
- Verified safe against Android 16/17 privapp/Treble/manifest rules; needs a ROM build and on-device testing (`0.6x`/`1x`/`2x`, dual-cam Portrait, `4K30`, Slo-Mo, Time-Lapse).
