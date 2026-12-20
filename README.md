# Xiaomi Redmi Note 8 Android device tree

This historical fork of [notakbuzz/device_xiaomi_ginkgo](https://github.com/notakbuzz/device_xiaomi_ginkgo) records the Android build configuration for the Redmi Note 8, code name `ginkgo`, on branch `11.0`.

![The ginkgo product selects its board settings. The device manifest declares the default ISensors interface.](assets/portfolio-motion.svg)

## Trace the sensor declaration

1. [`AndroidProducts.mk`](AndroidProducts.mk) registers [`evolution_ginkgo.mk`](evolution_ginkgo.mk). The product file sets `PRODUCT_DEVICE` to `ginkgo` and inherits [`device.mk`](device.mk).
2. [`BoardConfig.mk`](BoardConfig.mk) includes shared settings from `trinket-common` and adds the device manifest to `DEVICE_MANIFEST_FILE`.
3. [`configs/hidl/manifest.xml`](configs/hidl/manifest.xml) declares version 1.0 of `android.hardware.sensors`. The `ISensors` interface uses the `default` instance over `hwbinder`.

The manifest describes how Android expects to reach the sensor service. A working driver and measurements on a phone would be needed to verify sensor behavior.

## Build requirements and licensing

**Can this tree produce a ROM by itself?** A complete build also needs the Android source tree and matching dependencies. [`evolution.dependencies`](evolution.dependencies) lists the shared device configuration, kernel, vendor trees, and other inputs. This fork provides no tested firmware image or flashing instructions.

Keep the copyright and license notices in each file. Several makefiles carry Apache 2.0 notices. Check the separate terms for any vendor components before redistribution.
