<div align="center">

# ROVE LinkDesk — Official Releases

**Industrial Dual-Controller Control, 24/7 Reliability & Verified Update Distribution**  
*Official Release Channel — Windows Setup Installer • Portable USB Edition • Signed OTA Updates • Official USB Driver Notice*

Engineered by **Ahmed Fadel**  
*R&D Engineer*

![Release](https://img.shields.io/badge/release-v1.5.2-0A66C2?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-1D4ED8?style=flat-square)
![Protocol](https://img.shields.io/badge/reliability-24%2F7%20Industrial-6366F1?style=flat-square)
![Integrity](https://img.shields.io/badge/verification-HTTPS%20%2B%20Ed25519%20%2B%20SHA--256-059669?style=flat-square)
![Setup](https://img.shields.io/badge/delivery-Setup%20%2B%20Portable%20USB-D97706?style=flat-square)

<br/>

[![Download Setup Installer](https://img.shields.io/badge/Download-Windows%20Setup%20v1.5.2%20(42.3%20MB)-0A66C2?style=for-the-badge&logo=windows)](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.2/ROVE-LinkDesk-Setup-v1.5.2.exe)
&nbsp;
[![Download Portable USB](https://img.shields.io/badge/Download-Portable%20USB%20v1.5.2%20(56.7%20MB)-059669?style=for-the-badge&logo=zip)](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.2/ROVE-LinkDesk-v1.5.2-portable.zip)
&nbsp;
[![View Release Notes](https://img.shields.io/badge/GitHub-Release%20v1.5.2-1F2937?style=for-the-badge&logo=github)](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/tag/v1.5.2)

</div>

---

## Current Release Package & Direct Downloads (`v1.5.2`)

| Component | Version | Size | Direct Download | SHA-256 Verification Hash |
|---|---|---:|---|---|
| **Windows Setup Installer** | `v1.5.2` | `42.3 MB` | [Download `.exe`](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.2/ROVE-LinkDesk-Setup-v1.5.2.exe) | `33EF6A3EE0ADE6C22B06274946D303D472C751C736174DF5F2E89C0EFC0F0ACA` |
| **Portable USB Edition (`.zip`)** | `v1.5.2` | `56.7 MB` | [Download `.zip`](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.2/ROVE-LinkDesk-v1.5.2-portable.zip) | `301C0DA9DEEE5B5F1DD03FC07B38BD71DF3BC6D9F3A0EC7F6CCC6796D61BFDAF` |
| **Main Unit Firmware** | `v0.5.0` | `319,376 B` | [Download `.bin`](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.2/ROVE-LinkDesk-MAIN-v0.5.0.bin) | `D9B371D8EEC191D9234CF10098ABC4C7118BCCABE72ACC026825557D0690EECD` |
| **Sub Unit Firmware** | `v0.5.0` | `303,600 B` | [Download `.bin`](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.2/ROVE-LinkDesk-SUB-v0.5.0.bin) | `AD0261D35AECE726BD14D4D540872BBE66EA3A989403252906C910500D6C85EE` |
| **Optional USB-Serial Driver** | Official Signed | `799,096 B` | [Download Driver](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.2/CH341SER.EXE) | `458C37BDAFBE4CE3CD0BAF728C232B4B765B36D7463956E9B94CDF099212CAD1` |
| **Checksums File** | `v1.5.2` | — | [Download `SHA256SUMS.txt`](https://github.com/medofadel100/ROVE-DualBoard-RS232-Releases/releases/download/v1.5.2/SHA256SUMS.txt) | Official hash list for all files above |

> **Optional USB-Serial Driver Notice:** Windows 10/11 typically installs the USB-to-serial driver automatically. If no COM port appears on an offline PC, use the **one-time** driver helper inside **Flash / Updates** or download the unmodified manufacturer-signed installer above.  
> **Original Official Source:** <https://www.wch-ic.com/downloads/CH341SER_EXE.html> *(hosted here solely as a verified offline mirror — SHA-256 and publisher digital signature are checked before launch).*

---

## Choose Your Windows Package

| Edition | Best For | Installation | Settings Storage |
|---|---|---|---|
| **Setup Installer (`.exe`)** | Permanent operator stations & bench PCs | Guided setup with Start Menu & optional Desktop shortcut (upgrades `v0.4.0` in place) | User profile app-data folder |
| **Portable USB Edition (`.zip`)** | Field engineers, service kits & locked PCs | Unzip anywhere (or onto a USB drive) and launch directly | Kept beside the app in its local folder |

Both editions are self-contained and require **zero external development tools** on client PCs.

---

## What's New in `v1.5.2` (Controller Firmware `v0.5.0`)

- **24/7 Unattended Reliability:** Added configurable **scheduled self-reboot** (in hours, `0–168 h`) running autonomously inside each controller with **no PC attached**. The field unit safely turns outputs `OFF` before restarting.
- **Bidirectional Link Keepalive:** Added continuous inter-unit heartbeat so optional link-loss output protection stays reliable during unattended operation.
- **Power-Fail-Safe Settings Storage:** Dual-bank alternating memory with integrity verification ensures saved settings survive unexpected power loss during updates or configuration saves. Existing `v0.4.0` settings migrate automatically.
- **Full-Capacity Masked Transport:** Expanded internal receive buffers eliminate truncation in keyed masked mode on shared serial lines.
- **Signed Over-the-Air Updates (`HTTPS` + `Ed25519` + `SHA-256`):** Release manifests are now cryptographically signed with an offline key, protecting update endpoints against tampering while staying **100% compatible with `v0.4.0 → v1.5.2` upgrades**.
- **Built-In One-Time USB Driver Helper:** Compact, unobtrusive option inside **Flash / Updates** detects missing COM ports, fetches the official vendor-signed driver, verifies its SHA-256 and digital signature, and launches setup only with explicit Administrator approval.
- **Stronger Diagnostics & Safety:** Improved thread safety, non-blocking startup update check, redaction of shared keys in logs and exports, portable-edition-aware updates, smart flash error guidance, and display auto-recovery.

---

## Quick Operator Workflow

1. **Install or Extract:** Run `ROVE-LinkDesk-Setup-v1.5.2.exe` (upgrades `v0.4.0` cleanly in place), or extract `ROVE-LinkDesk-v1.5.2-portable.zip` for portable use.
2. **Upgrading from `v0.4.0` via OTA:** Open **Flash / Updates** → click **Check** → tick **Desktop App** (and/or unit firmware) → click **Download & Verify**.
3. **Verify Integrity (Optional Manual Check):**
   ```powershell
   Get-FileHash .\<downloaded-file> -Algorithm SHA256
   ```
4. **Power Safety First:** Disconnect external field supply (`12–24V`) before performing any USB firmware update — use single-source USB power only.
5. **If No COM Port Appears:** Use the compact **USB driver?** link inside **Flash / Updates** (one-time setup) or install directly from the official vendor link above.

---

## Critical Safety Notice

> **Single-Source Power Rule:** Never apply external field supply (`12–24V`) and USB/programming power to the same controller simultaneously. Always disconnect field power before updating firmware over USB. If an update fails to connect, verify that `12–24V` field power is disconnected and the correct COM port is selected.

---

## Security & Integrity Notes
- All manifests and downloads require **HTTPS** (including every redirect hop) and pinned official release hosts.
- Manifests are **Ed25519-signed** and every downloaded artifact must pass strict **64-character SHA-256** verification before use.
- *Keyed masked transport mode prevents accidental cross-triggers on shared serial lines and deters casual inspection; it is not enterprise cryptographic encryption.*

---

## Source & Support
Source code, hardware design files, and internal engineering documentation are maintained privately.  
For updates, release notes, or manual downloads, always use the official **GitHub Releases** page.

**Maintainer:** Ahmed Fadel — *R&D Engineer*
