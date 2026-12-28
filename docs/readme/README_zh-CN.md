<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | 重启大师 (Reboot Master)" width="300" />
</a>

<h1>重启大师 (Reboot Master)</h1>

<p>Windows 电源与开机管理工具：重启进 BIOS／UEFI、一次性安全模式与干净开机</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <strong>简体中文</strong> ·
  <a href="README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/reboot_master/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/reboot_master?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本软件为闭源免费软件（Freeware），授权条款请见 [LICENSE](../../LICENSE)。

## 主要功能

- **一键直达 BIOS／UEFI**：免连打 Del 或 F2 抓时机，适合打开 Fast Boot 或使用无线键盘的主机。
- **一次性安全模式引导**：内置 BCD 自动复原机制，可选「最小化安全模式」或「含网络功能的安全模式」，修复后下次开机自动恢复正常模式。
- **干净开机（Clean Boot）**：只停用非 Microsoft 的第三方服务与启动项；激活前自动备份原始设置且不覆盖既有备份，可一键恢复，WinPE 环境自动停用此功能。
- **双动电源卡与原生电源 API**：「重新启动」可展开高端选项，「安全关机」一键直达；优先调用 Windows 原生电源控制 API。
- **绿色脱机**：单一文件 8.96 MB、不安装常驻服务；仅在检查更新时连接 GitHub，不收集个人数据。

## 下载与验证

前往 [GitHub Releases](https://github.com/robert820/reboot_master/releases/latest) 下载最新版本与查看更新记录。

| 文件 | 大小 | VirusTotal |
| --- | --- | --- |
| `RebootMaster-v1.0.2.exe` | `8.96 MB` | [VirusTotal](https://www.virustotal.com/gui/file/bdea8e614d0916113d01f59ec0a51b361776573d7549e8f4804336a9a548e30d) |

<details><summary><strong>SHA-256 哈希值与验证指令</strong></summary>

`bdea8e614d0916113d01f59ec0a51b361776573d7549e8f4804336a9a548e30d`

```powershell
certutil -hashfile RebootMaster-v1.0.2.exe SHA256
```

</details>

## 系统需求

| 操作系统 | 实测范围 |
| --- | --- |
| Windows 11（64 位） | 安全模式往返（v1.0.2）、启动与干净开机（启用→重启→还原） |
| Windows 10（64 与 32 位） | 安全模式往返（32 位为 v1.0.2 实测）、PE 启动、启动与干净开机 |
| Windows 8.1 / 8（64 与 32 位） | 安全模式往返（v1.0.2）、启动与干净开机（64 位实测） |
| Windows 7 SP1（64 与 32 位） | 启动与关闭（v1.0.2 实测正常，退出码 0）；32 位已验证进入安全模式并返回 Normal boot（桌面自动登录后清理标记时序未复测）；64 位测试快照重启会进启动修复，未列入往返通过 |
| Windows PE | 离线 0x7B 修复（2026-11 版本实测） |

需管理员权限。执行档为单一 32 位免安装程序。

## 支持与官方专页

- DEI 3C 官方博客（介绍、教程与更新）：[blog.dei3c.com](https://blog.dei3c.com/2026/09/reboot-master.html)
- 下载与更新记录：[GitHub Releases](https://github.com/robert820/reboot_master/releases/latest)
- 问题反馈与建议：[GitHub Issues](https://github.com/robert820/reboot_master/issues)

## 授权与第三方声明

- 授权条款：[LICENSE](../../LICENSE)
- 第三方组件授权声明：[THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
