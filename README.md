# ROVE DualBoard RS232 Releases

Public release channel for **ROVE DualBoard RS232 Control Platform**.

This repository contains **release artifacts only** (no source code):
- Desktop app installers/portable builds
- Main/Sub firmware binaries (`.bin`)
- `latest.json` update manifest
- SHA-256 checksums
- Release notes

## What this repo is for
The desktop application uses this repository to:
- check for updates
- download the correct artifact (GUI / Main firmware / Sub firmware)
- verify SHA-256 before install/flash
- support updating one board only or both

## Expected release contents
- `latest.json` (stable manifest schema, served from the `master` branch)
- `checksums.sha256`
- `app/ROVE-DualBoard-Setup-vX.Y.Z.exe` (or portable zip)
- `firmware/main/main_vX.Y.Z.bin`
- `firmware/sub/sub_vX.Y.Z.bin`
- `notes/vX.Y.Z.md`

## Manifest shape consumed by the app
```json
{
  "schemaVersion": 1,
  "channel": "stable",
  "app": { "version": "0.2.0", "url": "...", "sha256": "..." },
  "firmware": {
    "main": { "version": "0.2.0", "url": "...", "sha256": "..." },
    "sub":  { "version": "0.2.0", "url": "...", "sha256": "..." }
  },
  "notes": "..."
}
```
Assets with an empty `url` are ignored by the GUI as placeholders.

## Security / integrity
- Every artifact is published with SHA-256.
- The app must verify hash before flashing/installing.
- Unsigned/invalid/mismatched files must be rejected.

## Source code
Source code is maintained in the private development repository.
