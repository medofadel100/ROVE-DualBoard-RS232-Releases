<div align="center">

# ROVE LinkDesk — Official Releases

**Industrial Dual-Controller Control, Shared-Line Protection & Verified Update Distribution**  
*Official Release Channel — Standalone Installer • Portable USB Edition • Independent Firmware Updates • Checksums*

Engineered by **Ahmed Fadel**  
*R&D Engineer*

![Release](https://img.shields.io/badge/release-v0.4.0-0A66C2?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-1D4ED8?style=flat-square)
![Protocol](https://img.shields.io/badge/link-Multi--Mode%20%7C%20Anti--Collision-6366F1?style=flat-square)
![Integrity](https://img.shields.io/badge/verification-HTTPS%20%2B%20SHA--256-059669?style=flat-square)
![Setup](https://img.shields.io/badge/delivery-Setup%20%2B%20Portable%20USB-D97706?style=flat-square)

<br/>

[![Download Setup Installer](https://img.shields.io/badge/Download-Windows%20Setup%20v0.4.0%20(39.7%20MB)-0A66C2?style=for-the-badge&logo=windows)](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v0.4.0/ROVE-LinkDesk-Setup-v0.4.0.exe)
&nbsp;
[![Download Portable USB](https://img.shields.io/badge/Download-Portable%20USB%20v0.4.0%20(53.0%20MB)-059669?style=for-the-badge&logo=zip)](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v0.4.0/ROVE-LinkDesk-v0.4.0-portable.zip)
&nbsp;
[![View All Releases](https://img.shields.io/badge/GitHub-Releases%20Page-1F2937?style=for-the-badge&logo=github)](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/tag/v0.4.0)

</div>

---

## What Is ROVE LinkDesk?

**ROVE LinkDesk** is a turnkey, self-contained Windows engineering console and dual-controller firmware platform designed for reliable industrial control, live diagnostics, and safe deployment over shared serial lines.

Everything required for daily operation and field servicing is included inside the release package — **no extra tools, runtimes, or command-line setup needed on client computers**.

This repository hosts **verified release artifacts only** (no source code or internal design files).

---

## Choose Your Windows Package

| Edition | Best For | Installation | Settings Storage |
|---|---|---|---|
| **Setup Installer (`.exe`)** | Permanent operator stations & bench PCs | Guided Windows setup with Start Menu & optional Desktop shortcut | User profile app-data folder |
| **Portable USB Edition (`.zip`)** | Field engineers, service kits & locked PCs | Unzip anywhere (or onto a USB drive) and launch directly | Kept beside the app in its local folder |

Both editions are completely self-contained and include the built-in firmware updater and verified `v0.4.0` controller packages.

---

## Why Operators & Teams Choose ROVE LinkDesk v0.4.0

| Capability | Benefit in the Field |
|---|---|
| **Shared-Line Anti-Collision Protection** | Choose between **Standard Verified**, **Network-Tagged** (isolated by Network ID), and **Keyed Masked** transport modes so commands never collide with other equipment sharing the same mixer or serial bus. |
| **Flexible Speed & Auto Mismatch Detection** | Select inter-unit link speed (`9600` to `115200 bps`), sync settings to both units in one click, and get an automatic warning banner if the Main and Sub units do not match. |
| **Independent Over-the-Air Updates** | Pick exactly what to update via checkboxes: **Desktop App**, **Main Unit Firmware**, and/or **Sub Unit Firmware** — each verified independently over HTTPS with SHA-256 checksums. |
| **Full Link Diagnostics** | Live counters for sent packets, valid receives, integrity errors, foreign-network traffic, and non-protocol noise — plus one-click roundtrip ping timing. |
| **Per-Unit or Broadcast Targeting** | Operate **both units together**, **Main Only**, or **Sub Only** with clear lockouts, plus a **`BOTH`** broadcast option for diagnostics and quick commands. |
| **Safety-First by Design** | Controllers start in a known safe output state, enforce link-loss protection automatically, and gate every USB update behind a single-source `12–24V` power-safety confirmation. |
| **Adaptive Industrial Interface** | Crisp, high-contrast light-mode layout that scales cleanly from compact field laptops up to widescreen control monitors. |

---

## High-Level System Overview

```mermaid
flowchart LR
  A["Windows Console<br/>Setup.exe or Portable.zip"] <-->|"Verified USB Link<br/>(Always Accessible)"| B["Main Operator Unit<br/>Display • Button • Indicators • Bridge"]
  B <-->|"Multi-Mode Serial Link<br/>Network ID • Link Diagnostics"| C["Sub Field Unit<br/>Inputs • Safe Output Stage"]
  C --> D["Connected Field<br/>Equipment"]
  E["Public Release Channel<br/>latest.json + SHA-256"] -.->|"Independent Updates<br/>(App / Main / Sub)"| A
```

---

## Current Release Package & Direct Downloads (`v0.4.0`)

| Component | Version | Size | Direct Download | SHA-256 Verification Hash |
|---|---|---:|---|---|
| **Windows Setup Installer** | `v0.4.0` | `39.7 MB` | [Download `.exe`](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v0.4.0/ROVE-LinkDesk-Setup-v0.4.0.exe) | `0B41CD8041F21354BE9A6266E5BA35050B08BCAA07CA680ED480F7B2AE5338F0` |
| **Portable USB Edition (`.zip`)** | `v0.4.0` | `53.0 MB` | [Download `.zip`](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v0.4.0/ROVE-LinkDesk-v0.4.0-portable.zip) | `E62C0C5B51B7DAA31DADF03A1BEF7B75D67088FEF5DB3D48290EC6F1E7F5E4E5` |
| **Main Unit Firmware** | `v0.4.0` | `313,552 B` | [Download `.bin`](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v0.4.0/ROVE-LinkDesk-MAIN-v0.4.0.bin) | `14C6B83EEA5132973EF84CD08F708B145BB4D68921D52B56449E4A8C25FCABBD` |
| **Sub Unit Firmware** | `v0.4.0` | `299,696 B` | [Download `.bin`](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v0.4.0/ROVE-LinkDesk-SUB-v0.4.0.bin) | `F1E8BE17A1B3B1554683E979F2BFFA4B48ADD2D5E7F87573B9374D8D6F7D5C9C` |
| **Checksums File** | `v0.4.0` | `512 B` | [Download `SHA256SUMS.txt`](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v0.4.0/SHA256SUMS.txt) | Official hash list for all files above |

### What's New in `v0.4.0`
- **Self-Contained Windows Delivery:** Added guided **Setup Installer** and zero-install **Portable USB Edition** — zero external dependencies on client machines.
- **Independent OTA Updates:** Select **Desktop App**, **Main Unit**, and/or **Sub Unit** individually inside **Flash / Updates**, with automatic installer launch option for app upgrades.
- **Multi-Mode Transport & Shared-Line Isolation:** Added selectable **Standard Verified**, **Network-Tagged**, and **Keyed Masked** link modes with configurable **Network ID** (`01–FF`), shared **Link Key**, and selectable serial speed (`9600–115200 bps`).
- **Auto Mismatch Detection & One-Click Sync:** Automatically detects when Main and Sub units have mismatched link mode, Network ID, or speed, and lets operators synchronize both in one click.
- **Expanded Link Diagnostics:** Live diagnostic counters (`TX`, `Valid RX`, `Bad Checksum`, `Other Network`, `Non-Frame`) plus **`BOTH`** broadcast targeting for diagnostics and quick commands.
- **Clearer Commissioning Guidance:** Upgraded **Wiring / Help** with a single-source `12–24V` safety banner, cross-link flow diagram, and troubleshooting checklist. Streamlined update-failure reminders to focus directly on disconnecting `12–24V` field power and checking the USB port.
- **Note on Masked Mode:** Keyed masked mode is designed to prevent accidental cross-triggers on shared lines and deter casual inspection of traffic; it is not enterprise cryptographic encryption.

---

## Verified Update Pipeline

```mermaid
flowchart LR
  S1["1. Check Manifest<br/>(HTTPS Only)"] --> S2["2. Select Components<br/>App • Main • Sub"]
  S2 --> S3["3. Download to Temp File<br/>(Size-Capped Stream)"]
  S3 --> S4{"4. SHA-256<br/>Match?"}
  S4 -->|Yes| S5["5. Ready to Install<br/>Run Setup or Update Unit"]
  S4 -->|No| S6["6. Reject & Delete<br/>Corrupted File"]
```

> **Security Standard:** All manifests and downloads require **HTTPS** (including redirects). Every artifact must include a valid 64-character SHA-256 checksum; mismatched or corrupted files are automatically rejected and deleted.

---

## Quick Operator Workflow

1. **Install or Extract:** Run `ROVE-LinkDesk-Setup-v0.4.0.exe` for standard installation, or unzip `ROVE-LinkDesk-v0.4.0-portable.zip` for portable USB use.
2. **Verify Integrity (Optional Manual Check):** Compare your download with `SHA256SUMS.txt` using Windows PowerShell:
   ```powershell
   Get-FileHash .\<downloaded-file> -Algorithm SHA256
   ```
3. **Power Safety First:** Disconnect external field supply (`12–24V`) before performing any USB firmware update — use single-source USB power only.
4. **Connect & Synchronize:** Select **DUAL**, **Main Only**, or **Sub Only** on **Overview**, confirm live version readouts, and use **Board Config** to match your inter-unit link mode, Network ID, and speed if operating on a shared serial line.

---

## Desktop Console Modules

| Module | Purpose |
|---|---|
| **Overview** | Connection mode selection, live unit versions, mismatch alert banner, link health, and quick diagnostics. |
| **Control / Sim** | Interactive input/button simulation, output testing, indicator mirrors, display checks, and link roundtrip ping. |
| **Board Config** | Pull stored settings from units, configure link mode / Network ID / key / speed, sync both units, or export/import JSON profiles. |
| **Serial Console** | Split or single live traffic view with **`BOTH`** targeting, search, heartbeat filter, pause buffer, counters, and log export. |
| **Flash / Updates** | Power-safety gate, local integrity check, built-in updater with live progress, and independent OTA checkboxes (`App` / `Main` / `Sub`). |
| **Wiring / Help** | Single-source `12–24V` safety guidance, cross-link diagram, and field troubleshooting checklist. |
| **About / System** | Live version overview, edition badge, platform highlights, architecture summary, and copyable spec sheet. |

---

## Critical Safety Notice

> **Single-Source Power Rule:** Never apply external field supply (`12–24V`) and USB/programming power to the same controller simultaneously. Always disconnect field power before updating firmware over USB. If an update fails to connect, double-check that `12–24V` field power is disconnected and the correct COM port is selected.

---

## Repository Contents & Manifest Schema

- `latest.json` — Stable HTTPS update manifest consumed by the desktop console.
- `SHA256SUMS.txt` — Authoritative integrity hashes for published packages and firmware images.
- `releases/` — Versioned installers, portable USB packages, firmware images, and release notes.

```json
{
  "schemaVersion": 1,
  "channel": "stable",
  "app": { "version": "0.4.0", "url": "...", "sha256": "..." },
  "firmware": {
    "main": { "version": "0.4.0", "url": "...", "sha256": "..." },
    "sub":  { "version": "0.4.0", "url": "...", "sha256": "..." }
  },
  "notes": "ROVE LinkDesk v0.4.0 — Setup + Portable, independent OTA, multi-mode shared-line protection."
}
```
*Entries with an empty `url` are treated as placeholders and safely ignored by the console.*

---

## Source & Support
Source code, hardware design files, and internal engineering documentation are maintained privately.  
For updates, release notes, or manual downloads, always use the official **GitHub Releases** page.

**Maintainer:** Ahmed Fadel — *R&D Engineer*
