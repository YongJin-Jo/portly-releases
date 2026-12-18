# Portly Releases

Official public distribution repository for **Portly** — a native macOS app for transferring files between Mac and Android over USB (MTP) without ADB or USB Debugging. Source code is maintained in a private repository.

- **Official Website**: https://yongjin-jo.github.io/portly-releases/
- **Downloads**: https://github.com/YongJin-Jo/portly-releases/releases

## Installation

1. Download the latest `Portly-x.y.z.dmg` from [Releases](https://github.com/YongJin-Jo/portly-releases/releases/latest).
2. Open the DMG and drag **Portly** into your `Applications` folder.
3. Unlock your Android device, connect via USB, and select **File Transfer / Android Auto**.

`libmtp` and `libusb` are bundled inside `Portly.app`, so no Homebrew installation is required.

### First Launch (macOS Gatekeeper)

Current builds use ad-hoc signing and are not yet notarized with an Apple Developer ID. If macOS displays an "Unidentified Developer" warning on first launch, open **System Settings → Privacy & Security** and click **Open Anyway**. Subsequent launches and Sparkle updates will open without warning.

## Release Assets

| File | Description |
|------|-------------|
| `Portly-x.y.z.dmg` | macOS disk image with bundled `libmtp` and `libusb` |
| `appcast.xml` | EdDSA-signed Sparkle 2 update feed |

Portly checks `releases/latest/download/appcast.xml` daily (or manually via **Portly → Check for Updates…**).

## System Requirements

- macOS 14.0 (Sonoma) or later
- Apple Silicon (arm64)
