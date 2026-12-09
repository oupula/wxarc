# WxArc — Archiving, the way it should be

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

A cross-platform archive tool built for the desktop. Thirteen formats open right up — ZIP, RAR (RAR4 & RAR5), 7Z, the whole TAR family, GZ/BZ2/XZ/ZST streams, even macOS PKG installers — while ZIP, 7Z and four TAR-based formats are one step away when it's time to pack.

Every archive unfolds into a clear file tree: check a folder and the entire subtree comes with it; type a keyword and a thousand entries narrow to the one you want. AES-256 archives open without friction — a mistyped password simply asks again. Legacy GBK filenames are restored to readable text, and path-traversal (Zip Slip) attacks are quietly blocked. Smart extraction keeps your folders tidy, heavy jobs run silently in the background, and 42 themes make the interface yours. Right-click integration, everywhere.

Built with Rust — fast, solid, elegant. Archiving, made simple.

## Download

- [Documentation](https://www.oupula.com/wiki/wxarc.html)
- [Download](https://www.oupula.com/download/wxarc.html)
- [Changelog](https://github.com/oupula/wxarc/releases)
- [Products](https://www.oupula.com/products.html)

## Online Install (Recommended) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- Runtime dependency: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Manual installation

- **wxrt-common** → `wxrt-common_*` packages (Runtime dependency)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Contents
| Chapter | Topics |
|---|---|
| Chapter 1 Introduction and Quick Start | Features, system requirements, installation, first launch |
| Chapter 2 Interface Overview | Window layout, title bar, menus, toolbar, file table, status bar |
| Chapter 3 Opening and Browsing Archives | Opening, tree navigation, selecting files, search, sorting, archive info |
| Chapter 4 Extracting | Scope, extract dialog, passwords, conflicts, admin extraction, failures |
| Chapter 5 Compressing | New Archive dialog, sources, formats and levels, encryption |
| Chapter 6 Adding Files to an Archive | Adding files/folders, pending list, saving |
| Chapter 7 Supported Formats | Extraction formats, compression formats, encryption and encodings, known limits |
| Chapter 8 Settings and Personalization | Theme preferences, system integration, background image, language, custom themes, keymap |
| Chapter 9 Shortcuts and Command Line | Default key table, CLI arguments |
| Chapter 10 Configuration Files | A tour of the `~/.wxarc/` directory |
| Chapter 11 Troubleshooting | FAQ and known issues |

---

© 2009–2026 Oupula Tech · All Rights Reserved

[Products](https://www.oupula.com/products.html) · [Terms of Service](https://www.oupula.com/terms.html) · [Privacy Policy](https://www.oupula.com/privacy.html)
