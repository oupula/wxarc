# WxArc — Nén và giải nén, đúng như vốn dĩ

[![Latest version](https://api.oupula.com/product/wxarc/release?style=titanium&size=tiny)](https://github.com/oupula/wxarc/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

Công cụ nén/giải nén đa nền tảng, sinh ra cho desktop. Mười ba định dạng mở ngay lập tức — ZIP, RAR (RAR4 và RAR5), 7Z, cả họ TAR, các luồng GZ/BZ2/XZ/ZST, thậm chí cả bộ cài PKG của macOS — còn ZIP, 7Z và bốn định dạng TAR chỉ cách một bước khi đến lúc đóng gói.

Mỗi file nén mở ra thành một cây thư mục rõ ràng: đánh dấu một thư mục, cả nhánh con theo cùng; gõ một từ khóa, nghìn mục thu hẹp đúng về mục bạn cần. File AES-256 mở không vướng víu — gõ sai mật khẩu? Chỉ cần hỏi lại. Tên file GBK loạn mã trở lại văn bản đọc được, và tấn công path traversal (Zip Slip) bị chặn lặng lẽ. Giải nén thông minh giữ thư mục gọn gàng, tác vụ nặng chạy im lặng ở nền. 42 giao diện, tích hợp chuột phải ở mọi nơi.

Xây bằng Rust — nhanh, vững, thanh lịch. Nén file, ở bản đơn giản nhất.

## Tải xuống

- [Tài liệu](https://www.oupula.com/wiki/wxarc.html)
- [Tải xuống](https://www.oupula.com/download/wxarc.html)
- [Nhật ký thay đổi](https://github.com/oupula/wxarc/releases)
- [Sản phẩm](https://www.oupula.com/products.html)

## Cài đặt trực tuyến (khuyến nghị) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxarc
```

- Thành phần phụ thuộc: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Hướng dẫn cài đặt thủ công

- **wxrt-common** → `wxrt-common_*` packages (Thành phần phụ thuộc)
- `*.deb` — `sudo apt install ./wxarc*.deb`
- `*.rpm` — `sudo dnf install ./wxarc*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxarc*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxarc*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxarc*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Mục lục
| Chương | Chủ đề |
|---|---|
| Chương 1 Giới thiệu và Bắt đầu nhanh | Tính năng, yêu cầu hệ thống, cài đặt, khởi động lần đầu |
| Chương 2 Tổng quan giao diện | Bố cục cửa sổ, thanh tiêu đề, menu, thanh công cụ, bảng tệp, thanh trạng thái |
| Chương 3 Mở và duyệt tệp nén | Mở tệp nén, điều hướng cây, chọn tệp, tìm kiếm, sắp xếp, thông tin tệp nén |
| Chương 4 Giải nén | Phạm vi, hộp thoại giải nén, mật khẩu, xung đột, giải nén quyền quản trị, lỗi |
| Chương 5 Nén | Hộp thoại Tệp nén mới, nguồn, định dạng và mức nén, mã hóa |
| Chương 6 Thêm tệp vào tệp nén | Thêm tệp/thư mục, danh sách chờ, lưu |
| Chương 7 Các định dạng được hỗ trợ | Định dạng giải nén, định dạng nén, mã hóa và bảng mã, giới hạn đã biết |
| Chương 8 Cài đặt và cá nhân hóa | Tùy chọn giao diện, tích hợp hệ thống, ảnh nền, ngôn ngữ, chủ đề tùy chỉnh, bản đồ phím |
| Chương 9 Phím tắt và dòng lệnh | Bảng phím tắt mặc định, đối số CLI |
| Chương 10 Tệp cấu hình | Đi tham quan thư mục `~/.wxarc/` |
| Chương 11 Xử lý sự cố | Hỏi đáp và vấn đề đã biết |

---

© 2009–2026 Oupula Tech · Bảo lưu mọi quyền

[Sản phẩm](https://www.oupula.com/products.html) · [Điều khoản dịch vụ](https://www.oupula.com/terms.html) · [Chính sách bảo mật](https://www.oupula.com/privacy.html)
