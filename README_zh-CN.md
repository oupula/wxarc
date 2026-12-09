# WxArc — 压缩解压，本该如此简单

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

一款为桌面而生的跨平台压缩解压工具。ZIP、RAR（RAR4/RAR5）、7Z、TAR 全家桶、GZ/BZ2/XZ/ZST，乃至 macOS PKG 安装包——13 种格式，打开即解；ZIP、7Z 与四种 TAR 压缩流，多文件多文件夹一次打包。分卷 RAR、加密表头，一样从容。

压缩包里的世界，WxArc 用一棵清晰的文件树为你呈现：勾选文件夹即选中整棵子树，想解什么，勾什么；输入关键词，千个条目瞬间定位。AES-256 加密包从容打开，密码错了自动重试；老 ZIP 的 GBK 乱码文件名自动还原；路径穿越攻击被悄然拦截。解压智能落位——单顶层目录直接解到当前位置，否则自动创建包名子目录，桌面永远整洁；任务后台静默运行，界面永不卡顿，进度与当前文件一目了然。42 套主题暗亮随心，字体字号自由调节，文件管理器右键直达。

Oupula Tech 出品，Rust 打造，Linux、Windows、macOS 全平台相伴。快、稳、优雅——压缩这件事，从此简单。

## 下载

- [帮助文档](https://www.oupula.com/wiki/wxarc.html)
- [下载](https://www.oupula.com/download/wxarc.html)
- [更新日志](https://github.com/oupula/wxarc/releases)
- [产品中心](https://www.oupula.com/products.html)

## 在线安装（推荐） — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- 依赖组件: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## 手动安装说明

- **wxrt-common** → `wxrt-common_*` packages (依赖组件)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## 目录
| 章节 | 内容 |
|---|---|
| 第 1 章 产品简介与快速上手 | 功能特性、系统要求、安装、首次启动 |
| 第 2 章 界面概览 | 窗口布局、标题栏、菜单栏、工具栏、文件表、状态栏 |
| 第 3 章 打开与浏览压缩包 | 打开方式、树形浏览、选择文件、搜索、排序、压缩包信息 |
| 第 4 章 解压 | 解压范围、解压对话框、密码、冲突处理、管理员解压、失败清单 |
| 第 5 章 压缩 | 新建压缩文件对话框、源管理、格式与级别、加密 |
| 第 6 章 添加文件到已有压缩包 | 添加文件/文件夹、待添加列表、保存 |
| 第 7 章 支持格式一览 | 解压格式总表、压缩格式、加密与编码、已知限制 |
| 第 8 章 设置与个性化 | 主题偏好、系统集成、背景图片、语言、自定义主题、键位映射 |
| 第 9 章 快捷键与命令行 | 默认键位表、命令行参数 |
| 第 10 章 配置文件说明 | `~/.wxarc/` 配置目录全景 |
| 第 11 章 常见问题 | 常见问题与已知问题 |

---

© 2009–2026 Oupula Tech · 版权所有

[产品中心](https://www.oupula.com/products.html) · [服务条款](https://www.oupula.com/terms.html) · [隐私政策](https://www.oupula.com/privacy.html)
