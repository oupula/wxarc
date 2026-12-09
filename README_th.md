# WxArc — การบีบอัดและแตกไฟล์ แบบที่มันควรจะเป็น

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

เครื่องมือจัดการไฟล์บีบอัดข้ามแพลตฟอร์ม สร้างขึ้นเพื่อเดสก์ท็อป เปิดได้ทันทีถึง 13 ฟอร์แมต — ZIP, RAR (RAR4 และ RAR5), 7Z, ตระกูล TAR ทั้งหมด, สตรีม GZ/BZ2/XZ/ZST รวมถึงตัวติดตั้ง PKG ของ macOS — ส่วน ZIP, 7Z และ TAR อีกสี่ฟอร์แมต ห่างเพียงก้าวเดียวเมื่อถึงเวลาต้องบรรจุ

ทุกไฟล์บีบอัดจะกางออกเป็นต้นไม้ไฟล์ที่ชัดเจน: ติ๊กที่โฟลเดอร์ ทั้งกิ่งก้านถูกเลือกตามไปด้วย พิมพ์คีย์เวิร์ดเดียว รายการนับพันก็หดเหลือเฉพาะไฟล์ที่คุณตามหา ไฟล์เข้ารหัส AES-256 เปิดได้ลื่นไหล — พิมพ์รหัสผ่านผิด? แค่ถามใหม่ ชื่อไฟล์ GBK ที่อ่านไม่ออกกลับมาเป็นข้อความที่อ่านได้ และการโจมตีแบบ path traversal (Zip Slip) ถูกเงียบๆ บล็อกไว้ การแตกไฟล์อัจฉริยะช่วยให้โฟลเดอร์เป็นระเบียบ งานหนักๆ วิ่งเงียบๆ ในเบื้องหลัง 42 ธีม คลิกขวาได้ทุกที่

สร้างด้วย Rust — เร็ว มั่นคง และหรูหรา การบีบอัดไฟล์ ในเวอร์ชันที่เรียบง่ายที่สุด

## ดาวน์โหลด

- [เอกสาร](https://www.oupula.com/wiki/wxarc.html)
- [ดาวน์โหลด](https://www.oupula.com/download/wxarc.html)
- [บันทึกการเปลี่ยนแปลง](https://github.com/oupula/wxarc/releases)
- [ผลิตภัณฑ์](https://www.oupula.com/products.html)

## ติดตั้งออนไลน์ (แนะนำ) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- ไลบรารีที่จำเป็น: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## คู่มือการติดตั้งด้วยตนเอง

- **wxrt-common** → `wxrt-common_*` packages (ไลบรารีที่จำเป็น)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## สารบัญ
| บท | หัวข้อ |
|---|---|
| บทที่ 1 บทนำและการเริ่มใช้งานอย่างรวดเร็ว | คุณสมบัติ ความต้องการของระบบ การติดตั้ง การเปิดใช้งานครั้งแรก |
| บทที่ 2 ภาพรวมส่วนต่อประสาน | เลย์เอาต์หน้าต่าง แถบหัวเรื่อง เมนู แถบเครื่องมือ ตารางไฟล์ แถบสถานะ |
| บทที่ 3 การเปิดและเรียกดูไฟล์บีบอัด | การเปิด การนำทางแบบต้นไม้ การเลือกไฟล์ การค้นหา การเรียงลำดับ ข้อมูลไฟล์บีบอัด |
| บทที่ 4 การแตกไฟล์ | ขอบเขต กล่องโต้ตอบแตกไฟล์ รหัสผ่าน ความขัดแย้ง การแตกไฟล์ในฐานะผู้ดูแล ความล้มเหลว |
| บทที่ 5 การบีบอัด | กล่องโต้ตอบไฟล์บีบอัดใหม่ แหล่งที่มา รูปแบบและระดับ การเข้ารหัส |
| บทที่ 6 การเพิ่มไฟล์เข้าไฟล์บีบอัด | การเพิ่มไฟล์/โฟลเดอร์ รายการที่รออยู่ การบันทึก |
| บทที่ 7 รูปแบบที่รองรับ | รูปแบบการแตกไฟล์ รูปแบบการบีบอัด การเข้ารหัสและการเข้ารหัสอักขระ ข้อจำกัดที่ทราบ |
| บทที่ 8 การตั้งค่าและการปรับแต่งส่วนบุคคล | การตั้งค่าธีม การผสานระบบ ภาพพื้นหลัง ภาษา ธีมที่กำหนดเอง คีย์แมป |
| บทที่ 9 คีย์ลัดและบรรทัดคำสั่ง | ตารางคีย์ลัดเริ่มต้น อาร์กิวเมนต์ CLI |
| บทที่ 10 ไฟล์การตั้งค่า | ทัวร์คร่าวไดเรกทอรี `~/.wxarc/` |
| บทที่ 11 การแก้ไขปัญหา | คำถามที่พบบ่อยและปัญหาที่ทราบ |

---

© 2009–2026 Oupula Tech · สงวนลิขสิทธิ์ทั้งหมด

[ผลิตภัณฑ์](https://www.oupula.com/products.html) · [เงื่อนไขการให้บริการ](https://www.oupula.com/terms.html) · [นโยบายความเป็นส่วนตัว](https://www.oupula.com/privacy.html)
