# Spacewar New Camera Modified DT (Lunaris-AOSP 16.2)

> **Audited for Lunaris-AOSP `16.2` (Android 16 QPR2).** Statically audited against `Lunaris-AOSP` `16.2` and AOSP 16 QPR2 standards; ready for ROM compilation and on-device verification.

Based on [crdroidandroid/android_device_nothing_Spacewar](https://github.com/crdroidandroid/android_device_nothing_Spacewar) (17.0 branch) with stock **Nothing OS V3.2 (Spacewar_V3.2-260618-1045)** camera parity fixes and Lunaris-AOSP `16.2` integration.

## Huge Thanks & Credits
- **Massive thanks to MySelly (`@myselly` / [MySelly's Stuffs](https://t.me/mysellyschat))** — this entire device tree, bringup, and all the hard hardware work belongs to MySelly and the crDroid/LineageOS contributors! All original SPDX/copyright headers and commit history are preserved.
- Thanks to **crDroid Android** and **The LineageOS Project** for the upstream Spacewar tree.
- Thanks to **Lunaris-AOSP** (`16.2`) for the target ROM base, Soong hooks, and system/overlay infrastructure.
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
- **`properties/vendor.prop`**: Kept `persist.vendor.camera.aux.packagelist=*` for AOSP/Lunaris-AOSP compatibility (so GCam/Aperture/third-party camera apps keep auxiliary lens access alongside `com.nothing.camera`).

### Lunaris-AOSP (`16.2`) Audit & Remediation Updates
Cross-checked against `Lunaris-AOSP` `16.2` (`vendor_lineage`, `system_sepolicy`, `device_lineage_sepolicy`, `frameworks_av`, `frameworks_native`, `frameworks_base`, `packages_apps_Settings`, `lineage-sdk`) and `LineageOS/android_device_qcom_sepolicy_vndr` (`lineage-23.2-legacy-um`):
- **`device.mk`**: Moved DT's `public.libraries.txt` and `thermal-engine.conf` `PRODUCT_COPY_FILES` overrides above `Spacewar-vendor.mk` (first-entry-wins precedence), removed redundant `vidhance_calibration` copy, added `a2dp_in_audio_policy_configuration.xml` for A2DP offload-disabled audio policy `<xi:include>`, removed broken blank-line continuation in `PRODUCT_COPY_FILES`, removed duplicate `vendor/bcr/bcr.mk` inherit (handled by `WITH_BCR := true`), removed duplicate `hiddenapi-whitelist-NTCamera.xml` (owned by `vendor/nothing/camera`), removed `init.power.silence.rc` copy, removed `surfaceflinger,frame_rate_category_min,120` (so 60/90/120 Hz scaling works), and added `camera,ext_lib` alongside `libcameraservice,ext_lib` for torch strength control.
- **`BoardConfig.mk`**: Removed non-existent `device/lineage/sepolicy/libion/sepolicy.mk` include.
- **`lineage_Spacewar.mk`**: Kept `TARGET_ENABLE_FP_OVERRIDE := false`, `WITH_BCR := true`, `TARGET_OPTIMIZED_DEXOPT := true`, and added `HBM_SUPPORTED := false` and `SURFACE_FLINGER_BOOST := true`.
- **`lineage.dependencies`**: Added explicit `"branch": "17.0"` to all 4 entries and removed redundant `vendor_bcr` (already in `snippets/lunaris.xml`); removed unused `crdroid.dependencies`.
- **`properties/*.prop`**: Deduplicated `ro.com.google.lens.oem_camera_package`, `persist.sys.strictmode.disable`, `ro.surface_flinger.supports_background_blur`, `ro.usb.uvc.enabled`, `drm.service.enabled`, `ro.surface_flinger.uclamp.min`, `dalvik.vm.dex2oat64.enabled`, and conflicting `dalvik.vm.dex2oat-{cpu-set,threads}`; moved `persist.vendor.camera.privapp.list` and `ro.bootloader.locked` to `vendor.prop`; removed dead `persist.camera.aux.packagelist` and `ro.surface_flinger.use_frame_rate_api`; added `ro.frp.pst=/dev/block/bootdevice/by-name/frp`.
- **`rootdir/`**: Removed `init.power.silence.rc`, removed redundant late-boot `setprop camera.disable_zsl_mode` from `init.Spacewar.camera.rc`, fixed `led:switch_2 brightness` token in `ueventd.qcom.rc`, and removed `led:torch_0`/`led:torch_1`/`led:switch_2` `chown`/`chmod` overrides from `init.Spacewar.rc` to preserve `ueventd.qcom.rc`'s `0660 cameraserver camera` permissions.
- **`sepolicy/` & `packages/apps/GameBar/sepolicy/`**: Added `sepolicy/private/compat/202404/202404.ignore.cil` for all 5 `sepolicy/public/` types (`glyph_app`, `sysfs_glyph`, `sysfs_glyph_cam`, `sysfs_powershare`, `system_fingerprint_prop`), added `ro.build.nothing.feature.` (`exported_system_prop`) in `sepolicy/private/property_contexts` for `NtFeaturesUtils`, cleaned up `sepolicy/vendor/cameraserver.te` (keeping only `sysfs_torch`), scoped `sepolicy/vendor/gamebar_app.te` to `gamebar_app` (`vendor_sysfs_devfreq`), removed redundant `dyntransition` and duplicate `proc_stat` rules from `packages/apps/GameBar/sepolicy/vendor/gamebar_app.te`, and removed invalid `/proc/stat` entry from `packages/apps/GameBar/sepolicy/vendor/file_contexts`.
- **`overlay/` & `overlay-lineage/`**: Added `config_show_smooth_display` in `Settings/res/values/config.xml`, added `config_enableBurnInProtection` and `config_screenBrightness{Backlight,Nits}` in `frameworks/base/core/res/res/values/config.xml`, fixed `wifi.controller.tx_levels` `<value>1</value>` syntax in `power_profile.xml`, and removed dead crDroid-only overlay keys across `Settings`, `SystemUI`, `core/res`, and `lineage-sdk`.

### In-Camera Glyph & Recording Light Support
- **`sepolicy/vendor/genfs_contexts`**: Added `u:object_r:sysfs_glyph_cam:s0` labels for `aw210xx_led/all_white_leds_br` (matching existing `video_leds_effect` and `rear_cam_leds_effect` labels already allowed in `sepolicy/private/ntcamera_glyph.te`).
- Paired with `com.nothing.spacewar.GlyphBridge` wired into `LedController` inside `NTCamera.apk` (recording light scene `1` → `video_leds_effect`; fill light / countdown timer scenes `2/3/4/5/7` → `all_white_leds_br`; `releaseAllSession()` → `allOff()`).

## Builder Instructions (Lunaris-AOSP `16.2`)

> **Important:** Lunaris-AOSP's `roomservice.py` prefixes `LineageOS/` to dependency repositories unless their paths are already declared in `.repo/local_manifests/`. Declare this device tree and all 5 Spacewar dependency repositories in a local manifest before syncing or running `breakfast`.

### 1. Initialize Lunaris-AOSP
```bash
repo init -u https://github.com/Lunaris-AOSP/android -b 16.2 --git-lfs
```

### 2. Add `.repo/local_manifests/spacewar.xml`
Create `.repo/local_manifests/spacewar.xml` to map `device/nothing/Spacewar` and all 5 dependency repositories to `remote="github"` on branch `revision="17.0"`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
    <project name="jatt345/spacewar-new-camera-modified-dt" path="device/nothing/Spacewar" remote="github" revision="17.0" />
    <project name="crdroidandroid/android_hardware_dolby" path="hardware/dolby" remote="github" revision="17.0" />
    <project name="crdroidandroid/android_hardware_nothing" path="hardware/nothing" remote="github" revision="17.0" />
    <project name="crdroidandroid/android_kernel_nothing_sm7325" path="kernel/nothing/sm7325" remote="github" revision="17.0" />
    <project name="crdroidandroid/proprietary_vendor_nothing_Spacewar" path="vendor/nothing/Spacewar" remote="github" revision="17.0" />
    <project name="jatt345/vendor_nothing_camera-Spacewar" path="vendor/nothing/camera" remote="github" revision="17.0" />
</manifest>
```

Then sync the full ROM tree:
```bash
repo sync -c --no-clone-bundle --no-tags -j$(nproc --all)
```

### 3. Fetch `NTCamera.apk` (`v46` release)
`vendor/nothing/camera` ([jatt345/vendor_nothing_camera-Spacewar](https://github.com/jatt345/vendor_nothing_camera-Spacewar)) already includes `Android.bp`, `nothing-camera.mk`, `privapp-permissions-NTCamera.xml`, `NTCamera-google-permissions.xml`, and `nothing-hiddenapi-package-allowlist.xml`. `. build/envsetup.sh` automatically runs `vendor/nothing/camera/vendorsetup.sh` to fetch and SHA-256 verify `NTCamera.apk` (`v46`) if missing. To update or re-verify manually:
```bash
bash vendor/nothing/camera/fetch_apk.sh
```

### 4. Build
```bash
. build/envsetup.sh
breakfast Spacewar
mka bacon
```

### 5. On-device test checklist
- [ ] Cold boot succeeds with `ro.control_privapp_permissions=enforce` (no privapp bootloop)
- [ ] `0.6x` / `1x` / `2x` lenses work in Photo & Video
- [ ] Portrait mode captures & saves cleanly
- [ ] Video & Time-Lapse `1080p ↔ 4K` and `30 ↔ 60 FPS` switches clear the viewfinder blur cleanly
- [ ] Smooth 1x ↔ 2x animated zoom works on viewfinder buttons without snapping
- [ ] Watermark toggle & both watermark styles (Border / Classic) save accurately
- [ ] Presets & Filters (e.g. B&W) apply to captured photos
- [ ] Motion Photo captures and plays cleanly
- [ ] Night mode & Super-Resolution work without hidden-API or ArcSoft crashes
- [ ] In-camera recording light (`video_leds_effect`) & Glyph fill light / timer (`all_white_leds_br`) toggle cleanly
- [ ] Snapchat (`com.snapchat.android`), GCam, and Aperture still see auxiliary lenses
## Notes
- This repo contains **device tree source & commits only** (no prebuilt closed-source APKs committed).
- Verified safe against Android 16/17 privapp/Treble/manifest rules; needs a ROM build and on-device testing (`0.6x`/`1x`/`2x`, dual-cam Portrait, `4K30`, Slo-Mo, Time-Lapse).
