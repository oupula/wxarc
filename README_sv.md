# WxArc — Arkivering, som den borde vara

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

Ett plattformsoberoende arkiveringsverktyg, byggt för skrivbordet. Tretton format öppnas direkt — ZIP, RAR (RAR4 och RAR5), 7Z, hela TAR-familjen, GZ/BZ2/XZ/ZST-strömmar, till och med macOS PKG-installationsprogram — medan ZIP, 7Z och fyra TAR-format ligger ett steg bort när det är dags att packa.

Varje arkiv vecklas ut som ett tydligt filträd: bocka i en mapp och hela underträdet följer med; skriv ett nyckelord och tusen poster krymper till precis den du sökte. AES-256-arkiv öppnas friktionsfritt — ett felstavat lösenord frågas helt enkelt igen. Oläsbara GBK-filnamn blir läsbar text igen, och path traversal-attacker (Zip Slip) blockeras tyst. Smart uppackning håller dina mappar prydliga, tunga jobb arbetar tyst i bakgrunden. 42 teman, högerklicksintegration överallt.

Byggt med Rust — snabbt, stabilt, elegant. Arkivering, enkelt.

## Ladda ner

- [Dokumentation](https://www.oupula.com/wiki/wxarc.html)
- [Ladda ner](https://www.oupula.com/download/wxarc.html)
- [Ändringslogg](https://github.com/oupula/wxarc/releases)
- [Produkter](https://www.oupula.com/products.html)

## Onlineinstallation (rekommenderas) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- Körningsberoende: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Manuell installation

- **wxrt-common** → `wxrt-common_*` packages (Körningsberoende)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Innehåll
| Kapitel | Ämnen |
|---|---|
| Kapitel 1 Introduktion och snabbstart | Funktioner, systemkrav, installation, första start |
| Kapitel 2 Översikt över gränssnittet | Fönsterlayout, namnlist, menyer, verktygsrad, fillista, statusrad |
| Kapitel 3 Öppna och bläddra i arkiv | Öppna, trädnavigation, markera filer, sökning, sortering, arkivinfo |
| Kapitel 4 Uppackning | Omfång, uppackningsdialog, lösenord, konflikter, extrahering som administratör, fel |
| Kapitel 5 Komprimering | Dialogen Nytt arkiv, källor, format och nivåer, kryptering |
| Kapitel 6 Lägga till filer i ett arkiv | Lägga till filer/mappar, väntande poster, spara |
| Kapitel 7 Format som stöds | Uppackningsformat, komprimeringsformat, kryptering och kodningar, kända begränsningar |
| Kapitel 8 Inställningar och anpassning | Temainställningar, systemintegration, bakgrundsbild, språk, egna teman, tangentkarta |
| Kapitel 9 Genvägar och kommandorad | Standardtangenttabell, CLI-argument |
| Kapitel 10 Konfigurationsfiler | En rundtur i katalogen `~/.wxarc/` |
| Kapitel 11 Felsökning | Vanliga frågor och kända problem |

---

© 2009–2026 Oupula Tech · Alla rättigheter förbehållna

[Produkter](https://www.oupula.com/products.html) · [Användarvillkor](https://www.oupula.com/terms.html) · [Integritetspolicy](https://www.oupula.com/privacy.html)
