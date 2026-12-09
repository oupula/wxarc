# WxArc — Pengarsipan, sebagaimana seharusnya

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

Alat arsip lintas platform, dibangun untuk desktop. Tiga belas format langsung terbuka — ZIP, RAR (RAR4 dan RAR5), 7Z, seluruh keluarga TAR, aliran GZ/BZ2/XZ/ZST, bahkan installer PKG macOS — sementara ZIP, 7Z, dan empat format TAR tinggal selangkah saat waktunya mengemas.

Setiap arsip terurai menjadi pohon berkas yang jernih: centang satu folder dan seluruh subpohon ikut terpilih; ketik satu kata kunci dan seribu entri menyusut menjadi tepat yang Anda cari. Arsip AES-256 terbuka tanpa gesekan — sandi yang salah tik langsung ditanya ulang. Nama berkas GBK yang tak terbaca kembali menjadi teks yang terbaca, dan serangan path traversal (Zip Slip) diblokir senyap. Ekstraksi cerdas menjaga folder tetap rapi, pekerjaan berat berjalan hening di latar belakang. 42 tema, integrasi klik kanan di mana-mana.

Dibangun dengan Rust — cepat, kokoh, elegan. Mengarsipkan, dalam versi sederhananya.

## Unduh

- [Dokumentasi](https://www.oupula.com/wiki/wxarc.html)
- [Unduh](https://www.oupula.com/download/wxarc.html)
- [Catatan Perubahan](https://github.com/oupula/wxarc/releases)
- [Produk](https://www.oupula.com/products.html)

## Instalasi Online (Disarankan) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- Komponen dependensi: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Instalasi manual

- **wxrt-common** → `wxrt-common_*` packages (Komponen dependensi)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Daftar Isi
| Bab | Topik |
|---|---|
| Bab 1 Pendahuluan dan Mulai Cepat | Fitur, persyaratan sistem, instalasi, peluncuran pertama |
| Bab 2 Gambaran Antarmuka | Tata letak jendela, bilah judul, menu, bilah alat, tabel file, bilah status |
| Bab 3 Membuka dan Menelusuri Arsip | Membuka, navigasi bertingkat, memilih file, pencarian, pengurutan, info arsip |
| Bab 4 Mengekstrak | Cakupan, dialog ekstraksi, kata sandi, konflik, ekstraksi admin, kegagalan |
| Bab 5 Mengompres | Dialog Arsip baru, sumber, format dan tingkat, enkripsi |
| Bab 6 Menambahkan File ke Arsip | Menambahkan file/folder, daftar tertunda, penyimpanan |
| Bab 7 Format yang Didukung | Format ekstraksi, format kompresi, enkripsi dan pengodean, batasan yang diketahui |
| Bab 8 Pengaturan dan Personalisasi | Preferensi tema, integrasi sistem, gambar latar, bahasa, tema kustom, peta tombol |
| Bab 9 Pintasan dan Baris Perintah | Tabel tombol bawaan, argumen CLI |
| Bab 10 Berkas Konfigurasi | Tur direktori `~/.wxarc/` |
| Bab 11 Penyelesaian Masalah | FAQ dan masalah yang diketahui |

---

© 2009–2026 Oupula Tech · Hak Cipta Dilindungi

[Produk](https://www.oupula.com/products.html) · [Ketentuan Layanan](https://www.oupula.com/terms.html) · [Kebijakan Privasi](https://www.oupula.com/privacy.html)
