# YAAP 17 for OnePlus Ace 6 (`ktm` / `PLQ110` / SM8750)

Unofficial **YAAP 17 (`seventeen`, Android 17 + GApps)** device bringup for **OnePlus Ace 6 (`ktm`)**, built on official LineageOS `lineage-24.0` / TheMuppets baselines with an inline **BakaSU + SuSFS + NoMount + Baseband Guard + NTSync + Droidspaces** kernel.

## Repositories

| Repository | Branch | Description |
| :--- | :--- | :--- |
| [`yaap_ktm_manifest`](https://github.com/yaap-ktm/yaap_ktm_manifest) | `seventeen` | Verified `ktm.xml` local manifest, `bakasu.config`, build & verification scripts |
| [`vendor_yaap`](https://github.com/yaap-ktm/vendor_yaap) | `seventeen` | De-LineageOS YAAP vendor config (AOSP Camera2, no `ro.modversion` / `org.lineageos.*` apps) |
| [`device_oneplus_ktm`](https://github.com/yaap-ktm/device_oneplus_ktm) | `seventeen` | OnePlus Ace 6 (`ktm`) device tree adapted for YAAP 17 |
| [`device_oneplus_sm8750-common`](https://github.com/yaap-ktm/device_oneplus_sm8750-common) | `seventeen` | SM8750 (`sun`) common device tree adapted for YAAP 17 |
| [`hardware_oplus`](https://github.com/yaap-ktm/hardware_oplus) | `seventeen` | OnePlus hardware HALs & SEPolicy adapted for YAAP 17 |
| [`kernel_oneplus_sm8750`](https://github.com/yaap-ktm/kernel_oneplus_sm8750) | `seventeen-bakasu` | Linux 6.6 SM8750 kernel pre-patched with BakaSU, SuSFS, BBG, Droidspaces, NTSync & NoMount |

## Quick Sync & Build

```bash
mkdir -p ~/yaap && cd ~/yaap
repo init -u https://github.com/yaap/manifest.git -b seventeen --git-lfs --depth=1
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/yaap-ktm/yaap_ktm_manifest/seventeen/ktm.xml \
  -o .repo/local_manifests/ktm.xml
repo sync -c --no-clone-bundle --no-tags -j$(nproc)

source build/envsetup.sh
export TARGET_BUILD_GAPPS=true
export KBUILD_BUILD_USER="build-user"
export KBUILD_BUILD_HOST="build-host"
lunch yaap_ktm-userdebug
m yaap -j$(nproc)
```
