# MeshCamp Releases

Public desktop release mirror (installers, portable archives, and SHA-256 checksums) for **MeshCamp** — an offline-first, end-to-end encrypted peer-to-peer mesh messenger for **Linux** and **Windows** (and companion to the Android app).

> **Note:** This repository hosts **public release binaries and checksums only**. Source code remains private.

## Latest Release

Download the latest desktop build from **[Releases](https://github.com/flukschander/meshcamp-releases/releases/latest)**.

### Available Assets
- **Linux (Debian / Ubuntu):** `meshcamp_<version>_amd64.deb`
- **Linux (Portable):** `MeshCamp-<version>-linux-x64.tar.gz`
- **Windows (Installer):** `MeshCamp-<version>-windows-x64.msi`
- **Windows (Portable):** `MeshCamp-<version>-windows-x64.zip`
- **Checksums:** `SHA256SUMS.txt`

All builds include a bundled JVM runtime — no separate Java installation is required.

## Verify & Install

### Linux (Debian / Ubuntu)
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
sudo apt install ./meshcamp_<version>_amd64.deb
```

### Linux (Portable)
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
tar -xzf MeshCamp-<version>-linux-x64.tar.gz
./MeshCamp/bin/MeshCamp
```

### Windows
Verify the SHA-256 checksum in PowerShell:
```powershell
Get-FileHash .\MeshCamp-<version>-windows-x64.msi -Algorithm SHA256
```
Compare against `SHA256SUMS.txt`, then run the `.msi` installer (or extract the `.zip` archive).

## Key Features
- Offline-first E2EE mesh messaging over local LAN multicast (`239.255.41.10:41411`) + TCP without disconnecting active Wi-Fi
- Hybrid post-quantum direct messages (`X25519 + 256-bit QR PSK`) and Ed25519 signatures
- Strict closed groups with mutual challenge-response authentication (never relayed over the internet)
- Optional opt-in Internet Bridge (OFF by default) using one-time/`n`-use handshake QR/URL pairing (no auth tokens in QR codes or links)
- Zero ads, zero analytics, zero tracking

## Privacy Policy
- [MeshCamp Privacy Policy](https://gist.github.com/flukschander/581d9efd4e6419086dd14b368580ead1)
- Contact: `support@noctural.org`
