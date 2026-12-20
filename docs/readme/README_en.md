<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="DEI 3C | Reboot Master" width="300" />
</a>

<h1>Reboot Master</h1>

<p>Windows power and boot utility: restart into BIOS/UEFI, one-time Safe Mode and Clean Boot</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <a href="README_zh-CN.md">简体中文</a> ·
  <strong>English</strong>
</p>

<p>
  <a href="https://github.com/robert820/reboot_master/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/reboot_master?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> This software is proprietary freeware. See [LICENSE](../../LICENSE) for terms.

## Key Features

- **One-click BIOS/UEFI entry**: No more mashing Del or F2 at the right moment; useful with Fast Boot or wireless keyboards.
- **One-time Safe Mode boot**: Built-in BCD auto-recovery; choose Minimal or Safe Mode with Networking, and the next boot returns to normal mode automatically.
- **Clean Boot**: Disables only non-Microsoft third-party services and startup items; original settings are backed up first without overwriting an existing backup and can be restored in one click. Automatically disabled in WinPE.
- **Dual power card with native power API**: Restart expands into advanced options while Safe Shutdown is one click; native Windows power-control APIs are preferred.
- **Portable and offline**: A single 8.96 MB file with no resident service; it only contacts GitHub when checking for updates and collects no personal data.

## Download & Verification

Visit [GitHub Releases](https://github.com/robert820/reboot_master/releases/latest) to download the latest version and view release notes.

| File | Size | VirusTotal |
| --- | --- | --- |
| `RebootMaster-v1.0.1.exe` | `8.96 MB` | [VirusTotal](https://www.virustotal.com/gui/file/05a8ef9367faa8df9b3cdafbbe6e14fbf0696023c47b9b3f46aa7b1c1992201f) |

<details><summary><strong>SHA-256 Hash and Verification Command</strong></summary>

`05a8ef9367faa8df9b3cdafbbe6e14fbf0696023c47b9b3f46aa7b1c1992201f`

```powershell
certutil -hashfile RebootMaster-v1.0.1.exe SHA256
```

</details>

## System Requirements

| OS (64-bit) | What was tested |
| --- | --- |
| Windows 10 | Safe Mode round trip, launch and Clean Boot |
| Windows 11 / 8.1 / 8 | Launch and Clean Boot enable, reboot, restore; Safe Mode not tested |
| Windows PE | Offline 0x7B repair (tested on the 2026-11 build) |

Administrator privileges required. The executable is a single 32-bit program; 32-bit Windows and Windows 7 are not yet fully tested.

## Support & Official Page

- DEI 3C official blog (overview, guides and updates): [blog.dei3c.com](https://blog.dei3c.com/2026/09/reboot-master.html)
- Downloads and release notes: [GitHub Releases](https://github.com/robert820/reboot_master/releases/latest)
- Issues: [GitHub Issues](https://github.com/robert820/reboot_master/issues)

## License & Third-Party Notices

- License: [LICENSE](../../LICENSE)
- Third-Party Notices: [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
