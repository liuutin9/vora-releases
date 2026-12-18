# Vora

現代化 Windows 11 暗色玻璃風格的 SSH / SFTP 終端機工具，專注於流暢的多工作站連線體驗與遠端檔案編輯工作流。

## 下載與安裝

### 方式一：PowerShell 一鍵安裝（推薦，免警告）

開啟 Windows PowerShell，貼上以下指令並按 Enter，會自動下載最新版並啟動安裝程式：

```powershell
$u = ((irm [https://github.com/liuutin9/vora-releases/releases/latest/download/latest.json).platforms.PSObject.Properties](https://github.com/liuutin9/vora-releases/releases/latest/download/latest.json).platforms.PSObject.Properties) | Select-Object -First 1).Value.url; $f = "$env:TEMP\Vora-setup.exe"; iwr $u -OutFile $f; Start-Process $f
```

### 方式二：手動下載安裝檔

1. 前往右側 [**Releases**](https://github.com/liuutin9/vora-releases/releases/latest) 下載最新版本的 `Vora_x.x.x_x64-setup.exe`。
2. 執行安裝檔完成安裝。
   > **首次安裝提示**：由於目前為獨立開發版本（尚未加入商業程式碼簽章），瀏覽器下載或 Windows SmartScreen 可能會跳出未知發行者提示，點選 **保留（Keep anyway）** 與 **其他資訊 → 仍要執行** 即可。

### 自動更新

安裝完成後，當有新版本發佈時，Vora 右上角會自動提示更新，點擊即可背景下載並重啟套用。

## 主要功能

- **多工作站 SSH 與本機終端機**：支援 SSH 連線管理、Windows PowerShell 與 WSL，支援分頁拖曳排序、輸入 `exit` 自動關閉，以及關閉分頁／視窗前的防呆確認。
- **高穩定性終端機體驗**：內建大量輸出節流防崩潰保護，程式進入無窮迴圈時仍保持流暢並可隨時 `Ctrl + C` 中斷；支援平滑滾動、OSC 52（`tmux` / Claude Code / Neovim 剪貼簿同步）。
- **完整 SFTP 檔案瀏覽與拖曳傳輸**：登入 SSH 後自動掛載遠端目錄，支援路徑列直接跳轉、從檔案總管拖曳檔案或整個資料夾上傳、單檔／整資料夾下載與遞迴刪除，並於底部顯示獨立進度條與取消按鈕。
- **遠端檔案即點即編、存檔自動同步**：雙擊遠端檔案會自動下載並以指定軟體開啟，存檔後即時回傳覆蓋遠端檔案。
- **自訂檔案開啟規則與密碼記憶**：點擊右上角設定（齒輪圖示），可依副檔名指定使用 VS Code、系統預設程式或本機執行檔開啟，並可開關「記住 SSH 密碼」與保存天數。
- **MultiExec 與 X11 Forwarding**：一鍵開啟多分頁同步輸入（MultiExec）；內建 X11 Server（VcXsrv），開箱即用免額外安裝，啟動時自動拉起並支援 GUI 轉發。
- **常用指令巨集**：內建巨集面板，一鍵發送常用監控或維運指令。
- **自動連線 SFTP 檔案瀏覽器**：登入 SSH 後自動掛載遠端目錄，支援路徑列直接跳轉、檔案總管式 `Ctrl / Shift` 多選批次下載與刪除、拖曳上傳、建立資料夾、重新命名，以及 SFTP 單獨斷線重連。

## 快捷鍵與操作

| 操作 | 說明 |
| :--- | :--- |
| `Ctrl + C` | 有選取文字時直接複製；無選取時發送中斷訊號（SIGINT） |
| `Ctrl + Shift + C` / `V` | 複製終端機選取文字／貼上文字至終端機 |
| 終端機按右鍵 | 直接從剪貼簿貼上 |
| `Ctrl + 左鍵` 點擊網址 | 以 Windows 預設瀏覽器開啟終端機中的連結 |
| 拖曳上方分頁 / 點 `X` 或中鍵 | 重新排序分頁／關閉分頁（附確認視窗） |
| 雙擊工作階段 | 開啟 SSH 連線或本機終端機 |
| 雙擊 SFTP 檔案 | 依設定程式開啟編輯（存檔自動回傳） |
| 拖曳本機檔案或資料夾至 SFTP | 直接上傳至目前遠端目錄 |
| 工作階段右側 `⋮` | 連線、編輯 SSH 設定或刪除工作階段 |
| SFTP 項目按右鍵 | 開啟／編輯、下載檔案或資料夾、複製完整路徑、重新命名、刪除 |
| SFTP `Ctrl` / `Shift` 點擊、`Ctrl + A`、`Delete` | 多選項目進行批次下載、複製路徑或刪除 |

## 系統需求

- Windows 11 / Windows 10（64-bit）
- Microsoft Edge WebView2 Runtime（Windows 11 已內建）
- 若要使用 VS Code 編輯遠端檔案，請確認本機已安裝 VS Code 並加入 `PATH`
