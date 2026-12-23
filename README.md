<div align="center">

# ROVE LinkDesk — Official Releases

**Next-Generation Industrial Dual-Controller Control, Telemetry & Signed OTA Platform**  
*Engineered for 24/7 Continuous Duty • Dual-Bank A/B Reliability • Cryptographically Signed Updates*

Engineered by **Ahmed Fadel**  
*R&D Engineer*

![Release](https://img.shields.io/badge/release-v1.5.3-0A66C2?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-1D4ED8?style=flat-square)
![Duty](https://img.shields.io/badge/duty-24%2F7%20Industrial-6366F1?style=flat-square)
![Integrity](https://img.shields.io/badge/OTA-Ed25519%20%2B%20SHA--256-059669?style=flat-square)
![Delivery](https://img.shields.io/badge/packages-Setup%20%2B%20Portable%20USB-D97706?style=flat-square)

<br/>

[![Download Setup v1.5.3](https://img.shields.io/badge/Download-Windows%20Setup%20v1.5.3%20(42.3%20MB)-0A66C2?style=for-the-badge&logo=windows)](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.3/ROVE-LinkDesk-Setup-v1.5.3.exe)
&nbsp;
[![Download Portable v1.5.3](https://img.shields.io/badge/Download-Portable%20USB%20v1.5.3%20(56.7%20MB)-059669?style=for-the-badge&logo=zip)](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.3/ROVE-LinkDesk-v1.5.3-portable.zip)
&nbsp;
[![View Release Notes](https://img.shields.io/badge/GitHub-Release%20v1.5.3-1F2937?style=for-the-badge&logo=github)](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/tag/v1.5.3)

</div>

---

## Direct Downloads & Official Checksums (`v1.5.3`)

| Component | Version | Size | Direct Download | SHA-256 Verification Hash |
|---|---|---:|---|---|
| **Windows Setup Installer** | `v1.5.3` | `42.3 MB` | [Download `.exe`](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.3/ROVE-LinkDesk-Setup-v1.5.3.exe) | `611EA3C202C09E2EE46A50105D27CC60C54F3FA59CAA5B12BEB1D5420686F643` |
| **Portable USB Edition (`.zip`)** | `v1.5.3` | `56.7 MB` | [Download `.zip`](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.3/ROVE-LinkDesk-v1.5.3-portable.zip) | `3BD11EC355901871A5BFA04AC0285006F6479B0B0145A6867E96F0AFC1A33071` |
| **Main Unit Firmware** | `v0.5.0` | `319,376 B` | [Download `.bin`](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.3/ROVE-LinkDesk-MAIN-v0.5.0.bin) | `D9B371D8EEC191D9234CF10098ABC4C7118BCCABE72ACC026825557D0690EECD` |
| **Sub Unit Firmware** | `v0.5.0` | `303,600 B` | [Download `.bin`](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.3/ROVE-LinkDesk-SUB-v0.5.0.bin) | `AD0261D35AECE726BD14D4D540872BBE66EA3A989403252906C910500D6C85EE` |
| **Optional USB-Serial Driver** | Official Signed | `799,096 B` | [Download Driver](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.3/CH341SER.EXE) | `458C37BDAFBE4CE3CD0BAF728C232B4B765B36D7463956E9B94CDF099212CAD1` |
| **Checksums File** | `v1.5.3` | — | [Download `SHA256SUMS.txt`](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.3/SHA256SUMS.txt) | Official hash list for all files above |

> **Optional USB-Serial Driver Notice:** Windows 10/11 typically installs the USB-to-serial driver automatically. For offline workstations, use the built-in **one-time** driver helper inside **Flash / Updates** or download the unmodified manufacturer-signed package above.  
> **Original Official Source:** <https://www.wch-ic.com/downloads/CH341SER_EXE.html>

---

## Engineered for High-Reliability Industrial Environments

| Engineering Pillar | Advantage for Field Operations |
|---|---|
| **24/7 Unattended Duty** | Autonomous scheduled self-reboot (`0–168 h`) runs directly on each controller with **no PC connected**, paired with a continuous inter-unit keepalive heartbeat and built-in watchdog recovery. |
| **Dual-Bank A/B Storage** | Alternating power-fail-safe configuration memory with integrity checking protects stored parameters against unexpected power loss and migrates prior settings automatically. |
| **Multi-Mode Shared-Bus Isolation** | Select between **Standard Verified**, **Network-Tagged**, and **Keyed Masked** serial modes with unique Network IDs (`01–FF`) and live packet telemetry (`LINK_DIAG`). |
| **Ed25519-Signed OTA Updates** | Pinned HTTPS release delivery with offline cryptographic manifest signing, mandatory 64-hex SHA-256 verification, and cache-free instant update checks. |
| **Instant Contextual Guidance** | Hover over any control, option, or input field for 2 seconds to view a concise engineering explanation directly inside the console. |
| **Self-Contained Delivery** | Choose the guided **Setup Installer** (upgrades prior releases in place) or zero-install **Portable USB Edition** — zero external development tools required on client PCs. |

---

## What's New in `v1.5.3`

- **2-Second Contextual Tooltips Across All Controls:** Hovering over any dropdown, checkbox, input, or action button explains its exact function clearly for engineers and operators.
- **Explicit `Auto-Reboot` Enable Toggle:** Dedicated enable/disable checkbox beside the interval selector (`0–168 h`) on both **MAIN** and **SUB** inside **Board Config**.
- **Instant Cache-Free Update Checks:** Eliminates delayed CDN responses so newly published releases appear immediately when clicking **Check**.
- **Executive Industrial Documentation & Interface:** Refined **About / System** and **Wiring / Help** pages with clear integration notes (including 3.3V RS232 transceiver guidance), commissioning checklists, and crisp light-mode instrumentation across all display sizes.

---

## Quick Operator Workflow

1. **Install or Extract:** Run `ROVE-LinkDesk-Setup-v1.5.3.exe` (upgrades `v0.4.0` / `v1.5.2` cleanly in place), or extract `ROVE-LinkDesk-v1.5.3-portable.zip` for portable USB deployment.
2. **Updating via OTA:** Open **Flash / Updates** → click **Check** → confirm **Desktop App** (and/or firmware) is checked → click **Download & Verify**.
3. **Power Safety Rule:** Always disconnect external `12–24V` field supply before performing USB firmware updates — operate from a single power source only.
4. **Manual Checksum Verification (PowerShell):**
   ```powershell
   Get-FileHash .\<downloaded-file> -Algorithm SHA256
   ```

---

## Security & Integrity Notes
- All manifests and downloads enforce **HTTPS** (including every redirect hop) across pinned official release hosts.
- Manifests are **Ed25519-signed**, and every downloaded binary is validated against its exact 64-character **SHA-256** checksum before use.
- *Keyed masked transport mode prevents accidental cross-triggers on shared serial lines and deters casual inspection; it is not enterprise cryptographic encryption.*

---

## Source & Support
Source code, hardware designs, and internal documentation are maintained privately.  
For official releases and updates, always use **GitHub Releases**.

**Maintainer:** Ahmed Fadel — *R&D Engineer*
