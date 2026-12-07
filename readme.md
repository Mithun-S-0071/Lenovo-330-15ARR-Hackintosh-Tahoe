# Lenovo IdeaPad 330-15ARR macOS Tahoe Hackintosh EFI

An open-source OpenCore EFI configuration for running macOS Tahoe on the AMD Ryzen-powered Lenovo IdeaPad 330-15ARR.

This EFI is based on testing with the Ryzen 5 2500U variant. It is intended as a starting point for this laptop model. Other hardware configurations may require adjustments.

> **DISCLAIMER:** This EFI is provided for educational purposes and is used entirely at your own risk. I am not responsible for bricked devices, data loss, OS corruption, failed installations or hardware damage. Be especially careful when using Smokeless_UMAF or modifying hidden BIOS settings. Always back up your data and original EFI before proceeding.

---

## Hardware Specifications

| Component | Specification | Status | Driver / Configuration |
| :--- | :--- | :--- | :--- |
| **Laptop** | Lenovo IdeaPad 330-15ARR | Tested | AMD Ryzen variant |
| **CPU** | AMD Ryzen 5 2500U (Raven Ridge) | Working in testing | AMD Vanilla kernel patches |
| **GPU** | AMD Radeon Vega 8 | Tested | NootedRed.kext |
| **RAM** | 20GB DDR4 | Detected | UMA framebuffer configuration |
| **Audio** | Realtek ALC230 (DEV_0230) | Working (including wired headphone detection) | AppleALC.kext + SimpleHDA.kext (`alcid=13`) |
| **Keyboard** | Lenovo PS/2 Keyboard | Working | VoodooPS2Controller.kext |
| **Touchpad** | ELAN061E | Working (with gestures) | VoodooI2C.kext + VoodooI2CELAN.kext |
| **Ethernet** | Realtek RTL8111-family controller | Configuration included | RealtekRTL8111.kext |
| **Wi-Fi** | MediaTek MT7902 (upgraded) | Working partially | `WTLWireless.kext` + `WTLWirelessNative.kext` |
| **Bluetooth** | MediaTek MT7902 Bluetooth | Working | `SimpleMtkBtFw.kext` + `SimpleMtkBtPatcher.kext` + `BlueToolFixup.kext` |

---


## Step 1: BIOS Modifications

AMD APUs may require specific UMA framebuffer settings for integrated graphics compatibility.

Some settings may be hidden in the Lenovo BIOS. Smokeless_UMAF can expose additional firmware options, but modifying them carries risks.

Possible configuration path:

`Device Manager → AMD CBS → NBIO Common Options → GFX Configuration`

Depending on your firmware, relevant options may include:

- IGPU Configuration
- UMA Frame Buffer Size

Do not blindly copy settings from another laptop. Record your original values before making changes.

### Smokeless_UMAF precautions

- Be careful when modifying hidden firmware settings.
- Do not change unrelated settings.
- Understand the purpose of a setting before modifying it.
- Keep a recovery plan available.

Incorrect firmware settings can prevent the laptop from booting and may require firmware recovery or professional repair.

---

## Step 2: Preparing the Bootable USB

1. Prepare a compatible macOS Tahoe installer.
2. Prepare a suitable USB drive.
3. Mount its EFI partition.
4. Copy the EFI folder from this repository into the EFI partition.
5. Verify that the OpenCore configuration and required kexts are present.
6. Boot using the laptop's UEFI boot menu.

For an online Recovery installation, an internet connection is required to download macOS installation files.

Keep a separate backup of your original EFI so you can return to your existing operating system if the test EFI fails.

**Important:** Identify the target installation drive carefully. Do not erase or repartition your existing Windows SSD if you intend to install macOS on a separate drive.

---

## Step 3: Keyboard and Touchpad Configuration

### Keyboard

The built-in Lenovo keyboard uses:

`VoodooPS2Controller.kext`  

### ELAN061E Touchpad

The laptop has an ELAN061E I2C touchpad.

Using a synchronized `VoodooI2C.kext` + `VoodooI2CELAN.kext` (`2026-12-05` build) with `-vi2c-force-polling` enables full pointer movement, clicking, and macOS multitouch gestures.

> **Note:** Mixing an older `VoodooI2CELAN.kext` (`2025-11-26` or earlier) with a newer `VoodooI2C.kext` (`2026-11-09`+) causes a `VoodooI2CMultitouchEvent` ABI mismatch and an immediate kernel panic/freeze on touch. Always keep `VoodooI2C.kext` and `VoodooI2CELAN.kext` from the same build.

Other IdeaPad 330 variants may use different touchpad hardware and require different configurations.

---

## Step 4: Wi-Fi Configuration (`MT7902` Included)

**This EFI includes my MediaTek `MT7902` Wi-Fi configuration (`WTLWireless.kext` + `WTLWirelessNative.kext`), which is currently working partially.**

For details on the Wi-Fi kext, see [MediaTek-MT7902-for-Tahoe](https://github.com/Mithun-S-0071/MediaTek-MT7902-for-Tahoe.git).

If your IdeaPad 330-15ARR has a different wireless card (such as the original Realtek `RTL8821CE`), remove `WTLWireless.kext` / `WTLWirelessNative.kext` and the `mtk*` boot-args, then install a compatible macOS driver for your exact PCI Vendor/Device ID:

### Original Realtek RTL8821CE

For users still using the original Realtek RTL8821CE PCIe wireless card, one project to investigate is:

[RTL8821CE-macOS](https://github.com/iamanujpathak/RTL8821CE-macOS)

Check its latest releases, supported macOS versions and installation requirements before using it.

### Checking your wireless card on Windows

However, users may have upgraded to completely different wireless cards. Therefore, this EFI does not include a wireless driver for any particular card.

Before installing a driver:

1. Open Device Manager in Windows.
2. Locate your wireless adapter.
3. Open **Properties → Details → Hardware Ids**.
4. Identify the PCI Vendor ID and Device ID.
5. Find a macOS driver that explicitly supports your wireless hardware and macOS version.

Do not assume that a driver for one wireless chipset will work with another.

---

## Step 5: Bluetooth — Separate Driver Requirement

**Bluetooth and Wi-Fi are separate hardware functions and require separate driver configurations.**

This EFI includes `SimpleMtkBtFw.kext`, `SimpleMtkBtPatcher.kext`, and `BlueToolFixup.kext` for the `MT7902` Bluetooth controller.

If you use a different wireless combo card:

1. Identify their Bluetooth hardware separately.
2. Check its USB hardware ID in Windows Device Manager.
3. Find a compatible Bluetooth driver for that particular device.
4. Follow the driver's installation and OpenCore configuration instructions.

Different wireless cards can expose different Bluetooth hardware IDs, even when installed in the same laptop model.

Configure Wi-Fi and Bluetooth independently according to the actual hardware installed in your laptop.

---

## Step 6: Post-Installation Verification

After successfully installing macOS Tahoe and booting from the target drive, verify the following components individually:

- CPU detection and stability
- Vega 8 graphics acceleration
- Audio output and microphone
- Built-in keyboard
- Touchpad movement and clicking
- USB ports and USB mapping
- Battery detection
- Sleep and wake functionality
- Ethernet connectivity
- Wi-Fi and Bluetooth after installing compatible drivers

Do not assume that a component is fully functional simply because its kext is present in the EFI.

Some hardware may require additional configuration after installation.

---

## Key Limitations and Notes

- This EFI targets the Lenovo IdeaPad 330-15ARR with AMD Ryzen 5 2500U.
- Compatibility with other IdeaPad 330 variants is not guaranteed.
- `MT7902` Wi-Fi (`WTLWireless.kext` + `WTLWirelessNative.kext`) and Bluetooth (`SimpleMtkBtFw.kext` + `SimpleMtkBtPatcher.kext` + `BlueToolFixup.kext`) are included; remove and replace them if your laptop uses a different wireless card.
- Verbose boot (`-v`) is disabled so macOS boots with the Apple logo and progress bar animation (`1366x768`, `UIScale = 1`).
- `VoodooI2CELAN.kext` requires matching build ABI with `VoodooI2C.kext` (`2026-12-05` build included) and `-vi2c-force-polling` for full touchpad gestures without freezing.
- Built-in audio (`Realtek ALC230`) uses `SimpleHDA.kext` + `AppleALC.kext` with `alcid=13`, `built-in` `<00>` on `PciRoot(0x0)/Pci(0x8,0x1)/Pci(0x0,0x6)`, and `class-code` `<00800400>` on `PciRoot(0x0)/Pci(0x8,0x1)/Pci(0x0,0x1)` so Lilu/AppleALC routes `AppleHDAController` patches to the analog controller (`1022:15E3`).
- USB mapping is specific to the tested laptop and may require modification on other systems.
- ACPI tables, device properties, SMBIOS configuration and kernel patches may require adjustments for different hardware.

---

## Tested

- Hardware acceleration - Working
- Runs without Reduced Transparency
- USB 3.1 support
- Touchpad with all working gestures
- Video playback up to 4K60 (except AV1)
- Battery backup similar to Windows 11
- Metal UI works smoothly
- Built-in speakers work
- Headphone detection works
- Ethernet works (1 Gbps)
- Screen refresh rate 48Hz and 60Hz
- Charging detection
- Colors are punchier and more vibrant than Windows
- Media buttons (Pause, Next, Previous) work perfectly

## Known Issues

- Electron apps and some browsers don't work with hardware acceleration, causing screen artifacts (need to run on software rendering)
- Apple account cannot be signed in unless you have an officially supported Wi-Fi card (such as Intel Wi-Fi cards)
- Minor UI lags sometimes
- Conservation mode cannot be enabled on Tahoe (requires Windows)
- Touchpad disabling (`Fn + F6`) doesn't work
- `Fn + F9` screen lock doesn't work

> **Note:** This EFI contains my `MT7902` Wi-Fi configuration (currently working partially). If you want to know more about my Wi-Fi kext, check out [MediaTek-MT7902-for-Tahoe](https://github.com/Mithun-S-0071/MediaTek-MT7902-for-Tahoe.git). If your laptop has a different Wi-Fi card, remove this configuration and set up the driver for the card that came with your laptop.

---

## Screenshots

### Desktop & Lockscreen
**Desktop**
![Desktop](screenshots/desktop.png)

**Lockscreen**
![Lockscreen](screenshots/lockscreen.png)

**About PC**
![About PC](screenshots/about%20pc.png)

**Storage**
![Storage](screenshots/storage.png)

### UI, Display & Metal
**Metal UI**
![Metal UI](screenshots/metal%20ui.png)

**Appearance**
![Appearance](screenshots/appearance.png)

**Display**
![Display](screenshots/display.png)

**App Menu**
![App Menu](screenshots/app%20menu.png)

**Spotlight**
![Spotlight](screenshots/spotlight.png)

### Apps
**Safari**
![Safari](screenshots/safari.png)

**App Store**
![App Store](screenshots/app%20store.png)

### Input, Audio, Battery & Bluetooth
**Touchpad**
![Touchpad](screenshots/touchpad.png)

**Touchpad 2**
![Touchpad 2](screenshots/touchpad%202.png)

**Touchpad 3**
![Touchpad 3](screenshots/touchpad%203.png)

**Keyboard**
![Keyboard](screenshots/keyboard.png)

**Sound**
![Sound](screenshots/sound.png)

**Battery**
![Battery](screenshots/battery.png)

**Bluetooth**
![Bluetooth](screenshots/bluetooth.png)

**Bluetooth Mouse**
![Bluetooth Mouse](screenshots/bluetooth%20mouse.png)

**DS4 Controller**
![DS4 Controller](screenshots/ds4%20controller.png)

---

## Final Disclaimer

Use this EFI at your own risk. Always maintain backups of your important data and original firmware/EFI configuration.

I am not responsible for bricked devices, firmware issues, OS corruption, data loss, failed installations or hardware damage resulting from this repository or the procedures described here.

This includes risks associated with Smokeless_UMAF, hidden BIOS modifications, UMA framebuffer changes, OpenCore configuration, kexts, ACPI patches and disk operations.
