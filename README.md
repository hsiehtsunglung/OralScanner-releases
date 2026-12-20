# OralScanner Windows x64

**僅供牙模測試，請勿用於人體。**

[前往最新正式版下載](https://github.com/hsiehtsunglung/OralScanner-releases/releases/latest)

1. 在 Assets 下載檔名為 `OralScanner_Setup_版本號.exe` 的安裝程式。手動安裝只需要這個檔案。
2. 保持網路連線並執行安裝程式。程式會先檢查 NVIDIA 獨立顯示卡，再下載相容的執行環境，安裝到 `C:\OralScanner`。若該目錄已存在，請先備份並保留原有資料。
3. 開啟 `C:\OralScanner\OralScanner.exe`，在「設定」確認儲存資料夾。後續改版請按「檢查更新」，確認版本後按「立即更新」。

使用手柄需另備相符的驅動程式、SDK 及專用校正資料。試用合成牙模可在安裝目錄執行 `.\OralScanner.exe -m ui --demo`。詳細步驟見安裝資料夾內的「安裝與使用說明.html」。

此儲存庫只用於發布。`latest.json` 供程式核對同一版本的安裝檔與簽章。GitHub 自動產生的 Source code 壓縮檔只含此發布庫的說明文件。
