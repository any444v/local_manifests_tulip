# local_manifests: tulip, LineageOS 24.0

Local manifest for Xiaomi Redmi Note 6 Pro (tulip) on LineageOS 24.0 (Android 17).

| path | source | branch |
|---|---|---|
| device/xiaomi/tulip | any444v/device_xiaomi_tulip (fork of sundrams-playground) | lineage-24.0 (from a17) |
| device/xiaomi/bouquet-common | any444v/device_xiaomi_bouquet-common (fork of sundrams-playground) | lineage-24.0 (from a17) |
| vendor/xiaomi/tulip | sundrams-playground/vendor_xiaomi_tulip | a17 |
| vendor/xiaomi/bouquet-common | sundrams-playground/vendor_xiaomi_bouquet-common | a17 |
| kernel/xiaomi/sdm660 | any444v/android_kernel_xiaomi_sdm660_southwest-ng (4.19, fork of sundrams-playground) | lineage-24.0 (from san) |
| prebuilts/clang-kernel/host/linux-x86 | AOSP platform/prebuilts/clang/host/linux-x86 (kernel clang r639965) | main-kernel-2027 |
| hardware/xiaomi | LineageOS/android_hardware_xiaomi | lineage-24.0 |

Everything else (hardware/qcom-caf/sdm660, device/qcom/sepolicy-legacy-um,
vendor/qcom/opensource/usb, vibrator) is already in the LineageOS 24.0
manifest.

Changes in the forks on top of upstream a17:

- bouquet-common: super is built from `system vendor` only (5 GiB), no `cust`:
  on this phone `cust` is the postmarketOS partition.
- bouquet-common: kernel host tools use the host libc
  (`TARGET_KERNEL_LIBC_SYSROOT_USE := host`), otherwise dtc fails on hosts
  with libyaml headers.
- bouquet-common: the kernel is built with clang r639965 (clang 24) from
  `prebuilts/clang-kernel`.
- tulip: `halcyon_tulip` product renamed to `lineage_tulip`.
- kernel: unused-code warnings fixed (0 warnings with clang 24).
- libmeminfo (fork of AOSP `platform/system/memory/libmeminfo`): skip the
  missing gpu_mem BPF map. On the 4.19 kernel `gpuMem.bpf` does not load,
  and `BpfMapRO` aborted system_server, so the phone boot looped.
- bionic (fork of LineageOS `android_bionic`): arm64 syscall stubs branch to
  `__set_errno_internal` through an unconditional `b`. With `b.hs` (+-1 MiB)
  linker64 fails to link when built without LTO.

Working copies of the forks: `~/Projects/Android/tulip/repos/device_xiaomi_*`,
`~/Projects/Android/tulip/repos/android_kernel_xiaomi_sdm660`
(remote `origin` = any444v, `upstream` = sundrams-playground).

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
