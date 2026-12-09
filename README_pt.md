# WxArc — Compactar e extrair, como deveria ser

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

Uma ferramenta de arquivos multiplataforma feita para o desktop. Treze formatos abrem num toque — ZIP, RAR (RAR4 e RAR5), 7Z, toda a família TAR, fluxos GZ/BZ2/XZ/ZST, e até instaladores PKG do macOS — enquanto ZIP, 7Z e quatro formatos TAR ficam a um passo na hora de compactar.

Cada arquivo se abre numa árvore de arquivos limpa: marque uma pasta e toda a subárvore vem junto; digite uma palavra-chave e mil entradas se reduzem àquela que você procurava. Arquivos AES-256 abrem sem atrito — uma senha digitada errada é simplesmente pedida de novo. Nomes GBK ilegíveis voltam a ser texto legível, e ataques de path traversal (Zip Slip) são silenciosamente bloqueados. A extração inteligente mantém suas pastas arrumadas, e os trabalhos pesados rodam calmos em segundo plano. 42 temas, integração ao clique direito em todo lugar.

Construído com Rust — rápido, sólido, elegante. Compactar, na versão simples.

## Baixar

- [Documentação](https://www.oupula.com/wiki/wxarc.html)
- [Baixar](https://www.oupula.com/download/wxarc.html)
- [Registro de alterações](https://github.com/oupula/wxarc/releases)
- [Produtos](https://www.oupula.com/products.html)

## Instalação online (recomendada) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- Dependência de runtime: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Instalação manual

- **wxrt-common** → `wxrt-common_*` packages (Dependência de runtime)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Sumário
| Capítulo | Tópicos |
|---|---|
| Capítulo 1 Introdução e início rápido | Recursos, requisitos de sistema, instalação, primeiro uso |
| Capítulo 2 Visão geral da interface | Layout da janela, barra de título, menus, barra de ferramentas, tabela de arquivos, barra de status |
| Capítulo 3 Abrir e navegar por arquivos compactados | Abertura, navegação em árvore, seleção de arquivos, pesquisa, ordenação, informações do arquivo |
| Capítulo 4 Extração | Escopo, caixa de diálogo de extração, senhas, conflitos, extração como administrador, falhas |
| Capítulo 5 Compressão | Caixa de diálogo Novo arquivo, origens, formatos e níveis, criptografia |
| Capítulo 6 Adicionar arquivos a um arquivo compactado | Adicionar arquivos/pastas, lista pendente, salvamento |
| Capítulo 7 Formatos suportados | Formatos de extração, formatos de compressão, criptografia e codificações, limitações conhecidas |
| Capítulo 8 Configurações e personalização | Preferências de tema, integração do sistema, imagem de fundo, idioma, temas personalizados, mapa de teclas |
| Capítulo 9 Atalhos e linha de comando | Tabela de atalhos padrão, argumentos de CLI |
| Capítulo 10 Arquivos de configuração | Um tour pelo diretório `~/.wxarc/` |
| Capítulo 11 Solução de problemas | Perguntas frequentes e problemas conhecidos |

---

© 2009–2026 Oupula Tech · Todos os direitos reservados

[Produtos](https://www.oupula.com/products.html) · [Termos de serviço](https://www.oupula.com/terms.html) · [Política de privacidade](https://www.oupula.com/privacy.html)
