# WxArc — Archivieren, wie es sein sollte

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

Ein plattformübergreifendes Archivwerkzeug, gebaut für den Desktop. Dreizehn Formate öffnen sich auf Zuruf — ZIP, RAR (RAR4 & RAR5), 7Z, die ganze TAR-Familie, GZ/BZ2/XZ/ZST-Streams, sogar macOS-PKG-Installer — und ZIP, 7Z sowie vier TAR-basierte Formate sind einen Schritt entfernt, wenn es ans Packen geht.

Jedes Archiv entfaltet sich als klarer Dateibaum: Ordner anhaken, und der ganze Teilbaum kommt mit; ein Stichwort eintippen, und aus tausenden Einträgen bleibt genau der eine. AES-256-Archive öffnen sich reibungslos — ein vertipptes Passwort wird einfach nochmal abgefragt. Altmodische GBK-Dateinamen werden wieder lesbar, Pfad-Traversierungs-Angriffe (Zip Slip) werden still blockiert. Cleveres Entpacken hält deine Ordner aufgeräumt, schwere Jobs laufen lautlos im Hintergrund. 42 Designs, Rechtsklick überall.

Mit Rust gebaut — schnell, solide, elegant. Archivieren, einfach gemacht.

## Herunterladen

- [Dokumentation](https://www.oupula.com/wiki/wxarc.html)
- [Herunterladen](https://www.oupula.com/download/wxarc.html)
- [Änderungsprotokoll](https://github.com/oupula/wxarc/releases)
- [Produkte](https://www.oupula.com/products.html)

## Online-Installation (empfohlen) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- Laufzeit-Abhängigkeit: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Anleitung zur manuellen Installation

- **wxrt-common** → `wxrt-common_*` packages (Laufzeit-Abhängigkeit)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Inhalt
| Kapitel | Themen |
|---|---|
| Kapitel 1 Einführung und Schnellstart | Funktionen, Systemvoraussetzungen, Installation, erster Start |
| Kapitel 2 Benutzeroberfläche im Überblick | Fensterlayout, Titelleiste, Menüs, Symbolleiste, Dateitabelle, Statusleiste |
| Kapitel 3 Archive öffnen und durchsuchen | Öffnen, Baumnavigation, Dateien auswählen, Suche, Sortierung, Archivinfo |
| Kapitel 4 Entpacken | Umfang, Entpacken-Dialog, Passwörter, Konflikte, Entpacken als Administrator, Fehler |
| Kapitel 5 Komprimieren | Neues-Archiv-Dialog, Quellen, Formate und Stufen, Verschlüsselung |
| Kapitel 6 Dateien zu einem Archiv hinzufügen | Dateien/Ordner hinzufügen, ausstehende Einträge, Speichern |
| Kapitel 7 Unterstützte Formate | Entpackformate, Komprimierformate, Verschlüsselung und Kodierungen, bekannte Einschränkungen |
| Kapitel 8 Einstellungen und Personalisierung | Design-Einstellungen, Systemintegration, Hintergrundbild, Sprache, eigene Designs, Tastenbelegung |
| Kapitel 9 Tastenkürzel und Befehlszeile | Standard-Tastenkürzel, CLI-Argumente |
| Kapitel 10 Konfigurationsdateien | Ein Rundgang durch das Verzeichnis `~/.wxarc/` |
| Kapitel 11 Fehlerbehebung | FAQ und bekannte Probleme |

---

© 2009–2026 Oupula Tech · Alle Rechte vorbehalten

[Produkte](https://www.oupula.com/products.html) · [Nutzungsbedingungen](https://www.oupula.com/terms.html) · [Datenschutz](https://www.oupula.com/privacy.html)
