# ASUS Desktop AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-10-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ASUS Desktop AMD** (Desktop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ASUS PRIME A520M-K** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-Desktop-AMD-Hackintosh-EFI/releases/download/latest/ASUS-PRIME-A520M-K-EFI.7z) · [Details](https://ocboot.com/asus-prime-a520m-k-efi/) |
| **ASUS PRIME X570-Pro** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-Desktop-AMD-Hackintosh-EFI/releases/download/latest/ASUS-PRIME-X570-Pro-EFI.7z) · [Details](https://ocboot.com/asus-prime-x570-pro-rx6600-efi/) |
| **ASUS PRIME X670E-PRO WIFI** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-Desktop-AMD-Hackintosh-EFI/releases/download/latest/ASUS-PRIME-X670E-PRO-WIFI-EFI.7z) · [Details](https://ocboot.com/asus-prime-x670e-pro-wifi-efi/) |
| **ASUS ROG STRIX B450-I GAMING** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-Desktop-AMD-Hackintosh-EFI/releases/download/latest/ASUS-ROG-STRIX-B450-I-GAMING-EFI.7z) · [Details](https://ocboot.com/asus-rog-strix-b450-i-efi/) |
| **ASUS ROG STRIX B550-I GAMING** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-Desktop-AMD-Hackintosh-EFI/releases/download/latest/ASUS-ROG-STRIX-B550-I-GAMING-EFI.7z) · [Details](https://ocboot.com/asus-rog-strix-b550-i-rx5700xt-efi/) |
| **ASUS ROG STRIX X470-I GAMING** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-Desktop-AMD-Hackintosh-EFI/releases/download/latest/ASUS-ROG-STRIX-X470-I-GAMING-EFI.7z) · [Details](https://ocboot.com/asus-rog-strix-x470-i-gaming-efi/) |
| **ASUS ROG STRIX X670E-I GAMING WIFI** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-Desktop-AMD-Hackintosh-EFI/releases/download/latest/ASUS-ROG-STRIX-X670E-I-GAMING-WIFI-EFI.7z) · [Details](https://ocboot.com/asus-rog-strix-x670e-i-gaming-wifi-efi/) |
| **ASUS TUF GAMING B450M-PRO S** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-Desktop-AMD-Hackintosh-EFI/releases/download/latest/ASUS-TUF-GAMING-B450M-PRO-S-EFI.7z) · [Details](https://ocboot.com/asus-tuf-gaming-b450m-pro-s-efi/) |
| **ASUS TUF Gaming B550M-Plus** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-Desktop-AMD-Hackintosh-EFI/releases/download/latest/ASUS-TUF-Gaming-B550M-Plus-EFI.7z) · [Details](https://ocboot.com/asus-tuf-gaming-b550m-plus-efi/) |
| **ASUS TUF GAMING X570-PLUS WIFI** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-Desktop-AMD-Hackintosh-EFI/releases/download/latest/ASUS-TUF-GAMING-X570-PLUS-WIFI-EFI.7z) · [Details](https://ocboot.com/asus-tuf-gaming-x570-plus-wifi-efi/) |

## Model Notes & BIOS Settings

### ASUS PRIME A520M-K

Ryzen 5 5600G iGPU-only build, verified on macOS Sonoma 14.6. Reboot issues are usually caused by BIOS settings—configure your BIOS according to the BIOS screenshots included in the EFI package.

### ASUS PRIME X570-Pro

Configured for a 16-core CPU paired with a native/OOB AMD dGPU.

BIOS requirements (both are mandatory): enable Above 4G Decoding and disable CSM.

Note: "About This Mac" does not display the actual CPU name; this is purely cosmetic and has no impact on performance.

### ASUS ROG STRIX B450-I GAMING

Hackintosh build using iGPU only.

### ASUS ROG STRIX B550-I GAMING

For an AMD desktop Hackintosh, make sure to configure the BIOS properly—such as disabling CSM and enabling Above 4G Decoding—otherwise the system may fail to boot. Refer to the BIOS settings section in the EFI package for details.

### ASUS ROG STRIX X470-I GAMING

Configured for a 12-core CPU. If you are using a CPU with a different core count, you will need to switch to a config matching your core count.

### ASUS TUF Gaming B550M-Plus

12-core CPU paired with an RX 5700 dGPU; straightforward setup and easy to install. macOS Ventura 13 is still recommended for AMD Hackintosh builds.

The dGPU uses the generic RX 6800 / RX 6800 XT / RX 6900 XT configuration.

Compatible motherboards:

- ASUS TUF GAMING B550M-PLUS
- ASUS TUF GAMING B550M-PLUS (WI-FI)

### ASUS TUF GAMING X570-PLUS WIFI

This EFI is configured for an 8-core CPU. This motherboard is easy to set up—almost no BIOS tweaks are needed aside from boot order/options. The onboard Intel Wi-Fi card is supported with drivers pre-included in the EFI.

Verified on macOS Ventura 13.6.5; the EFI has been updated for Sonoma and should theoretically work, though it remains untested.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ASUS-Desktop-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
