# WxArc — 圧縮も解凍も、あるべきかたちで

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

デスクトップのために作られた、クロスプラットフォームの圧縮・解凍ツール。ZIP、RAR（RAR4/RAR5）、7Z、TAR シリーズ、GZ/BZ2/XZ/ZST、さらに macOS の PKG インストーラまで——13 種類のフォーマットを、開くだけで解凍。ZIP・7Z・4 種類の TAR 圧縮形式で、複数のファイルやフォルダをまとめて圧縮できます。

アーカイブの中身は、見通しのよいファイルツリーで展開。フォルダにチェックを入れるだけでサブツリー全体を選択でき、キーワードを打てば 1,000 項目の中から一瞬で目的のファイルへ。AES-256 で暗号化されたアーカイブもスムーズに開け、パスワードの入力ミスには落ち着いて再試行。旧式 ZIP の GBK 文字化けファイル名は自動で修復し、パストラバーサル（Zip Slip）攻撃は静かにブロックします。スマート解凍でフォルダが散らかる心配もなく、重い処理はバックグラウンドで静かに進み、UI が固まることはありません。42 種類のテーマ、ファイルマネージャーの右クリックからすぐに。

Rust 製。速く、堅牢で、エレガント——圧縮を、シンプルに。

## ダウンロード

- [ドキュメント](https://www.oupula.com/wiki/wxarc.html)
- [ダウンロード](https://www.oupula.com/download/wxarc.html)
- [変更履歴](https://github.com/oupula/wxarc/releases)
- [製品](https://www.oupula.com/products.html)

## オンラインインストール（推奨） — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- ランタイム依存コンポーネント: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## 手動インストール手順

- **wxrt-common** → `wxrt-common_*` packages (ランタイム依存コンポーネント)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## 目次
| 章 | トピック |
|---|---|
| 第1章 はじめにとクイックスタート | 機能、動作環境、インストール、初回起動 |
| 第2章 インターフェイスの概要 | ウィンドウレイアウト、タイトルバー、メニュー、ツールバー、ファイルテーブル、ステータスバー |
| 第3章 アーカイブを開いて閲覧する | 開く方法、ツリー操作、ファイル選択、検索、並べ替え、アーカイブ情報 |
| 第4章 解凍 | 範囲、解凍ダイアログ、パスワード、競合、管理者としての解凍、失敗 |
| 第5章 圧縮 | 新規アーカイブダイアログ、ソース、形式とレベル、暗号化 |
| 第6章 アーカイブへのファイル追加 | ファイル/フォルダーの追加、追加待ちリスト、保存 |
| 第7章 対応形式 | 解凍対応形式、圧縮対応形式、暗号化とエンコーディング、既知の制限 |
| 第8章 設定とパーソナライズ | テーマ設定、システム統合、背景画像、言語、カスタムテーマ、キーマップ |
| 第9章 ショートカットとコマンドライン | デフォルトのキー一覧、CLI 引数 |
| 第10章 設定ファイル | `~/.wxarc/` ディレクトリの概要 |
| 第11章 トラブルシューティング | FAQ と既知の問題 |

---

© 2009–2026 Oupula Tech · 著作権所有

[製品](https://www.oupula.com/products.html) · [利用規約](https://www.oupula.com/terms.html) · [プライバシーポリシー](https://www.oupula.com/privacy.html)
