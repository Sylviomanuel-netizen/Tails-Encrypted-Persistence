<p align="center"><img src="assets/tails-banner.svg" alt="BLACKARCH OPS | Tails Encrypted Persistence" width="100%"></p>

# Tails Encrypted Persistence

**Step-by-step guide to installing Tails Linux on USB and configuring encrypted persistent storage. Privacy-focused documentation by BLACKARCH OPS.**

[Español](README.es.md) | [Official Tails installation instructions](https://tails.net/install/)

![Tails](https://img.shields.io/badge/OS-Tails-CC0000?style=flat-square) ![USB](https://img.shields.io/badge/Boot-USB-222222?style=flat-square) ![Encryption](https://img.shields.io/badge/Storage-Encrypted-CC0000?style=flat-square) ![Guide](https://img.shields.io/badge/Type-Installation_Guide-222222?style=flat-square)

## Overview

Tails is a privacy-focused operating system that starts from a USB drive and routes its Internet connections through Tor. Optional **Persistent Storage** keeps selected data encrypted between sessions.

This repository documents a straightforward installation and basic setup. It does **not** contain a custom Tails build, installer, or original encryption implementation.

## Requirements

- A computer compatible with the current Tails release that supports USB boot.
- A suitable USB flash drive. **Installing Tails erases the selected USB drive.** Check the current requirements on the official site.
- An Internet connection to download Tails.
- A strong, unique passphrase if you enable Persistent Storage.

## 1. Download Tails

1. Visit [tails.net/install](https://tails.net/install/).
2. Choose the official instructions for the operating system used to prepare the USB.
3. Download Tails and follow the official verification guidance.

## 2. Install Tails on USB

1. Back up any important files from the destination USB.
2. Follow the official installation instructions to write Tails to the USB.
3. **Double-check the selected destination drive** before confirming any erase or write.
4. Safely eject the USB after installation.

This guide avoids disk-writing commands because device names vary and selecting the wrong drive can destroy data.

## 3. Boot Tails

1. Insert the Tails USB.
2. Open your computer's boot menu and select the USB device.
3. Follow the Tails Welcome Screen instructions.
4. Confirm the desktop starts normally.

For boot problems, use the [official installation guide](https://tails.net/install/).

## 4. Enable encrypted Persistent Storage (optional)

1. In Tails, open **Persistent Storage** using the current Tails interface.
2. Create Persistent Storage and choose a strong, unique passphrase.
3. Enable only the persistence features you need.
4. Restart Tails, unlock Persistent Storage, and check that selected data remains available.

Persistent Storage is **not** a complete system backup. Keep independent backups of important data and protect your passphrase.

## 5. Basic verification

- Tails starts from the intended USB.
- The desktop loads correctly.
- If configured, Persistent Storage unlocks with its passphrase.
- A harmless test file saved in a persistent location remains available after reboot.

## Security and scope

Tails helps reduce privacy risks but **does not guarantee anonymity**. This independent BLACKARCH OPS guide is educational and is **not affiliated with or endorsed by the Tails project**. Follow the current [official documentation](https://tails.net/doc/) whenever it differs from this overview.

**References:** [Tails](https://tails.net/) · [Installation](https://tails.net/install/) · [Documentation](https://tails.net/doc/)
