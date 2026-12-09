# WxArc — Arşivleme, olması gerektiği gibi

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

Masaüstü için tasarlanmış, çapraz platform bir arşiv aracı. On üç format anında açılır — ZIP, RAR (RAR4 ve RAR5), 7Z, tüm TAR ailesi, GZ/BZ2/XZ/ZST akışları, hatta macOS PKG kurulum dosyaları — ZIP, 7Z ve dört TAR formatı ise paketleme zamanı gelince yalnızca bir adım ötededir.

Her arşiv net bir dosya ağacına açılır: bir klasörü işaretleyin, tüm alt ağaç birlikte seçilir; bir anahtar sözcük yazın, binlerce girdi aradığınız tek bir tanesine indirilir. AES-256 arşivleri sürtünmesiz açılır — yanlış yazılan parola yalnızca yeniden sorulur. Okunmayan GBK dosya adları yeniden okunur metne dönüşür, yol dolaşımı (Zip Slip) saldırıları sessizce engellenir. Akıllı çıkarma klasörlerinizi düzenli tutar, ağır işler arka planda sessizce yürür. 42 tema, her yerde sağ tık entegrasyonu.

Rust ile geliştirildi — hızlı, sağlam, zarif. Arşivleme, sade hâliyle.

## İndir

- [Belgeler](https://www.oupula.com/wiki/wxarc.html)
- [İndir](https://www.oupula.com/download/wxarc.html)
- [Değişiklik günlüğü](https://github.com/oupula/wxarc/releases)
- [Ürünler](https://www.oupula.com/products.html)

## Çevrimiçi Kurulum (Önerilen) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- Çalışma zamanı bağımlılığı: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Manuel kurulum

- **wxrt-common** → `wxrt-common_*` packages (Çalışma zamanı bağımlılığı)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## İçindekiler
| Bölüm | Konular |
|---|---|
| Bölüm 1 Giriş ve Hızlı Başlangıç | Özellikler, sistem gereksinimleri, kurulum, ilk çalıştırma |
| Bölüm 2 Arayüze Genel Bakış | Pencere düzeni, başlık çubuğu, menüler, araç çubuğu, dosya tablosu, durum çubuğu |
| Bölüm 3 Arşivleri Açma ve Gezinme | Açma, ağaç gezinimi, dosya seçme, arama, sıralama, arşiv bilgisi |
| Bölüm 4 Çıkarma | Kapsam, çıkarma iletişim kutusu, parolalar, çakışmalar, yönetici çıkarma, hatalar |
| Bölüm 5 Sıkıştırma | Yeni arşiv iletişim kutusu, kaynaklar, biçimler ve düzeyler, şifreleme |
| Bölüm 6 Arşive Dosya Ekleme | Dosya/klasör ekleme, bekleyen liste, kaydetme |
| Bölüm 7 Desteklenen Biçimler | Çıkarma biçimleri, sıkıştırma biçimleri, şifreleme ve kodlamalar, bilinen sınırlamalar |
| Bölüm 8 Ayarlar ve Kişiselleştirme | Tema tercihleri, sistem entegrasyonu, arka plan görseli, dil, özel temalar, tuş haritası |
| Bölüm 9 Kısayollar ve Komut Satırı | Varsayılan tuş tablosu, CLI bağımsız değişkenleri |
| Bölüm 10 Yapılandırma Dosyaları | `~/.wxarc/` dizinine yolculuk |
| Bölüm 11 Sorun Giderme | SSS ve bilinen sorunlar |

---

© 2009–2026 Oupula Tech · Tüm hakları saklıdır

[Ürünler](https://www.oupula.com/products.html) · [Hizmet Şartları](https://www.oupula.com/terms.html) · [Gizlilik Politikası](https://www.oupula.com/privacy.html)
