# Android device tree for Redmi ice (ice)

```
#
# Copyright (C) 2025 The Android Open Source Project
# Copyright (C) 2025 SebaUbuntu's TWRP device tree generator
#
# SPDX-License-Identifier: Apache-2.0
#
```

## TWRP build

This is an A/B, recovery-as-boot device. Build TWRP for Android 12.1 with:

```sh
lunch omni_ice-eng
mka recoveryimage
```

Flash the resulting `boot.img` to both active boot slots. OTA updates and stock
ROM writes to `boot` or the inactive slot can replace the recovery image.
