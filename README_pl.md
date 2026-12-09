# WxArc — Archiwizacja, jaka powinna być

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

Wieloplatformowe narzędzie archiwizacyjne, stworzone z myślą o pulpicie. Trzynaście formatów otwiera się od razu — ZIP, RAR (RAR4 i RAR5), 7Z, cała rodzina TAR, strumienie GZ/BZ2/XZ/ZST, a nawet instalatory PKG z macOS — a ZIP, 7Z i cztery formaty TAR są o krok, gdy przychodzi czas na pakowanie.

Każde archiwum rozwija się w przejrzyste drzewo plików: zaznacz folder, a całe poddrzewo idzie za nim; wpisz słowo kluczowe, a tysiąc wpisów zawęzi się do tego jednego. Archiwa AES-256 otwierają się bez tarcia — źle wpisane hasło? Po prostu zostanie zapytane ponownie. Nieczytelne nazwy GBK wracają do postaci zrozumiałego tekstu, a ataki path traversal (Zip Slip) są po cichu blokowane. Inteligentne rozpakowywanie utrzymuje porządek w folderach, ciężkie zadania pracują cicho w tle. 42 motywy, integracja z menu prawego przycisku wszędzie.

Zbudowane z Rust — szybko, solidnie, elegancko. Archiwizacja po prostu.

## Pobierz

- [Dokumentacja](https://www.oupula.com/wiki/wxarc.html)
- [Pobierz](https://www.oupula.com/download/wxarc.html)
- [Dziennik zmian](https://github.com/oupula/wxarc/releases)
- [Produkty](https://www.oupula.com/products.html)

## Instalacja online (zalecana) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- Zależność środowiska: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Instalacja ręczna

- **wxrt-common** → `wxrt-common_*` packages (Zależność środowiska)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Spis treści
| Rozdział | Tematy |
|---|---|
| Rozdział 1. Wprowadzenie i szybki start | Możliwości, wymagania systemowe, instalacja, pierwsze uruchomienie |
| Rozdział 2. Przegląd interfejsu | Układ okna, pasek tytułu, menu, pasek narzędzi, tabela plików, pasek stanu |
| Rozdział 3. Otwieranie i przeglądanie archiwów | Otwieranie, nawigacja po drzewie, zaznaczanie plików, wyszukiwanie, sortowanie, informacje o archiwum |
| Rozdział 4. Rozpakowywanie | Zakres, okno rozpakowywania, hasła, konflikty, rozpakowywanie jako administrator, błędy |
| Rozdział 5. Kompresowanie | Okno „Nowe archiwum”, źródła, formaty i poziomy, szyfrowanie |
| Rozdział 6. Dodawanie plików do archiwum | Dodawanie plików/folderów, lista oczekujących, zapisywanie |
| Rozdział 7. Obsługiwane formaty | Formaty rozpakowywania, formaty kompresji, szyfrowanie i kodowania, znane ograniczenia |
| Rozdział 8. Ustawienia i personalizacja | Preferencje motywu, integracja z systemem, obraz tła, język, motywy niestandardowe, mapa klawiszy |
| Rozdział 9. Skróty klawiszowe i wiersz poleceń | Domyślna tabela klawiszy, argumenty wiersza poleceń |
| Rozdział 10. Pliki konfiguracyjne | Przegląd katalogu `~/.wxarc/` |
| Rozdział 11. Rozwiązywanie problemów | Częste pytania i znane problemy |

---

© 2009–2026 Oupula Tech · Wszelkie prawa zastrzeżone

[Produkty](https://www.oupula.com/products.html) · [Regulamin](https://www.oupula.com/terms.html) · [Polityka prywatności](https://www.oupula.com/privacy.html)
