# MD_Reader

繁體中文 | [English](README.en.md)

> If your Agent write a lot of .md documents that reader is helpful.

一個 **預設唯讀** 的 Markdown 桌面閱讀器。AI Agent、筆記或專案文件產生了一大堆 `.md` 檔時，可以匯入整個資料夾，用左側檔案樹快速翻閱，不怕不小心改到內容。

使用 Electron 製作，目前支援 Windows。

目前版本：**v1.0.0**

![編輯模式：左邊原文，右邊即時預覽](docs/screenshot.png)

## 功能

- **開啟檔案或資料夾**：可以選擇單一或多個 `.md` 檔，也可以匯入整個資料夾，左側會依照原本的結構顯示檔案樹
- **預設唯讀**：每份文件打開時都是鎖定狀態，需要手動解鎖並確認才能編輯
- **即時預覽編輯**：解鎖後左邊是原文、右邊即時預覽，`Ctrl+S` 直接存回原檔
- **未儲存提醒**：修改過的檔案在檔案樹中會標上黃點，關閉視窗時也會提醒
- **檔名搜尋**：快速篩選檔案樹中的文件
- **本頁目錄**：寬螢幕時右側自動顯示文件的標題目錄，點擊即可跳轉
- **連結與圖片**：
  - 文件內連到其他 `.md` 的相對連結，點擊會直接在閱讀器中切換
  - 相對路徑的本機圖片會正常顯示
  - 外部網址用系統預設瀏覽器開啟
- **拖放開啟**：把檔案或資料夾直接拖進視窗
- **記住上次的資料夾**：下次開啟時自動載入，並優先打開 `README.md`
- **自動略過**：匯入資料夾時會跳過 `node_modules`、`.git`、`dist` 等資料夾

## 下載與使用

到 [Releases](https://github.com/smashcldew/MD_Reader/releases) 頁面下載最新的 `MD-Reader-Portable-x.x.x.exe`，雙擊即可執行，不需要安裝。

> 程式沒有程式碼簽章，第一次執行時 Windows 可能跳出 SmartScreen 警告，按「其他資訊 → 仍要執行」即可。

## 快捷鍵

| 動作 | 按鍵 |
| --- | --- |
| 開啟檔案 | `Ctrl+O` |
| 匯入資料夾 | `Ctrl+Shift+O` |
| 解鎖 / 鎖定編輯 | `Ctrl+E` |
| 儲存 | `Ctrl+S` |
| 搜尋檔名 | `Ctrl+P` |
| 顯示 / 隱藏側欄 | `Ctrl+B` |
| 從磁碟重新載入 | `F5` |
| 放大 / 縮小 / 實際大小 | `Ctrl+=` / `Ctrl+-` / `Ctrl+0` |

## 從原始碼執行

需要先安裝 [Node.js](https://nodejs.org/)（建議 LTS 版本）與 [Git](https://git-scm.com/)。

```bash
git clone https://github.com/smashcldew/MD_Reader.git
cd MD_Reader
npm install
npm start
```

沒有 Git 的話，也可以在 repo 頁面按 **Code → Download ZIP**，解壓縮後在資料夾中執行 `npm install` 與 `npm start`。

## 自己打包

```bash
npm run dist
```

完成後會在 `dist/` 產生：

- `MD-Reader-Setup-x.x.x.exe`：安裝版，會註冊 `.md` 檔案關聯，之後雙擊 `.md` 就會用本程式開啟
- `MD-Reader-Portable-x.x.x.exe`：免安裝版

> 安裝版需要在 Windows 上打包。

## 專案結構

```
MD_Reader
├─ main.js            # 主程序：視窗、選單、檔案讀寫、檔案關聯
├─ preload.js         # 主程序與介面之間的安全橋接
├─ package.json       # 相依套件與打包設定
└─ renderer/
   ├─ index.html      # 介面
   ├─ renderer.js     # 介面邏輯：檔案樹、渲染、編輯
   └─ style.css       # 樣式
```

## 使用的套件

- [Electron](https://www.electronjs.org/)：桌面應用程式框架
- [marked](https://marked.js.org/)：Markdown 解析
- [DOMPurify](https://github.com/cure53/DOMPurify)：過濾 HTML，避免文件中的惡意程式碼執行
- [electron-builder](https://www.electron.build/)：打包成 exe

## 授權

[MIT License](LICENSE) © 2026 cldew
