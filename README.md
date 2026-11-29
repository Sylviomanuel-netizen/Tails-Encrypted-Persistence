<p align="center"><img src="assets/file_00000000dc1081fb9ec6770f6523c029.png" alt="BLACKARCH OPS | Tails Encrypted Persistence" width="100%"></p>

<h1 align="center">Tails Encrypted Persistence</h1>

<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
<img alt="Tails" src="https://img.shields.io/badge/Tails-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=tails">
<img alt="Linux" src="https://img.shields.io/badge/Linux-101015?style=for-the-badge&amp;logo=linux&amp;logoColor=E82127">
<img alt="Tor" src="https://img.shields.io/badge/Tor-101015?style=for-the-badge&amp;logo=torproject&amp;logoColor=E82127">
<img alt="USB" src="https://img.shields.io/badge/USB-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMjFWM20tMyAzIDMtMyAzIDNNMTIgMTNsLTYtM1Y2bTYgMTEgNi0zdi00Ii8%2BPGNpcmNsZSBjeD0iNiIgY3k9IjQiIHI9IjIiLz48cmVjdCB4PSIxNiIgeT0iNiIgd2lkdGg9IjQiIGhlaWdodD0iNCIvPjwvc3ZnPg%3D%3D">
<img alt="LUKS" src="https://img.shields.io/badge/LUKS-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSI1IiB5PSIxMCIgd2lkdGg9IjE0IiBoZWlnaHQ9IjExIiByeD0iMiIvPjxwYXRoIGQ9Ik04IDEwVjZhNCA0IDAgMCAxIDggMHY0TTEyIDE0djMiLz48L3N2Zz4%3D">
<img alt="Encryption" src="https://img.shields.io/badge/Encryption-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSI1IiB5PSIxMCIgd2lkdGg9IjE0IiBoZWlnaHQ9IjExIiByeD0iMiIvPjxwYXRoIGQ9Ik04IDEwVjZhNCA0IDAgMCAxIDggMHY0TTEyIDE0djMiLz48L3N2Zz4%3D">
<img alt="Persistence" src="https://img.shields.io/badge/Persistence-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSIzIiB5PSI1IiB3aWR0aD0iMTgiIGhlaWdodD0iMTQiIHJ4PSIzIi8%2BPHBhdGggZD0iTTMgMTNoMThtLTEzIDNoMW0zIDBoMSIvPjwvc3ZnPg%3D%3D">
<img alt="Privacy" src="https://img.shields.io/badge/Privacy-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMmw5IDR2NmMwIDUtNCA4LTkgMTAtNS0yLTktNS05LTEwVjZ6TTggMTJsMyAzIDUtNiIvPjwvc3ZnPg%3D%3D">
</p>

**Step-by-step guide to installing Tails Linux on USB and configuring encrypted persistent storage. Privacy-focused documentation by BLACKARCH OPS.**

[Español](README.es.md) | [Official Tails installation instructions](https://tails.net/install/)



## Project at a glance

| **BLACKARCH OPS / PROJECT PROFILE** | **DETAILS** |
|:---|:---|
| **Project** | Tails Encrypted Persistence |
| **Category** | USB installation and encrypted storage guide |
| **Platform** | Tails Linux / USB boot |
| **Focus** | Privacy, Tor, optional encrypted persistence |
| **Deliverables** | English and Spanish installation documentation |
| **Scope** | Independent educational guide, not a custom Tails distribution |

## Installation roadmap

| **PHASE** | **OBJECTIVE** | **SECTION** |
|:---:|:---|:---|
| **01** | Download Tails from the official website | [Download](#1-download-tails) |
| **02** | Install Tails on a selected USB drive | [USB installation](#2-install-tails-on-usb) |
| **03** | Boot Tails for the first time | [First boot](#3-boot-tails) |
| **04** | Optionally create encrypted Persistent Storage | [Persistent Storage](#4-enable-encrypted-persistent-storage-optional) |
| **05** | Confirm boot and persistence work | [Verification](#5-basic-verification) |

> **DATA SAFETY / IMPORTANT:** Installing Tails erases the selected USB drive. Verify the target device and back up important data before proceeding.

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

## BLACKARCH OPS portfolio

[Main profile](https://github.com/Sylviomanuel-netizen) · [BlackArch-Android](https://github.com/Sylviomanuel-netizen/BlackArch-Android) · [RestlessOS-Moto-G-2025](https://github.com/Sylviomanuel-netizen/RestlessOS-Moto-G-2025) · [BlackArch-OPS-Dotfiles](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-Dotfiles) · [GrapheneOS-Installation-Guide](https://github.com/Sylviomanuel-netizen/GrapheneOS-Installation-Guide) · [GrapheneOS-Privacy-Guide](https://github.com/Sylviomanuel-netizen/GrapheneOS-Privacy-Guide.) · [Whonix-Installation-Guide](https://github.com/Sylviomanuel-netizen/Whonix-Installation-Guide) · [BlackArch-Installation-Guide](https://github.com/Sylviomanuel-netizen/BlackArch-Installation-Guide) · [BlackArch-LUKS-Encryption](https://github.com/Sylviomanuel-netizen/BlackArch-LUKS-Encryption)

