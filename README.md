# RelayPOS Releases

[![Latest Release](https://img.shields.io/github/v/release/deanufriana/relay-pos-releases?label=latest%20release&style=flat-square)](https://github.com/deanufriana/relay-pos-releases/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/deanufriana/relay-pos-releases/total?label=downloads&style=flat-square)](https://github.com/deanufriana/relay-pos-releases/releases)
[![Release Date](https://img.shields.io/github/release-date/deanufriana/relay-pos-releases?label=released&style=flat-square)](https://github.com/deanufriana/relay-pos-releases/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-macOS%20(Apple%20Silicon)%20%7C%20Windows%20(x64)-informational?style=flat-square)](https://github.com/deanufriana/relay-pos-releases/releases/latest)

Official distribution and auto-update repository for **RelayPOS**, a cross-platform Point of Sale (POS) desktop application built with Tauri.

> This repository hosts compiled installers, updater manifests, release notes, and public issue tracking. It does not contain application source code.

---

## Download

Always get the newest build from the [Latest Release](https://github.com/deanufriana/relay-pos-releases/releases/latest) page.

### Current Release: `v0.2.0`

| Platform | Architecture | Installer | Format | Notes |
| --- | --- | --- | --- | --- |
| **macOS** | Apple Silicon (`aarch64`) | [RelayPOS_0.2.0_aarch64.dmg](https://github.com/deanufriana/relay-pos-releases/releases/download/v0.2.0/RelayPOS_0.2.0_aarch64.dmg) | `.dmg` | Recommended for M1 / M2 / M3 / M4 Macs |
| **Windows** | 64-bit (`x64`) | [RelayPOS_0.2.0_x64-setup.exe](https://github.com/deanufriana/relay-pos-releases/releases/download/v0.2.0/RelayPOS_0.2.0_x64-setup.exe) | NSIS `.exe` | Recommended for most users |
| **Windows** | 64-bit (`x64`) | [RelayPOS_0.2.0_x64_en-US.msi](https://github.com/deanufriana/relay-pos-releases/releases/download/v0.2.0/RelayPOS_0.2.0_x64_en-US.msi) | `.msi` | Alternative for IT / managed deployments |

> Intel macOS (`x86_64`) and Linux builds are not currently published.

Browse all previous versions on the [Releases](https://github.com/deanufriana/relay-pos-releases/releases) page, or see what changed in [CHANGELOG.md](CHANGELOG.md).

---

## Installation

### macOS (Apple Silicon)

1. Download `RelayPOS_<version>_aarch64.dmg`.
2. Open the `.dmg` file and drag **RelayPOS** into your **Applications** folder.
3. Launch **RelayPOS** from Applications.

<details>
<summary>If macOS Gatekeeper blocks the app on first launch</summary>

Right-click **RelayPOS.app** → **Open** → confirm **Open**, or run:

```bash
xattr -cr /Applications/RelayPOS.app
```

</details>

### Windows (x64)

1. Download `RelayPOS_<version>_x64-setup.exe` (recommended) or `RelayPOS_<version>_x64_en-US.msi`.
2. Run the installer and follow the setup prompts.
3. Launch **RelayPOS** from the Start Menu or Desktop shortcut.

<details>
<summary>If Windows SmartScreen shows a warning</summary>

Click **More info** → **Run anyway**.

</details>

---

## Auto-Updates & Verification

RelayPOS uses signed Tauri updates delivered directly from this repository:

- **Updater Manifest:** `https://github.com/deanufriana/relay-pos-releases/releases/latest/download/latest.json`
- **Updater Archives & Signatures:**
  - `RelayPOS.app.tar.gz` / `RelayPOS.app.tar.gz.sig` (`darwin-aarch64`)
  - `RelayPOS_<version>_x64-setup.exe.sig` (`windows-x86_64`)
  - `RelayPOS_<version>_x64_en-US.msi.sig`

Each release asset on GitHub also includes a SHA-256 digest you can compare locally:

```bash
# macOS
shasum -a 256 RelayPOS_*.dmg

# Windows (PowerShell)
Get-FileHash .\RelayPOS_* -Algorithm SHA256
```

---

## Support & Feedback

- **Bug Reports:** [Open a Bug Report](https://github.com/deanufriana/relay-pos-releases/issues/new?template=bug_report.yml)
- **Feature Requests:** [Submit a Feature Request](https://github.com/deanufriana/relay-pos-releases/issues/new?template=feature_request.yml)
- **Security Issues:** See [SECURITY.md](SECURITY.md) before reporting vulnerabilities.
- **Changelog:** See [CHANGELOG.md](CHANGELOG.md) for version history.