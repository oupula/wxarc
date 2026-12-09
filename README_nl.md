# WxArc — Archiveren, zoals het hoort

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

Een platformonafhankelijk archiefprogramma, gebouwd voor het bureaublad. Dertien formaten openen zomaar — ZIP, RAR (RAR4 en RAR5), 7Z, de hele TAR-familie, GZ/BZ2/XZ/ZST-streams, zelfs macOS PKG-installers — terwijl ZIP, 7Z en vier TAR-formaten één stap verwijderd zijn als het tijd is om in te pakken.

Elk archief ontvouwt zich als een heldere bestandsboom: vink een map aan en de hele subboom volgt; typ een trefwoord en duizend items krimpen tot precies dat ene. AES-256-archieven openen zonder wrijving — een verkeerd getypt wachtwoord wordt gewoon nog eens gevraagd. Onleesbare GBK-bestandsnamen worden weer leesbare tekst, en path traversal-aanvallen (Zip Slip) worden stilletjes geblokkeerd. Slim uitpakken houdt je mappen netjes, zware klussen draaien geruisloos op de achtergrond. 42 thema's, rechtsklik-integratie overal.

Gebouwd met Rust — snel, solide, elegant. Archiveren, simpel gezegd.

## Downloaden

- [Documentatie](https://www.oupula.com/wiki/wxarc.html)
- [Downloaden](https://www.oupula.com/download/wxarc.html)
- [Wijzigingslog](https://github.com/oupula/wxarc/releases)
- [Producten](https://www.oupula.com/products.html)

## Online installeren (aanbevolen) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- Runtime-afhankelijkheid: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Handmatige installatie

- **wxrt-common** → `wxrt-common_*` packages (Runtime-afhankelijkheid)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Inhoud
| Hoofdstuk | Onderwerpen |
|---|---|
| Hoofdstuk 1 Inleiding en snelstart | Functies, systeemvereisten, installatie, eerste start |
| Hoofdstuk 2 Overzicht van de interface | Vensterlay-out, titelbalk, menu's, werkbalk, bestandstabel, statusbalk |
| Hoofdstuk 3 Archieven openen en doorbladeren | Openen, boomnavigatie, bestanden selecteren, zoeken, sorteren, archiefinfo |
| Hoofdstuk 4 Uitpakken | Bereik, uitpakdialoog, wachtwoorden, conflicten, uitpakken als beheerder, fouten |
| Hoofdstuk 5 Comprimeren | Dialoog Nieuw archief, bronnen, formaten en niveaus, versleuteling |
| Hoofdstuk 6 Bestanden aan een archief toevoegen | Bestanden/mappen toevoegen, lijst in behandeling, opslaan |
| Hoofdstuk 7 Ondersteunde formaten | Uitpakformaten, compressieformaten, versleuteling en coderingen, bekende beperkingen |
| Hoofdstuk 8 Instellingen en personalisatie | Themavoorkeuren, systeemintegratie, achtergrondafbeelding, taal, eigen thema's, toetsenkaart |
| Hoofdstuk 9 Sneltoetsen en opdrachtregel | Standaardtoetsen, CLI-argumenten |
| Hoofdstuk 10 Configuratiebestanden | Een rondleiding langs de map `~/.wxarc/` |
| Hoofdstuk 11 Problemen oplossen | FAQ en bekende problemen |

---

© 2009–2026 Oupula Tech · Alle rechten voorbehouden

[Producten](https://www.oupula.com/products.html) · [Servicevoorwaarden](https://www.oupula.com/terms.html) · [Privacybeleid](https://www.oupula.com/privacy.html)
