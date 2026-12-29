# android_vendor_huawei_anne

Proprietary vendor blobs for the Huawei P20 Lite (codename `anne`), extracted from the stock EMUI 9.1 firmware family.

## LineageOS 23.2 / Android 16

This repository intentionally preserves the original Huawei vendor binaries. It is not an Android 16 framework implementation, and the proprietary files must not be relabelled as Android 16-native.

Blob compatibility fixups live in `device/huawei/anne/extract-files.py` and are applied by the LineageOS Python extract utilities. Generated files such as `Android.bp` and `anne-vendor.mk` should be regenerated from the extraction scripts rather than edited by hand.

To refresh the device and common vendor trees from a connected stock device or a matching firmware dump, run the device extraction script from the Android source root's device tree:

```bash
cd device/huawei/anne
python3 extract-files.py
```

The extraction script also invokes the Hi6250 common extraction flow.
