# Vora
    
現代化 **Windows 11 與 Linux（Ubuntu）** 暗色玻璃風格的 SSH / SFTP
終端機工具，專注於流暢的多工作站連線體驗與遠端檔案編輯工作流。

## 下載與安裝

### Windows（Windows 11 / Windows 10 64-bit）

#### 方式一：PowerShell 一鍵安裝（推薦，免警告）

開啟 Windows PowerShell，貼上以下指令並按 Enter，會自動下載最新版並啟動安裝程式：

```powershell
$u = ((irm https://api.github.com/repos/liuutin9/vora-releases/releases/latest).assets |
Where-Object { $_.name -like '*_x64-setup.exe' } | Select-Object -First
1).browser_download_url; $f = "$env:TEMP\Vora-setup.exe"; iwr $u -OutFile $f; Start-Process
$f
```

#### 方式二：手動下載安裝檔

1. 前往右側 [**Releases**](https://github.com/liuutin9/vora-releases/releases/latest)
下載最新版本的 `Vora_x.x.x_x64-setup.exe`。
2. 執行安裝檔完成安裝。
 > **首次安裝提示**：由於目前為獨立開發版本（尚未加入商業程式碼簽章），瀏覽器下載或 Windows
 SmartScreen 可能會跳出未知發行者提示，點選 **保留（Keep anyway）** 與 **其他資訊 →
 仍要執行** 即可。

---

### Linux（Ubuntu / Debian 64-bit）

#### 方式一：終端機一鍵安裝 `.deb`（推薦，自動整合桌面選單與 Dock）

開啟終端機，貼上以下指令並按 Enter：

```bash
u=$(curl -fsSL https://api.github.com/repos/liuutin9/vora-releases/releases/latest | grep -oE
'https://[^"]+_amd64\.deb' | head -n 1) && curl -fSL "$u" -o /tmp/vora.deb && sudo apt
install -y /tmp/vora.deb && rm -f /tmp/vora.deb
```

#### 方式二：手動下載 `.deb` 或 `.AppImage`

1. 前往右側 [**Releases**](https://github.com/liuutin9/vora-releases/releases/latest) 下載：
 - **`.deb`（Ubuntu / Debian 推薦）**：下載 `Vora_x.x.x_amd64.deb` 後執行 `sudo apt install
 ./Vora_x.x.x_amd64.deb`。
 - **`.AppImage`（免安裝、跨發行版）**：下載 `Vora_x.x.x_amd64.AppImage` 後執行 `chmod +x
 Vora_x.x.x_amd64.AppImage && ./Vora_x.x.x_amd64.AppImage`（若系統提示缺少 FUSE，可先執行
 `sudo apt install libfuse2t64`）。

> **Linux 顯示排查提醒**：在部分 GPU 驅動環境下若遇到畫面異常（白畫面／黑畫面／破圖），可使用
`WEBKIT_DISABLE_DMABUF_RENDERER=1 vora` 啟動。

---

### 自動更新

安裝完成後，當有新版本發佈時，Vora 右上角會自動提示更新，點擊即可背景下載並重啟套用（Linux 端
`.deb` 安裝版本亦可隨時重跑上方一鍵安裝指令覆蓋升級，設定與連線紀錄會完整保留）。

## 主要功能

- **跨平台多工作站 SSH 與本機終端機**：支援 SSH 連線管理與本機終端機（Windows 支援 PowerShell
/ WSL；Linux 自動讀取 `$SHELL`），支援分頁拖曳排序、輸入 `exit`
自動關閉，以及關閉分頁／視窗前的防呆確認。
- **高穩定性終端機體驗**：內建微軟 `Cascadia Code`
終端機字型與大量輸出節流防崩潰保護，程式進入無窮迴圈時仍保持流暢並可隨時 `Ctrl + C`
中斷；支援平滑滾動、介面縮放比例調整，以及 OSC 52（`tmux` / Claude Code / Neovim
剪貼簿同步）。
- **自動連線 SFTP 檔案瀏覽與拖曳傳輸**：登入 SSH
後自動掛載遠端目錄，支援路徑列直接跳轉、檔案總管式 `Ctrl / Shift`
多選批次下載與遞迴刪除、拖曳本機檔案或整個資料夾上傳、建立資料夾、重新命名、SFTP
單獨斷線重連，並於底部顯示獨立進度條與取消按鈕。
-
**遠端檔案即點即編、存檔自動同步**：雙擊遠端檔案會自動下載並以指定軟體開啟，存檔後即時回傳覆
蓋遠端檔案。
- **自訂檔案開啟規則與密碼記憶**：點擊右上角設定（齒輪圖示），可依副檔名指定使用 VS
Code、系統預設程式或本機執行檔開啟，並可調整介面縮放比例與開關「記住 SSH 密碼」與保存天數。
- **MultiExec 與 X11 Forwarding**：一鍵開啟多分頁同步輸入（MultiExec）；Windows 版內建
**VcXsrv** 開箱即用免額外安裝，Linux 版直接對接原生 **Wayland（XWayland）/ X11**，皆支援遠端
GUI 轉發。
- **常用指令巨集**：內建巨集面板，一鍵發送常用監控或維運指令。

## 快捷鍵與操作

| 操作 | 說明 |
| :--- | :--- |
| `Ctrl + C` | 有選取文字時直接複製；無選取時發送中斷訊號（SIGINT） |
| `Ctrl + Shift + C` / `V` | 複製終端機選取文字／貼上文字至終端機 |
| 終端機按右鍵 | 直接從剪貼簿貼上 |
| `Ctrl + 左鍵` 點擊網址 | 以系統預設瀏覽器開啟終端機中的連結 |
| 拖曳上方分頁 / 點 `X` 或中鍵 | 重新排序分頁／關閉分頁（附確認視窗） |
| 雙擊工作階段 | 開啟 SSH 連線或本機終端機 |
| 雙擊 SFTP 檔案 | 依設定程式開啟編輯（存檔自動回傳） |
| 拖曳本機檔案或資料夾至 SFTP | 直接上傳至目前遠端目錄 |
| 工作階段右側 `⋮` | 連線、編輯 SSH 設定或刪除工作階段 |
| SFTP 項目按右鍵 | 開啟／編輯、下載檔案或資料夾、複製完整路徑、重新命名、刪除 |
| SFTP `Ctrl` / `Shift` 點擊、`Ctrl + A`、`Delete` | 多選項目進行批次下載、複製路徑或刪除 |

## 系統需求

- **Windows**：Windows 11 / Windows 10（64-bit），需 Microsoft Edge WebView2 Runtime（Windows
11 已內建）
- **Linux**：Ubuntu 22.04+ / Debian 12+（64-bit，Wayland 或 X11 桌面環境）
- 若要使用 VS Code 編輯遠端檔案，請確認本機已安裝 VS Code 並加入 `PATH`
