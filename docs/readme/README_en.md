<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="DEI 3C | Reboot Master" width="300" />
</a>

<h1>Reboot Master</h1>

<p>Windows boot repair, BCD backup/restore, and boot menu management utility</p>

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
- **Portable and offline**: A single 6.63 MB file with no resident service; it only contacts GitHub when checking for updates and collects no personal data.

## Download & Verification

Visit [GitHub Releases](https://github.com/robert820/reboot_master/releases/latest) to download the latest version and view release notes.

| File | Size | VirusTotal |
| --- | --- | --- |
| `RebootMaster.exe` | `6.63 MB` | [VirusTotal](https://www.virustotal.com/gui/file/c6601ba4296a277e31044925b3e08ae2b3b87ff690d4dbbaa0fe4b069443cf5d) |

<details><summary><strong>SHA-256 Hash and Verification Command</strong></summary>

`c6601ba4296a277e31044925b3e08ae2b3b87ff690d4dbbaa0fe4b069443cf5d`

```powershell
certutil -hashfile RebootMaster.exe SHA256
```

</details>

## System Requirements

| OS | Support | Notes |
| --- | --- | --- |
| Windows 11 / 10 (64-bit / 32-bit) | Full Support | Administrator privileges required |
| Windows 7 SP1 | Full Support | Portable single executable |
| Windows PE | Full Support | Supports offline system repair |

## Support & Official Page

- DEI 3C official blog (overview, guides and updates): [blog.dei3c.com](https://blog.dei3c.com/2026/09/reboot-master.html)
- Downloads and release notes: [GitHub Releases](https://github.com/robert820/reboot_master/releases/latest)
- Issues: [GitHub Issues](https://github.com/robert820/reboot_master/issues)

## License & Third-Party Notices

- License: [LICENSE](../../LICENSE)
- Third-Party Notices: [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
