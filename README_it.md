# WxArc — Archiviare, come dovrebbe essere

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

Uno strumento di archiviazione multipiattaforma, pensato per il desktop. Tredici formati si aprono al volo — ZIP, RAR (RAR4 e RAR5), 7Z, l'intera famiglia TAR, flussi GZ/BZ2/XZ/ZST, perfino gli installer PKG di macOS — mentre ZIP, 7Z e quattro formati TAR sono a un passo quando è ora di comprimere.

Ogni archivio si apre in un albero di file nitido: spunta una cartella e l'intero sottoalbero la segue; digita una parola chiave e mille voci si riducono a quella che cercavi. Gli archivi AES-256 si aprono senza attrito — una password sbagliata viene semplicemente richiesta di nuovo. I nomi GBK illeggibili tornano testo leggibile, e gli attacchi path traversal (Zip Slip) vengono silenziosamente bloccati. L'estrazione intelligente tiene in ordine le cartelle, i lavori pesanti corrono in silenzio in background. 42 temi, integrazione nel tasto destro ovunque.

Costruito con Rust — veloce, solido, elegante. Archiviare, semplicemente.

## Scarica

- [Documentazione](https://www.oupula.com/wiki/wxarc.html)
- [Scarica](https://www.oupula.com/download/wxarc.html)
- [Registro modifiche](https://github.com/oupula/wxarc/releases)
- [Prodotti](https://www.oupula.com/products.html)

## Installazione online (consigliata) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- Dipendenza runtime: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Installazione manuale

- **wxrt-common** → `wxrt-common_*` packages (Dipendenza runtime)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Indice
| Capitolo | Argomenti |
|---|---|
| Capitolo 1 Introduzione e avvio rapido | Funzionalità, requisiti di sistema, installazione, primo avvio |
| Capitolo 2 Panoramica dell'interfaccia | Layout della finestra, barra del titolo, menu, barra degli strumenti, tabella file, barra di stato |
| Capitolo 3 Aprire ed esplorare gli archivi | Apertura, navigazione ad albero, selezione dei file, ricerca, ordinamento, info archivio |
| Capitolo 4 Estrazione | Ambito, finestra di estrazione, password, conflitti, estrazione come amministratore, errori |
| Capitolo 5 Compressione | Finestra Nuovo archivio, sorgenti, formati e livelli, cifratura |
| Capitolo 6 Aggiungere file a un archivio | Aggiunta di file/cartelle, lista in attesa, salvataggio |
| Capitolo 7 Formati supportati | Formati di estrazione, formati di compressione, cifratura e codifiche, limiti noti |
| Capitolo 8 Impostazioni e personalizzazione | Preferenze tema, integrazione sistema, immagine di sfondo, lingua, temi personalizzati, mappa tasti |
| Capitolo 9 Scorciatoie e riga di comando | Tabella dei tasti predefiniti, argomenti CLI |
| Capitolo 10 File di configurazione | Una visita guidata alla directory `~/.wxarc/` |
| Capitolo 11 Risoluzione dei problemi | FAQ e problemi noti |

---

© 2009–2026 Oupula Tech · Tutti i diritti riservati

[Prodotti](https://www.oupula.com/products.html) · [Termini di servizio](https://www.oupula.com/terms.html) · [Privacy](https://www.oupula.com/privacy.html)
