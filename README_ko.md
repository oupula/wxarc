# WxArc — 압축과 해제, 본래 이래야 했다

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

데스크톱을 위해 태어난 크로스 플랫폼 압축 해제 도구. ZIP, RAR(RAR4/RAR5), 7Z, TAR 시리즈, GZ/BZ2/XZ/ZST, macOS PKG 설치 파일까지——13가지 포맷을 열기만 하면 압축 해제되고, ZIP·7Z·4가지 TAR 압축 포맷으로 여러 파일과 폴더를 한 번에 압축할 수 있습니다.

압축 파일의 내부는 한눈에 들어오는 파일 트리로 펼쳐집니다. 폴더에 체크하면 하위 트리 전체가 선택되고, 키워드 하나로 수천 항목 속에서도 순식간에 원하는 파일을 찾습니다. AES-256 암호화 아카이브도 부드럽게 열리고, 비밀번호를 잘못 입력하면 침착하게 다시 물어봅니다. 오래된 ZIP의 GBK 깨진 파일명은 자동으로 복원되고, 경로 탈출(Zip Slip) 공격은 조용히 차단됩니다. 스마트 압축 해제로 폴더가 어지럽혀지지 않고, 무거운 작업은 백그라운드에서 조용히 진행됩니다——UI가 멈추는 일은 없습니다. 42가지 테마, 파일 관리자의 마우스 오른쪽 클릭에서 바로.

Rust로 만들었습니다. 빠르고, 견고하며, 우아하게——압축을 단순하게.

## 다운로드

- [문서](https://www.oupula.com/wiki/wxarc.html)
- [다운로드](https://www.oupula.com/download/wxarc.html)
- [변경 로그](https://github.com/oupula/wxarc/releases)
- [제품](https://www.oupula.com/products.html)

## 온라인 설치 (권장) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- 런타임 의존성 구성 요소: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## 수동 설치 방법

- **wxrt-common** → `wxrt-common_*` packages (런타임 의존성 구성 요소)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## 목차
| 장 | 주제 |
|---|---|
| 제1장 소개와 빠른 시작 | 기능, 시스템 요구 사항, 설치, 첫 실행 |
| 제2장 인터페이스 개요 | 창 레이아웃, 제목 표시줄, 메뉴, 도구 모음, 파일 테이블, 상태 표시줄 |
| 제3장 아카이브 열기와 탐색 | 열기, 트리 탐색, 파일 선택, 검색, 정렬, 아카이브 정보 |
| 제4장 압축 해제 | 범위, 압축 해제 대화 상자, 비밀번호, 충돌, 관리자 압축 해제, 실패 |
| 제5장 압축 | 새 아카이브 대화 상자, 소스, 형식과 수준, 암호화 |
| 제6장 아카이브에 파일 추가 | 파일/폴더 추가, 대기 목록, 저장 |
| 제7장 지원 형식 | 압축 해제 형식, 압축 형식, 암호화와 인코딩, 알려진 제한 |
| 제8장 설정과 개인화 | 테마 기본 설정, 시스템 통합, 배경 이미지, 언어, 사용자 정의 테마, 키맵 |
| 제9장 단축키와 명령줄 | 기본 단축키 표, CLI 인수 |
| 제10장 설정 파일 | `~/.wxarc/` 디렉터리 둘러보기 |
| 제11장 문제 해결 | FAQ와 알려진 문제 |

---

© 2009–2026 Oupula Tech · 모든 권리 보유

[제품](https://www.oupula.com/products.html) · [서비스 약관](https://www.oupula.com/terms.html) · [개인정보 보호정책](https://www.oupula.com/privacy.html)
