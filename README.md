# 📂 Live Folder Monitor

![OS](https://img.shields.io/badge/OS-Windows-blue?style=flat-square&logo=windows)
![Language](https://img.shields.io/badge/Language-AutoHotkey_v2-green?style=flat-square&logo=autohotkey)
![Locale](https://img.shields.io/badge/Locale-20_Languages-orange?style=flat-square)
![License](https://img.shields.io/badge/License-PolyForm--NC_1.0.0-red?style=flat-square)
![Latest Release](https://img.shields.io/github/v/release/ArtLife-Software/Live_Folder_Monitor?style=flat-square&color=blue)
![Downloads](https://img.shields.io/github/downloads/ArtLife-Software/Live_Folder_Monitor/total?style=flat-square&logo=github)

**Live Folder Monitor** 是一款即時資料夾監控工具，以 AutoHotkey v2 開發。它會定期掃描本地或網路路徑（UNC）中的檔案，記錄新增、修改與刪除，並提供日誌管理與即時通知，適合開發人員或需要追蹤檔案變動的使用者。介面支援 20 種語言。

## ✨ 核心特色

  * **多路徑監控**：可同時監控多個資料夾，每個路徑可各自設定是否包含子資料夾；加入路徑時會提醒範圍重疊。
  * **網路路徑支援**：支援 UNC 路徑（如 `\\Server\Folder`）；FTP、WebDAV 可先用 rclone 掛載後監控（見下方說明）。
  * **斷線防護**：網路中斷、隨身碟拔除或 rclone 掛載點暫時無回應時，不會誤報整批「刪除」；暫時無法存取的路徑也不會從設定中消失。
  * **離線變動偵測**：開啟「結束時保存監控路徑檔案狀態」後，下次啟動會找出程式關閉期間的檔案異動。快照每 60 秒自動保存，程式意外關閉也不會重複記錄。
  * **自訂掃描頻率**：掃描間隔可設定為 1 至 3600 秒。
  * **暫停／繼續監控**：從系統匣選單隨時暫停，繼續時立即補掃一次。
  * **視覺化日誌與通知**：
      * ListView 即時顯示變動，並自動產生每日日誌檔。
      * Toast 通知視窗淡入、閃爍提示後自動關閉，同時只保留一個。
  * **右鍵功能表**：在日誌清單上可直接開啟檔案、定位資料夾、複製檔案、查看屬性或刪除檔案。
      * 本機磁碟會移至資源回收桶；網路路徑、掛載磁碟與隨身碟沒有回收桶，刪除前會明確警告為永久刪除。
  * **多國語言**：內建 20 種語言，第一次執行依 Windows 顯示語言自動選擇，系統匣選單可隨時切換並立即生效。
  * **系統匣常駐**：可設定啟動時只顯示系統匣圖示；關閉視窗只會隱藏，不會結束程式。
  * **檢查更新**：啟動後會在背景檢查 GitHub 上的新版本，有更新才會提示。

## 🚀 快速開始

### 1\. 安裝與執行

  * **執行檔**：從 [Releases](https://github.com/ArtLife-Software/Live_Folder_Monitor/releases/latest) 下載最新版本，解壓縮後執行 `Live_Folder_Monitor.exe`。
  * **原始碼**：安裝 [AutoHotkey v2](https://www.autohotkey.com/) 後，直接執行 `.ahk` 檔。
  * 請保留 `Language` 資料夾與主程式放在一起；找不到語言檔時，程式會改用內建英文。

### 2\. 基本操作

1.  點擊 **⚙️ 管理監控路徑**：用「選取路徑」或「輸入路徑」新增要監控的資料夾，勾選要啟用的項目。
2.  點擊 **⏱️ 設定掃描頻率**：調整掃描間隔。
3.  主視窗的勾選框：
      * **📌 最上層顯示**：將視窗置頂，方便隨時觀察日誌。
      * **💾 結束時保存監控路徑檔案狀態**：啟用離線變動偵測。
      * **⬇️ 啟動時隱藏至系統匣**：開機啟動時不打擾，只顯示系統匣圖示。
      * **🛡️ 以系統管理員身分執行**：需要監控受保護的資料夾時才勾選，重新啟動後生效。
4.  **右鍵功能表**：在日誌清單上按右鍵，可直接對檔案操作。
5.  **系統匣選單**：單擊系統匣圖示開啟主視窗；右鍵可暫停監控、切換語言、查看使用說明、分享或檢查更新。

### 3\. 命令列參數

| 參數 | 說明 |
| --- | --- |
| `/tray` | 本次啟動只顯示系統匣圖示，適合放在開機啟動的捷徑 |

## 🌐 監控 FTP、WebDAV

程式透過 Windows 檔案系統掃描資料夾，因此只要先把 FTP 或 WebDAV 掛載成磁碟機或資料夾，就能直接監控，不需要另外設定。建議使用 [rclone](https://rclone.org/)（需安裝 [WinFsp](https://winfsp.dev/)）：

```bat
rclone mount ftp_remote:/data    X: --dir-cache-time 15s
rclone mount webdav_remote:/data Y: --dir-cache-time 15s
```

  * **目錄快取**：rclone 預設快取目錄清單 5 分鐘，請用 `--dir-cache-time` 縮短，否則變動會延遲偵測；遞迴監控大型目錄時，建議把掃描間隔拉長到 30～60 秒。
  * **權限**：若勾選「以系統管理員身分執行」，一般權限下掛載的磁碟機代號可能看不到，請讓 rclone 以相同權限執行，或掛載到資料夾路徑。
  * **刪除**：掛載磁碟沒有資源回收桶，從右鍵功能表刪除的檔案無法復原。

## 🗣️ 多國語言

內建語言：正體中文、简体中文、日本語、한국어、Bahasa Indonesia、Filipino、Tiếng Việt、ไทย、Bahasa Melayu、हिन्दी、Türkçe、English、Español、Français、Русский、Português (Brasil)、Deutsch、Italiano、Polski、Українська。

  * 語言檔位於 `Language\<語言代碼>.ini`（UTF-8），格式與 Right Click Scroll 相同。
  * **新增語言**：複製 `en.ini`，改名為新的語言代碼（例如 `es-mx.ini`），修改 `[Language]` 區段的 `Name` 並翻譯 `[Strings]`，重新啟動後就會出現在語言選單。
  * 語言檔缺少的字串會自動以英文補上，並標記 `[auto-filled from built-in English]`，方便翻譯者找出未翻譯的項目。
  * 翻譯時請保留 `\n`（換行）與 `{1}`、`{2}`（程式填入的數值）。

## 📂 檔案說明

  * `Live_Folder_Monitor.exe`：主程式。
  * `Language/`：語言檔資料夾。
  * `Live_Folder_Monitor_License.txt`：授權協議（英文原文）；`_zh`、`_zh-cn` 為正體、簡體中文參考譯文。

以下檔案由程式自動建立。程式資料夾可寫入時存放在程式資料夾；否則（例如安裝在 `Program Files`）改存 `%AppData%\Live Folder Monitor`：

  * `Live_Folder_Monitor_Settings.ini`：監控清單與偏好設定。
  * `Snapshots.dat`：檔案快照（開啟離線偵測時）。
  * `Language/Apply/current.ini`：目前選擇的語言。
  * `Logs/`：每日監控記錄（`yyyy_MM_dd.txt`）；寫入快照失敗時另存 `Error.txt`。

## 📝 更新紀錄

### 2.2.0（2026/12/03）
  * 新增多國語言（20 種），依 Windows 顯示語言自動選擇，可即時切換。
  * 系統匣選單改版並分組；新增暫停／繼續監控、使用說明、分享、贊助與檢查更新。
  * 主視窗依翻譯文字長度自動排版。
  * 啟動時暫時無法存取的路徑不再從設定中消失；啟動後立即完成離線比對。
  * 掃描中途斷線不再誤報大量刪除；修正設定變更與背景掃描同時進行時的快照錯亂。
  * 快照改為原子寫入並定期保存；通知視窗自動關閉；日誌批次寫入並限制清單筆數。
  * 改為選用系統管理員權限；新增「啟動時隱藏至系統匣」與 `/tray` 參數。
  * 不支援資源回收桶的位置改為永久刪除警告；掃描頻率加入輸入驗證。

## 🛠 開發環境

  * **語言**：AutoHotkey v2.0
  * **平台**：Windows 10 / 11 (x64)
  * **授權**：PolyForm Noncommercial License 1.0.0

## 👤 關於作者

  * **設計開發**：林彥丞
  * **聯絡信箱**：[lin.yancheng@outlook.com](mailto:lin.yancheng@outlook.com)
  * **GitHub**：[ArtLife-Software](https://github.com/ArtLife-Software)
  * **社群交流**：[O & C VBA研究社 (Facebook)](https://www.facebook.com/groups/vba.club)

-----

*Copyright © 2026 林彥丞. Made with ❤️ in Taiwan (R.O.C)*
