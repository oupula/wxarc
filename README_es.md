# WxArc — Comprimir y descomprimir, como debería ser

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

Una herramienta de archivado multiplataforma hecha para el escritorio. Trece formatos se abren sin más — ZIP, RAR (RAR4 y RAR5), 7Z, toda la familia TAR, flujos GZ/BZ2/XZ/ZST, e incluso instaladores PKG de macOS — mientras que ZIP, 7Z y cuatro formatos TAR están a un paso cuando toca empaquetar.

Cada archivo se despliega en un árbol de archivos nítido: marca una carpeta y todo su subárbol viene con ella; escribe una palabra clave y mil entradas se reducen a la que buscabas. Los archivos AES-256 se abren sin fricción — una contraseña mal escrita simplemente se vuelve a pedir. Los nombres GBK ilegibles vuelven a ser texto legible, y los ataques de recorrido de rutas (Zip Slip) se bloquean en silencio. La extracción inteligente mantiene tus carpetas ordenadas y los trabajos pesados corren callados en segundo plano. 42 temas, integración en el clic derecho en todas partes.

Hecho con Rust — rápido, sólido, elegante. Comprimir, en versión simple.

## Descargar

- [Documentación](https://www.oupula.com/wiki/wxarc.html)
- [Descargar](https://www.oupula.com/download/wxarc.html)
- [Registro de cambios](https://github.com/oupula/wxarc/releases)
- [Productos](https://www.oupula.com/products.html)

## Instalación en línea (recomendada) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- Componente dependiente: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Instalación manual

- **wxrt-common** → `wxrt-common_*` packages (Componente dependiente)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Contenido
| Capítulo | Temas |
|---|---|
| Capítulo 1 Introducción y inicio rápido | Funciones, requisitos del sistema, instalación, primer inicio |
| Capítulo 2 Vista general de la interfaz | Distribución de la ventana, barra de título, menús, barra de herramientas, tabla de archivos, barra de estado |
| Capítulo 3 Abrir y explorar archivos comprimidos | Apertura, navegación en árbol, selección de archivos, búsqueda, ordenación, información del archivo comprimido |
| Capítulo 4 Extracción | Alcance, diálogo de extracción, contraseñas, conflictos, extracción como administrador, fallos |
| Capítulo 5 Compresión | Diálogo Nuevo archivo comprimido, orígenes, formatos y niveles, cifrado |
| Capítulo 6 Añadir archivos a un archivo comprimido | Añadir archivos/carpetas, lista de pendientes, guardado |
| Capítulo 7 Formatos admitidos | Formatos de extracción, formatos de compresión, cifrado y codificaciones, limitaciones conocidas |
| Capítulo 8 Configuración y personalización | Preferencias de tema, integración del sistema, imagen de fondo, idioma, temas personalizados, mapa de teclas |
| Capítulo 9 Atajos y línea de comandos | Tabla de teclas predeterminadas, argumentos de CLI |
| Capítulo 10 Archivos de configuración | Un recorrido por el directorio `~/.wxarc/` |
| Capítulo 11 Solución de problemas | Preguntas frecuentes y problemas conocidos |

---

© 2009–2026 Oupula Tech · Todos los derechos reservados

[Productos](https://www.oupula.com/products.html) · [Términos de servicio](https://www.oupula.com/terms.html) · [Política de privacidad](https://www.oupula.com/privacy.html)
