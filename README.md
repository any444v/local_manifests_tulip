# local_manifests: tulip, LineageOS 24.0

Local manifest for Xiaomi Redmi Note 6 Pro (tulip) on LineageOS 24.0 (Android 17).

| path | source | branch |
|---|---|---|
| device/xiaomi/tulip | local fork of sundrams-playground/device_xiaomi_tulip | lineage-24.0 (from a17) |
| device/xiaomi/bouquet-common | local fork of sundrams-playground/device_xiaomi_bouquet-common | lineage-24.0 (from a17) |
| vendor/xiaomi/tulip | sundrams-playground/vendor_xiaomi_tulip | a17 |
| vendor/xiaomi/bouquet-common | sundrams-playground/vendor_xiaomi_bouquet-common | a17 |
| kernel/xiaomi/sdm660 | sundrams-playground/android_kernel_xiaomi_sdm660_southwest-ng (4.19) | san |
| hardware/xiaomi | LineageOS/android_hardware_xiaomi | lineage-24.0 |

Everything else (hardware/qcom-caf/sdm660, device/qcom/sepolicy-legacy-um,
vendor/qcom/opensource/usb, vibrator, clang r596125) is already in the
LineageOS 24.0 manifest.

Changes in the local forks on top of upstream a17:

- bouquet-common: super is built from `system vendor` only (5 GiB), no `cust`:
  on this phone `cust` is the postmarketOS partition.
- tulip: `halcyon_tulip` product renamed to `lineage_tulip`.

The forks live in `../device_xiaomi_*` and are fetched over `file://`.
After pushing them somewhere, change the `tulip-local` remote in `tulip.xml`.

## Use

```bash
cd ~/Projects/Android/lineage-24.0
mkdir -p .repo/local_manifests
cp ~/Projects/Android/tulip/repos/local_manifests/tulip.xml .repo/local_manifests/
repo sync -c -j8 --no-tags --no-clone-bundle
export USE_CCACHE=1 CCACHE_EXEC=/usr/bin/ccache
source build/envsetup.sh
breakfast tulip
m bacon
lpdump out/target/product/tulip/super_empty.img   # block devices: system, vendor only
```
