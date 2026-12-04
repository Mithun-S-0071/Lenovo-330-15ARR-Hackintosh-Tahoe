# Lenovo IdeaPad 330-15ARR macOS Tahoe Hackintosh EFI

An open-source OpenCore EFI configuration for running macOS Tahoe on the AMD Ryzen-powered Lenovo IdeaPad 330-15ARR.

This EFI is based on testing with the Ryzen 5 2500U variant. It is intended as a starting point for this laptop model. Other hardware configurations may require adjustments.

> **DISCLAIMER:** This EFI is provided for educational purposes and is used entirely at your own risk. I am not responsible for bricked devices, data loss, OS corruption, failed installations or hardware damage. Be especially careful when using Smokeless_UMAF or modifying hidden BIOS settings. Always back up your data and original EFI before proceeding.

---

## Hardware Specifications

| Component | Specification | Status | Driver / Configuration |
| :--- | :--- | :--- | :--- |
| **Laptop** | Lenovo IdeaPad 330-15ARR | Tested | AMD Ryzen variant |
| **CPU** | AMD Ryzen 5 2500U (Picasso / Raven Ridge) | Working in testing | AMD Vanilla kernel patches |
| **GPU** | AMD Radeon Vega 8 | Tested | NootedRed.kext |
| **RAM** | 20GB DDR4 | Detected | UMA framebuffer configuration |
| **Audio** | Realtek ALC230 (DEV_0230) | Configuration included | AppleALC.kext |
| **Keyboard** | Lenovo PS/2 Keyboard | Working | VoodooPS2Controller.kext |
| **Touchpad** | ELAN061E | Basic pointer input working | VoodooPS2Controller.kext |
| **Ethernet** | Realtek RTL8111-family controller | Configuration included | RealtekRTL8111.kext |
| **Wi-Fi** | Wireless card varies by configuration | Not included | Requires a compatible card-specific driver |
| **Bluetooth** | Depends on the installed wireless card | Not included | Requires a compatible Bluetooth driver |

**Testing status:** The EFI successfully boots into macOS Tahoe Recovery and reaches the macOS Tahoe installation interface. Keyboard input and basic touchpad pointer movement have been tested in Recovery.

The complete macOS installation and post-installation functionality have not yet been verified. Successful Recovery booting does not guarantee that every component will work after installation.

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

The laptop has an ELAN061E touchpad.

During testing, enabling the ELAN-specific `VoodooI2CELAN.kext` caused freezes when interacting with the touchpad in Recovery.

Disabling the ELAN-specific plugin allowed the touchpad to work through the generic PS/2 mouse implementation.

For this reason, `VoodooI2CELAN.kext` is not enabled in this EFI.

Basic pointer movement has been tested. Advanced gestures, multitouch functionality and the complete trackpad preference interface have not been verified.

Other IdeaPad 330 variants may use different touchpad hardware and require different configurations.

---

## Step 4: Wi-Fi — Driver Not Included

**No Wi-Fi driver is included in this repository.**

The IdeaPad 330-15ARR may have different wireless cards depending on its original configuration or subsequent hardware upgrades.

Users must identify their installed wireless card and obtain a compatible macOS driver for that exact hardware.

### Original Realtek RTL8821CE

For users still using the original Realtek RTL8821CE PCIe wireless card, one project to investigate is:

[RTL8821CE-macOS](https://github.com/iamanujpathak/RTL8821CE-macOS)

Check its latest releases, supported macOS versions and installation requirements before using it.

### Upgraded or different wireless cards

I have personally upgraded my laptop's original wireless card to a MediaTek MT7902.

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

Even when both functions are integrated into one wireless combo card, macOS detects and handles them separately.

A working Wi-Fi driver does not automatically enable Bluetooth.

This EFI intentionally does not include Bluetooth-specific kexts.

Users must:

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
- No Wi-Fi or Bluetooth drivers are included.
- Wireless drivers must match the exact installed hardware.
- Wi-Fi and Bluetooth require separate driver configurations.
- `VoodooI2CELAN.kext` is not enabled because it caused touchpad-related freezes during testing.
- Basic touchpad pointer input works through the generic PS/2 mouse path.
- USB mapping is specific to the tested laptop and may require modification on other systems.
- ACPI tables, device properties, SMBIOS configuration and kernel patches may require adjustments for different hardware.

---

## Final Disclaimer

Use this EFI at your own risk. Always maintain backups of your important data and original firmware/EFI configuration.

I am not responsible for bricked devices, firmware issues, OS corruption, data loss, failed installations or hardware damage resulting from this repository or the procedures described here.

This includes risks associated with Smokeless_UMAF, hidden BIOS modifications, UMA framebuffer changes, OpenCore configuration, kexts, ACPI patches and disk operations.