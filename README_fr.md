# WxArc — L'archivage, comme il devrait être

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

Un outil d'archives multiplateforme pensé pour le bureau. Treize formats s'ouvrent d'emblée — ZIP, RAR (RAR4 et RAR5), 7Z, toute la famille TAR, flux GZ/BZ2/XZ/ZST, et même les installeurs PKG de macOS — tandis que ZIP, 7Z et quatre formats TAR ne demandent qu'un pas quand vient le moment de compresser.

Chaque archive se déploie en une arborescence limpide : cochez un dossier et tout son sous-arbre suit ; tapez un mot-clé et mille entrées se réduisent à celle que vous cherchiez. Les archives AES-256 s'ouvrent sans heurt — un mot de passe mal tapé est simplement redemandé. Les noms de fichiers GBK illisibles redeviennent du texte clair, et les attaques par traversée de chemin (Zip Slip) sont discrètement bloquées. L'extraction intelligente garde vos dossiers nets, les gros travaux tournent en silence au second plan. 42 thèmes, intégration au clic droit partout.

Conçu avec Rust — rapide, solide, élégant. L'archivage, en toute simplicité.

## Télécharger

- [Documentation](https://www.oupula.com/wiki/wxarc.html)
- [Télécharger](https://www.oupula.com/download/wxarc.html)
- [Journal des modifications](https://github.com/oupula/wxarc/releases)
- [Produits](https://www.oupula.com/products.html)

## Installation en ligne (recommandée) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- Composant dépendant: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Installation manuelle

- **wxrt-common** → `wxrt-common_*` packages (Composant dépendant)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Sommaire
| Chapitre | Sujets |
|---|---|
| Chapitre 1 Introduction et démarrage rapide | Fonctionnalités, configuration requise, installation, premier lancement |
| Chapitre 2 Vue d'ensemble de l'interface | Disposition de la fenêtre, barre de titre, menus, barre d'outils, table de fichiers, barre d'état |
| Chapitre 3 Ouvrir et parcourir des archives | Ouverture, navigation en arbre, sélection de fichiers, recherche, tri, infos sur l'archive |
| Chapitre 4 Extraction | Portée, boîte de dialogue d'extraction, mots de passe, conflits, extraction en administrateur, échecs |
| Chapitre 5 Compression | Boîte de dialogue Nouvelle archive, sources, formats et niveaux, chiffrement |
| Chapitre 6 Ajouter des fichiers à une archive | Ajout de fichiers/dossiers, liste d'attente, enregistrement |
| Chapitre 7 Formats pris en charge | Formats d'extraction, formats de compression, chiffrement et encodages, limites connues |
| Chapitre 8 Paramètres et personnalisation | Préférences de thème, intégration système, image de fond, langue, thèmes personnalisés, carte de touches |
| Chapitre 9 Raccourcis et ligne de commande | Table des raccourcis par défaut, arguments en ligne de commande |
| Chapitre 10 Fichiers de configuration | Visite guidée du répertoire `~/.wxarc/` |
| Chapitre 11 Dépannage | FAQ et problèmes connus |

---

© 2009–2026 Oupula Tech · Tous droits réservés

[Produits](https://www.oupula.com/products.html) · [Conditions d'utilisation](https://www.oupula.com/terms.html) · [Politique de confidentialité](https://www.oupula.com/privacy.html)
