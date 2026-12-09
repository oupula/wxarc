# WxArc — الأرشفة كما ينبغي أن تكون

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

أداة أرشفة متعددة المنصات، صُممت لأجل سطح المكتب. ثلاثة عشر تنسيقًا تُفتح فورًا — ZIP و RAR (RAR4 و RAR5) و 7Z وعائلة TAR كاملة وتدفقات GZ/BZ2/XZ/ZST، بل وحتى مثبّتات PKG من macOS — بينما ZIP و 7Z وأربعة تنسيقات TAR لا تبعد سوى خطوة حين يحين وقت الضغط.

كل أرشيف ينفتح في شجرة ملفات واضحة: ضَع علامة على مجلد فيأتي شجره الفرعي كله معه؛ اكتب كلمة مفتاحية فتتقلص ألف مدخلات إلى ذاك الذي تبحث عنه بالضبط. أرشيفات AES-256 تُفتح بلا احتكاك — كلمة مرور خاطئة؟ يُعاد السؤال فحسب. أسماء GBK غير المقروءة تعود نصًّا مقروءًا، وهجمات اجتياز المسار (Zip Slip) تُحجب بصمت. الاستخراج الذكي يُبقي مجلداتك مرتبة، والمهام الثقيلة تجري بهدوء في الخلفية. 42 سمة، وتكامل بزر الفأرة الأيمن في كل مكان.

مبنيّ بلغة Rust — سريع، متين، أنيق. الأرشفة، في أبسط صورها.

## تحميل

- [التوثيق](https://www.oupula.com/wiki/wxarc.html)
- [تحميل](https://www.oupula.com/download/wxarc.html)
- [سجل التغييرات](https://github.com/oupula/wxarc/releases)
- [المنتجات](https://www.oupula.com/products.html)

## التثبيت عبر الإنترنت (مستحسن) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- مكوّن تابع: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## دليل التثبيت اليدوي

- **wxrt-common** → `wxrt-common_*` packages (مكوّن تابع)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## المحتويات
| الفصل | المواضيع |
|---|---|
| الفصل 1: المقدمة والبدء السريع | الميزات، متطلبات النظام، التثبيت، التشغيل الأول |
| الفصل 2: نظرة عامة على الواجهة | تخطيط النافذة، شريط العنوان، القوائم، شريط الأدوات، جدول الملفات، شريط الحالة |
| الفصل 3: فتح الملفات المضغوطة وتصفحها | الفتح، التنقل الشجري، تحديد الملفات، البحث، الترتيب، معلومات الملف المضغوط |
| الفصل 4: فك الضغط | النطاق، مربع حوار فك الضغط، كلمات المرور، التعارضات، فك الضغط كمسؤول، الإخفاقات |
| الفصل 5: الضغط | مربع حوار الملف المضغوط الجديد، المصادر، الصيغ والمستويات، التشفير |
| الفصل 6: إضافة ملفات إلى ملف مضغوط | إضافة الملفات/المجلدات، قائمة الانتظار، الحفظ |
| الفصل 7: الصيغ المدعومة | صيغ فك الضغط، صيغ الضغط، التشفير والترميزات، القيود المعروفة |
| الفصل 8: الإعدادات والتخصيص | تفضيلات السمة، تكامل النظام، صورة الخلفية، اللغة، السمات المخصصة، خريطة المفاتيح |
| الفصل 9: الاختصارات وسطر الأوامر | جدول الاختصارات الافتراضية، وسائط سطر الأوامر |
| الفصل 10: ملفات الإعداد | جولة في مجلد `~/.wxarc/` |
| الفصل 11: استكشاف الأخطاء وإصلاحها | الأسئلة الشائعة والمشكلات المعروفة |

---

© 2009–2026 Oupula Tech · جميع الحقوق محفوظة

[المنتجات](https://www.oupula.com/products.html) · [شروط الخدمة](https://www.oupula.com/terms.html) · [سياسة الخصوصية](https://www.oupula.com/privacy.html)
