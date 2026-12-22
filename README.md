# Huawei MateBook D 16 (`MCLF-X`) — OpenCore EFI

Working **OpenCore 1.0.8** EFI for **Huawei MateBook D 16 (`MCLF-X`)** running **macOS 26.7.1 Tahoe (Build `25G241`)** with triple-boot support (macOS / Windows / Linux).

> **Important:** `PlatformInfo -> Generic` SMBIOS values (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) have been sanitized with placeholders. Generate your own **`MacBookPro16,2`** SMBIOS using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) before booting.

## Hardware Specifications

| Component | Details |
|---|---|
| **Laptop** | Huawei MateBook D 16 (`MCLF-X`, Subsystem `19e5:3e73`) |
| **CPU** | Intel Core i5-12450H (Alder Lake-P, 4P+4E / 12 threads) |
| **iGPU** | Intel Iris Xe / UHD Graphics (Alder Lake-P) via `WhateverXe` |
| **Wi-Fi / Bluetooth** | Intel Wi-Fi 6 AX201 CNVi (`8086:51f0`) |
| **Audio** | Intel Alder Lake-P SST (`8086:51c8`) + Senary/Conexant SN6140 (`14F1:1F87`, `alc-layout-id=21`) |
| **Touchpad** | FocalTech `FTCS1000` (I2C HID) |
| **EC / WMI** | Huawei `HWMI` (`PNP0C14`) |

## What Works & What Doesn't

| Feature | Status | Notes |
|---|---|---|
| **Graphics (Metal)** | Working | `WhateverXe 0.9.0` + `WhateverXe-Graphics 0.4.6` (`AMFIAnchor`). Note: `mediaanalysisd` can trigger GPU hangs under heavy video/Metal analysis. |
| **Sleep / Wake** | Working | Modern Standby (XNU Deep Idle) via `SSDT-DEEPIDLE.aml` + `S0ixStandby 0.10.13` + `DeepIdleInputWake 1.1.1`. |
| **Wi-Fi & AirDrop** | Working (two-way) | `ForbiddenItlwm 0.7.0-beta.4` + `BTLEAdvFixup 0.9.13` (`-btleadv`). |
| **Bluetooth** | Working | `IntelBluetoothFirmware 2.5.3` + `BlueToolFixup 2.8.1`. |
| **Audio** | Working | `AppleALC 1.9.6` (`alc-layout-id=21`) + `SimpleHDA 1.0.0`. |
| **BootChime** | Not working | Disabled (`AudioDxe.efi` off) — SN6140 speaker amplifier path is silent in UEFI. |
| **Touchpad & Keyboard** | Working | `VoodooI2C 2.9.1` + `VoodooI2CHID` + `VoodooPS2Controller 2.3.8` + `SSDT-HWFN.aml`. |
| **Battery & WMI Controls** | Working | `ECEnabler 1.0.6` + `SMCBatteryManager` + `HuaweiWMI 1.0.0` (`Fn+P`, charge limits, Fn Lock, dual-fan RPM, 8 temp sensors). |
| **USB Mapping** | Working | `USBToolBox 1.2.0` + `UTBMap.kext`. |
| **Triple-Boot (Linux/Windows)** | Working | `OpenLinuxBoot.efi` + `ext4_x64.efi`, `CustomSMBIOSGuid = true`, `_OSI("Darwin")` guards on SSDTs. |

## ACPI (SSDTs)
- `SSDT-PLUG-ALT.aml` — XCPM CPU power management (`i5-12450H`, 12 threads `C000–C00B`)
- `SSDT-RTCAWAC.aml` — Disable AWAC, enable RTC
- `SSDT-EC-USBX.aml` — Fake EC and USB power properties
- `SSDT-XOSI.aml` — `_OSI` → `XOSI` patch
- `SSDT-TPDX.aml` — I2C0 touchpad bridge
- `SSDT-PNLF.aml` — Backlight control under `\_SB.PC00.GFX0`
- `SSDT-HWFN.aml` — Huawei EC Fn keys (`_Q0x` renames)
- `SSDT-DEEPIDLE.aml` — Enables XNU Deep Idle (`S0ixStandby`)

## Key Kexts
- Core: `Lilu 1.7.3`, `VirtualSMC 1.3.9`, `CpuTopologyRebuild 2.0.2`, `RestrictEvents 1.1.6`
- Graphics: `AMFIAnchor 0.1.2`, `AMFIAnchorInjector 1.0.0`, `WhateverXe 0.9.0`
- Power / Sleep: `ECEnabler 1.0.6`, `SMCBatteryManager`, `SMCProcessor`, `NVMeFix 1.1.3`, `S0ixStandby 0.10.13`, `DeepIdleInputWake 1.1.1`
- Wireless: `IntelBluetoothFirmware 2.5.3`, `BlueToolFixup 2.8.1`, `BTLEAdvFixup 0.9.13`, `ForbiddenItlwm 0.7.0-beta.4` *(rollback kexts `AirportItlwm.kext` & `IntelBTPatcher.kext` kept disabled on disk)*
- Audio / Input / USB / WMI: `AppleALC 1.9.6`, `SimpleHDA 1.0.0`, `VoodooPS2Controller 2.3.8`, `VoodooI2C 2.9.1`, `VoodooI2CHID`, `USBToolBox 1.2.0`, `UTBMap.kext`, `HuaweiWMI 1.0.0`

## Usage
1. Copy `EFI/` to your ESP partition.
2. Open `EFI/OC/config.plist` and replace `PlatformInfo -> Generic` placeholders (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) with values generated for **`MacBookPro16,2`**.
3. If using `WhateverXe`, install the matching **`WhateverXe-Graphics 0.4.6`** package inside macOS.
4. *(Optional)* Install [HuaweiControl](https://github.com/Miemdert/HuaweiWMI-macOS/releases) (and/or `huawei-ctl`) to use `HuaweiWMI.kext` controls (`Fn+P` performance mode, battery charge limits, Fn Lock, fan RPM & temperatures) from the menu bar or Terminal.

## Credits
- [Acidanthera](https://github.com/acidanthera) (OpenCorePkg, Lilu, VirtualSMC, AppleALC, RestrictEvents, NVMeFix)
- [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) & [WhateverXe-Graphics](https://github.com/b00t0x/WhateverXe-Graphics)
- [labrouss/S0ixStandby](https://github.com/labrouss/S0ixStandby) & `DeepIdleInputWake`
- `ForbiddenItlwm`, `BTLEAdvFixup`, `SimpleHDA`
- [OpenIntelWireless](https://github.com/OpenIntelWireless) (`IntelBluetoothFirmware`)
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) & [USBToolBox](https://github.com/USBToolBox/tool)
- [aymanbagabas/Huawei-WMI](https://github.com/aymanbagabas/Huawei-WMI) (protocol reference for `HuaweiWMI.kext`)
- [simplemusic-repo/Hackintosh---Matebook-D16-2024](https://github.com/simplemusic-repo/Hackintosh---Matebook-D16-2024/tree/main/EFI-Beispiel) (reference EFI for MateBook D 16 2024)
