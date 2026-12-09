# WxArc — आर्काइविंग, जैसी होनी चाहिए

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

डेस्कटॉप के लिए बना, क्रॉस-प्लेटफ़ॉर्म आर्काइव टूल। तेरह फ़ॉर्मैट तुरंत खुलते हैं — ZIP, RAR (RAR4 और RAR5), 7Z, पूरा TAR परिवार, GZ/BZ2/XZ/ZST स्ट्रीम, यहाँ तक कि macOS के PKG इंस्टॉलर भी — जबकि पैक करने का समय आए तो ZIP, 7Z और चार TAR फ़ॉर्मैट सिर्फ़ एक क़दम दूर हैं।

हर आर्काइव एक साफ़-सुथरी फ़ाइल ट्री में खुलता है: फ़ोल्डर पर टिक करें, पूरा सबट्री साथ चुना जाता है; एक कीवर्ड टाइप करें और हज़ार प्रविष्टियाँ सिमट कर सिर्फ़ वही एक रह जाती हैं जो आप ढूँढ रहे थे। AES-256 आर्काइव बिना रुकावट खुलते हैं — पासवर्ड ग़लत टाइप हो गया? बस दुबारा पूछ लिया जाता है। पुरानी ZIP फ़ाइलों के उलझे हुए GBK नाम अपने आप पढ़ने योग्य टेक्स्ट में बदल जाते हैं, और path traversal (Zip Slip) हमले चुपचाप रोक दिए जाते हैं। स्मार्ट एक्स्ट्रैक्शन आपके फ़ोल्डर सुव्यवस्थित रखता है, भारी काम चुपचाप बैकग्राउंड में चलते हैं। 42 थीम, हर जगह राइट-क्लिक इंटीग्रेशन।

Rust से बना — तेज़, मज़बूत, ख़ूबसूरत। आर्काइविंग, सरल रूप में।

## डाउनलोड

- [दस्तावेज़](https://www.oupula.com/wiki/wxarc.html)
- [डाउनलोड](https://www.oupula.com/download/wxarc.html)
- [चेंजलॉग](https://github.com/oupula/wxarc/releases)
- [उत्पाद](https://www.oupula.com/products.html)

## ऑनलाइन इंस्टॉल (अनुशंसित) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- रनटाइम निर्भरता: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## मैन्युअल इंस्टॉलेशन

- **wxrt-common** → `wxrt-common_*` packages (रनटाइम निर्भरता)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## विषय-सूची
| अध्याय | विषय |
|---|---|
| अध्याय 1: परिचय और त्वरित आरंभ | सुविधाएँ, सिस्टम आवश्यकताएँ, इंस्टॉलेशन, पहला लॉन्च |
| अध्याय 2: इंटरफ़ेस परिचय | विंडो लेआउट, शीर्षक पट्टी, मेनू, टूलबार, फ़ाइल तालिका, स्थिति पट्टी |
| अध्याय 3: आर्काइव खोलना और ब्राउज़ करना | खोलना, वृक्ष नेविगेशन, फ़ाइलें चुनना, खोज, क्रमबद्ध करना, आर्काइव जानकारी |
| अध्याय 4: निकालना | दायरा, निष्कर्षण संवाद, पासवर्ड, टकराव, व्यवस्थापक निष्कर्षण, विफलताएँ |
| अध्याय 5: संपीड़ित करना | नया आर्काइव संवाद, स्रोत, प्रारूप और स्तर, एन्क्रिप्शन |
| अध्याय 6: आर्काइव में फ़ाइलें जोड़ना | फ़ाइलें/फ़ोल्डर जोड़ना, लंबित सूची, सहेजना |
| अध्याय 7: समर्थित प्रारूप | निष्कर्षण प्रारूप, संपीड़न प्रारूप, एन्क्रिप्शन और एन्कोडिंग, ज्ञात सीमाएँ |
| अध्याय 8: सेटिंग्स और वैयक्तिकरण | थीम प्राथमिकताएँ, सिस्टम एकीकरण, पृष्ठभूमि चित्र, भाषा, अनुकूलित थीम, कीमैप |
| अध्याय 9: शॉर्टकट और कमांड लाइन | डिफ़ॉल्ट कुंजी तालिका, CLI तर्क |
| अध्याय 10: कॉन्फ़िगरेशन फ़ाइलें | `~/.wxarc/` निर्देशिका की सैर |
| अध्याय 11: समस्या निवारण | सामान्य प्रश्न और ज्ञात समस्याएँ |

---

© 2009–2026 Oupula Tech · सर्वाधिकार सुरक्षित

[उत्पाद](https://www.oupula.com/products.html) · [सेवा की शर्तें](https://www.oupula.com/terms.html) · [गोपनीयता नीति](https://www.oupula.com/privacy.html)
