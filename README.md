# HP Zhan — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-5-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP Zhan** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP Zhan 66 Pro 13 G2** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Zhan-Hackintosh-EFI/releases/download/latest/HP-Zhan-66-Pro-13-G2-EFI.7z) · [Details](https://ocboot.com/hp-zhan-66-pro-13-g2-efi/) |
| **HP Zhan 66 Pro 15 G3** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Zhan-Hackintosh-EFI/releases/download/latest/HP-Zhan-66-Pro-15-G3-EFI.7z) · [Details](https://ocboot.com/hp-zhan-66-pro-15-g3-efi/) |
| **HP Zhan 66 Pro G1** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Zhan-Hackintosh-EFI/releases/download/latest/HP-Zhan-66-Pro-G1-EFI.7z) · [Details](https://ocboot.com/hp-zhan-66-pro-g1-efi/) |
| **HP Zhan 99 Workstation G1-ZBook 15v G5** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Zhan-Hackintosh-EFI/releases/download/latest/HP-Zhan-99-Workstation-G1-ZBook-15v-G5-EFI.7z) · [Details](https://ocboot.com/hp-zhan-99-workstation-g1-zbook-15v-g5-efi/) |
| **HP Zhan X 13 G2-EliteBook 830 840 850 G6** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Zhan-Hackintosh-EFI/releases/download/latest/HP-Zhan-X-13-G2-EliteBook-830-840-850-G6-EFI.7z) · [Details](https://ocboot.com/hp-zhan-x-13-g2-elitebook-830-840-850-g6-efi/) |

## Model Notes & BIOS Settings

### HP Zhan 66 Pro 13 G2

HP Zhan 66 Pro 13 G2 (8th-gen CPU), shares EFI compatibility with ProBook 430/440/450 G6.

Known Issues: External display output does not work; Bluetooth cannot connect to MX mice.

Compatible with: ProBook 430 440 450 G6

### HP Zhan 66 Pro 15 G3

Hackintosh EFI for HP Zhan 66 Pro 15 G3 (10th-gen), compatible with 10th-gen ProBook 430/440/450 G7 models.

Compatible with: ProBook 430 440 450 G7

### HP Zhan 66 Pro G1

Requires setting Video Memory (DVMT Pre-Allocated) to 64MB in BIOS, and disabling battery warning prompts in BIOS (updating BIOS is also recommended). Card reader, USB, battery readout, Wi-Fi, and Bluetooth all work.

Compatible with: ProBook 430 440 450 G5

### HP Zhan 99 Workstation G1-ZBook 15v G5

Known Issue: audio may fail to play when rebooting from Windows into macOS; shut down completely and cold-boot directly into macOS to restore sound.

Other features are generally compatible; external display is untested.

The stock SSD may be incompatible with Hackintosh (e.g., Samsung PM981).

### HP Zhan X 13 G2-EliteBook 830 840 850 G6

Shared Hackintosh EFI for 8th-gen EliteBook 830/840/850 G6 models.

Equipped with a native/OOB Broadcom wireless card supporting Wi-Fi and Bluetooth.

Compatible with: EliteBook 830 840 850 G6

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-Zhan-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
