<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | 重啟大師 (Reboot Master)" width="300" />
</a>

<h1>重啟大師 (Reboot Master)</h1>

<p>Windows 電源與開機管理工具：重啟進 BIOS／UEFI、一次性安全模式與乾淨開機</p>

<p>
  <strong>繁體中文</strong> ·
  <a href="docs/readme/README_zh-CN.md">简体中文</a> ·
  <a href="docs/readme/README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/reboot_master/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/reboot_master?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本軟體為閉源免費軟體（Freeware），授權條款請見 [LICENSE](LICENSE)。

## 主要功能

- **一鍵直達 BIOS／UEFI**：免連打 Del 或 F2 抓時機，適合開啟 Fast Boot 或使用無線鍵盤的主機。
- **一次性安全模式引導**：內建 BCD 自動復原機制，可選「最小化安全模式」或「含網路功能的安全模式」，修復後下次開機自動恢復正常模式。
- **乾淨開機（Clean Boot）**：只停用非 Microsoft 的第三方服務與啟動項；啟用前自動備份原始設定且不覆蓋既有備份，可一鍵恢復，WinPE 環境自動停用此功能。
- **雙動電源卡與原生電源 API**：「重新啟動」可展開進階選項，「安全關機」一鍵直達；優先呼叫 Windows 原生電源控制 API。
- **綠色離線**：單一檔案 8.96 MB、不安裝常駐服務；僅在檢查更新時連線 GitHub，不收集個人資料。

## 下載與驗證

前往 [GitHub Releases](https://github.com/robert820/reboot_master/releases/latest) 下載最新版本與查看更新紀錄。

| 檔案 | 大小 | VirusTotal |
| --- | --- | --- |
| `RebootMaster-v1.0.2.exe` | `8.96 MB` | [VirusTotal](https://www.virustotal.com/gui/file/bdea8e614d0916113d01f59ec0a51b361776573d7549e8f4804336a9a548e30d) |

<details><summary><strong>SHA-256 雜湊值與驗證指令</strong></summary>

`bdea8e614d0916113d01f59ec0a51b361776573d7549e8f4804336a9a548e30d`

```powershell
certutil -hashfile RebootMaster-v1.0.2.exe SHA256
```

</details>

> 本執行檔未購買商業 EV 程式碼簽章，部分防毒軟體可能出現啟發式誤報，建議下載後比對上方 SHA-256 雜湊值。

## 系統需求

| 作業系統 | 實測範圍 |
| --- | --- |
| Windows 11（64 位元） | 安全模式往返（v1.0.2）、啟動與乾淨開機（啟用→重開→還原） |
| Windows 10（64 與 32 位元） | 安全模式往返（32 位元為 v1.0.2 實測）、PE 啟動、啟動與乾淨開機 |
| Windows 8.1 / 8（64 與 32 位元） | 安全模式往返（v1.0.2）、啟動與乾淨開機（64 位元實測） |
| Windows 7 SP1（64 與 32 位元） | 啟動與關閉（v1.0.2 實測正常，結束碼 0）；32 位元已驗證進入安全模式並返回 Normal boot（桌面自動登入後清理旗標時序未複測）；64 位元測試快照重啟會進啟動修復，未列入往返通過 |
| Windows PE | 離線 0x7B 修復（2026-11 版本實測） |

需系統管理員權限。執行檔為單一 32 位元免安裝程式。

## 常見問題

<details>
<summary>Windows SmartScreen 顯示「已保護您的電腦」怎麼辦？</summary>

因獨立開發者工具未購買商業 EV 程式碼簽章，首次執行可能觸發 SmartScreen 警告。請點擊「**其他資訊**」→「**仍要執行**」，並確認檔案 SHA-256 與上方驗證表一致。

</details>

## 支援與官方專頁

- DEI 3C 官方部落格（介紹、教學與更新）：[blog.dei3c.com](https://blog.dei3c.com/2026/09/reboot-master.html)
- 下載與更新紀錄：[GitHub Releases](https://github.com/robert820/reboot_master/releases/latest)
- 問題回報與建議：[GitHub Issues](https://github.com/robert820/reboot_master/issues)

## 授權與第三方聲明

- 授權條款：[LICENSE](LICENSE)
- 第三方元件授權聲明：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
