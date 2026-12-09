# WxArc — Архивация, какой ей и следует быть

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

Кроссплатформенный архиватор, созданный для рабочего стола. Тринадцать форматов открываются сразу — ZIP, RAR (RAR4 и RAR5), 7Z, всё семейство TAR, потоки GZ/BZ2/XZ/ZST и даже установщики PKG из macOS, — а ZIP, 7Z и четыре TAR-формата на расстоянии одного шага, когда пора упаковать.

Каждый архив разворачивается в наглядное дерево файлов: отметьте папку — и выделится всё её поддерево; введите слово — и из тысячи записей останется та единственная. Архивы с AES-256 открываются без трения — ошиблись в пароле? Просто спросят ещё раз. Нечитаемые GBK-имена вновь становятся понятным текстом, а атаки path traversal (Zip Slip) незаметно блокируются. Умное распаковывание держит папки в порядке, тяжёлые задачи тихо идут в фоне. 42 темы, интеграция в контекстное меню — везде.

Создан на Rust — быстро, надёжно, элегантно. Архивация — просто.

## Скачать

- [Документация](https://www.oupula.com/wiki/wxarc.html)
- [Скачать](https://www.oupula.com/download/wxarc.html)
- [История изменений](https://github.com/oupula/wxarc/releases)
- [Продукты](https://www.oupula.com/products.html)

## Онлайн-установка (рекомендуется) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- Зависимость среды выполнения: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Ручная установка

- **wxrt-common** → `wxrt-common_*` packages (Зависимость среды выполнения)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Содержание
| Глава | Темы |
|---|---|
| Глава 1. Введение и быстрый старт | Возможности, системные требования, установка, первый запуск |
| Глава 2. Обзор интерфейса | Компоновка окна, строка заголовка, меню, панель инструментов, файловая таблица, строка состояния |
| Глава 3. Открытие и просмотр архивов | Открытие, навигация по дереву, выбор файлов, поиск, сортировка, сведения об архиве |
| Глава 4. Распаковка | Объём, диалог распаковки, пароли, конфликты, распаковка от администратора, ошибки |
| Глава 5. Сжатие | Диалог «Новый архив», источники, форматы и уровни, шифрование |
| Глава 6. Добавление файлов в архив | Добавление файлов/папок, список ожидания, сохранение |
| Глава 7. Поддерживаемые форматы | Форматы распаковки, форматы сжатия, шифрование и кодировки, известные ограничения |
| Глава 8. Настройки и персонализация | Настройки темы, интеграция с системой, фоновое изображение, язык, пользовательские темы, клавиатурные привязки |
| Глава 9. Горячие клавиши и командная строка | Таблица клавиш по умолчанию, аргументы командной строки |
| Глава 10. Файлы конфигурации | Обзор каталога `~/.wxarc/` |
| Глава 11. Устранение неполадок | Частые вопросы и известные проблемы |

---

© 2009–2026 Oupula Tech · Все права защищены

[Продукты](https://www.oupula.com/products.html) · [Условия использования](https://www.oupula.com/terms.html) · [Политика конфиденциальности](https://www.oupula.com/privacy.html)
