# WxArc — 壓縮解壓，本該如此簡單

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

一款為桌面而生的跨平台壓縮解壓工具。ZIP、RAR（RAR4/RAR5）、7Z、TAR 全家桶、GZ/BZ2/XZ/ZST，乃至 macOS PKG 安裝包——13 種格式，開啟即解；ZIP、7Z 與四種 TAR 壓縮流，多檔案多資料夾一次打包。分卷 RAR、加密表頭，一樣從容。

壓縮檔裡的世界，WxArc 用一棵清晰的檔案樹為你呈現：勾選資料夾即選取整棵子樹，想解什麼，勾什麼；輸入關鍵字，千個項目瞬間定位。AES-256 加密檔從容開啟，密碼輸錯自動重試；舊 ZIP 的 GBK 亂碼檔名自動還原；路徑穿越攻擊被悄然攔截。解壓智慧落位——單一頂層目錄直接解到目前位置，否則自動建立包名子資料夾，桌面永遠整潔；工作在背景靜默執行，介面永不卡頓，進度與目前處理的檔案一目了然。42 套主題暗亮隨心，字型字號自由調節，檔案管理員右鍵直達。

Oupula Tech 出品，Rust 打造，Linux、Windows、macOS 全平台相伴。快、穩、優雅——壓縮這件事，從此簡單。

## 下載

- [幫助文檔](https://www.oupula.com/wiki/wxarc.html)
- [下載](https://www.oupula.com/download/wxarc.html)
- [更新日誌](https://github.com/oupula/wxarc/releases)
- [產品中心](https://www.oupula.com/products.html)

## 線上安裝（推薦） — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- 相依元件: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## 手動安裝說明

- **wxrt-common** → `wxrt-common_*` packages (相依元件)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## 目錄
| 章節 | 內容 |
|---|---|
| 第 1 章 產品簡介與快速上手 | 功能特性、系統需求、安裝、首次啟動 |
| 第 2 章 介面概覽 | 視窗版面配置、標題列、選單列、工具列、檔案表、狀態列 |
| 第 3 章 開啟與瀏覽壓縮檔 | 開啟方式、樹狀瀏覽、選取檔案、搜尋、排序、壓縮檔資訊 |
| 第 4 章 解壓縮 | 解壓縮範圍、解壓縮對話框、密碼、衝突處理、系統管理員解壓縮、失敗清單 |
| 第 5 章 壓縮 | 新增壓縮檔對話框、來源管理、格式與等級、加密 |
| 第 6 章 新增檔案到既有壓縮檔 | 新增檔案/資料夾、待新增清單、儲存 |
| 第 7 章 支援格式一覽 | 解壓縮格式總表、壓縮格式、加密與編碼、已知限制 |
| 第 8 章 設定與個人化 | 主題偏好、系統整合、背景圖片、語言、自訂主題、鍵位映射 |
| 第 9 章 快速鍵與命令列 | 預設鍵位表、命令列參數 |
| 第 10 章 設定檔說明 | `~/.wxarc/` 設定資料夾全景 |
| 第 11 章 常見問題 | 常見問題與已知問題 |

---

© 2009–2026 Oupula Tech · 版權所有

[產品中心](https://www.oupula.com/products.html) · [服務條款](https://www.oupula.com/terms.html) · [隱私政策](https://www.oupula.com/privacy.html)
