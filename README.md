# BlueOS for POCO F3 (`alioth`)

Unofficial BlueOS 1.0 (Android 17 / LineageOS 24.0) OTA repository and release archive for **POCO F3 / Redmi K40 (`alioth`)**.

> **Attribution**
> This build is based on **BlueOS by m89wppy**: <https://github.com/m89wppy/BlueOS>  
> License and third-party notices are included in [NOTICE](NOTICE), [NOTICE.md](NOTICE.md), and [LICENSE](LICENSE).

## Highlights in this build
- **Base**: BlueOS 1.0 (`v1.0` pinned) on LineageOS 24.0 (`lineage-24.0`, Android 17)
- **Korean Localization (`ko`)**: Added `values-ko` translations across BlueOS Settings, SystemUI, Launcher3, ThemePicker, DeskClock, Etar, Glimpse, LineageParts, SetupWizard, Updater, WallpaperPicker2, and BlueOS overlays
- **LG U+ (`450/06`) CarrierConfig**: Enabled VoLTE, VT, Wi-Fi Calling, Enhanced 4G LTE toggle editability, and APN editing in `CarrierConfigOverlayCommon`
- **OTA Updates**: Configured `lineage.updater.uri` to point to this repository's `updates/alioth.json` and restored `init.lineage-updater.rc` (`/data/lineageos_updates`)
- **Signing**: Signed with private release keys (not test-keys; clean flash required when migrating from different signing keys)

## Source & Kernel
- BlueOS upstream: <https://github.com/m89wppy/BlueOS>
- Device trees:
  - <https://github.com/LineageOS/android_device_xiaomi_alioth>
  - <https://github.com/LineageOS/android_device_xiaomi_sm8250-common>
- Kernel source: <https://github.com/LineageOS/android_kernel_xiaomi_sm8250>
- Vendor blobs: <https://github.com/TheMuppets/proprietary_vendor_xiaomi_alioth> & <https://github.com/TheMuppets/proprietary_vendor_xiaomi_sm8250-common>

## Updating OTA metadata (`updates/alioth.json`)
```bash
python3 scripts/make-update-json.py <path/to/BlueOS-1.0-alioth-YYYYMMDD.zip> \
  https://github.com/6vtini/BlueOS-PocoF3-alioth/releases/download/<tag>/<zip-filename>
```
