# Device configuration for Samsung Galaxy Note5 (SM-N9208)

PixelOS 12.1 device tree for the Samsung Galaxy Note5 SM-N9208
(Taiwan dual-SIM variant, `nobleltezt`), adapted from the
LineageOS 19.1 `noblelte` tree (based on the SM-N920C).

> Work in progress. This tree is developed and tested on an
> SM-N9208. It is not an official PixelOS or LineageOS device tree.

## Device specifications

| Basic | Specification |
| --- | --- |
| SoC | Samsung Exynos 7420 |
| CPU | 4x2.1 GHz Cortex-A57 & 4x1.5 GHz Cortex-A53 |
| GPU | Mali-T760 MP8 |
| RAM | 4 GB |
| Storage | 32/64 GB |
| Display | 5.7" 1440x2560 Super AMOLED |
| Shipped Android version | 5.1.1 |

## Status

- Boots into PixelOS 12.1 on SM-N9208.
- Wi-Fi, Bluetooth, flashlight and screen brightness verified working.

## Building

Add this tree to a PixelOS 12.1 source checkout with a local manifest
(`.repo/local_manifests/noblelte.xml`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <remote name="iamkiwi0614" fetch="https://github.com/iamkiwi0614/" />
  <remote name="samsungexynos7420" fetch="https://github.com/samsungexynos7420/" />
  <project name="android_device_samsung_noblelte"
           path="device/samsung/noblelte"
           remote="iamkiwi0614"
           revision="pixelos-12.1" />
  <project name="android_device_samsung_universal7420-common"
           path="device/samsung/universal7420-common"
           remote="iamkiwi0614"
           revision="pixelos-12.1" />
  <project name="android_kernel_samsung_universal7420"
           path="kernel/samsung/universal7420"
           remote="samsungexynos7420"
           revision="lineage-19.1" />
  <project name="proprietary_vendor_samsung"
           path="vendor/samsung"
           remote="samsungexynos7420"
           revision="lineage-19.1" />
</manifest>
```

Then:

```bash
repo sync
source build/envsetup.sh
lunch pixelos_noblelte-userdebug
mka bacon
```

## Credits

- [samsungexynos7420](https://github.com/samsungexynos7420) — upstream
  LineageOS 19.1 device tree this is forked from.
- PixelOS and LineageOS contributors.
