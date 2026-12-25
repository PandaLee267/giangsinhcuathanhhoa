# 🎄 Giáng Sinh An Lành — Gửi Hứa Thị Thanh Hoa

Thiệp Giáng Sinh tương tác một trang, viết bằng HTML + CSS + JavaScript thuần (không cần cài đặt, không build).
PandaLee gửi tặng Hứa Thị Thanh Hoa: mở hộp quà → trả lời 4 câu hỏi riêng tư → đọc thư → thư gấp bay đi → ảnh kỷ niệm bay xuyên màn hình quanh tên người nhận.

## Mở thử ngay

Nhấp đúp `index.html` để mở bằng trình duyệt. Toàn bộ ảnh và nhạc nằm cùng thư mục nên chạy offline vẫn được (riêng font chữ tải từ Google Fonts, mất mạng sẽ dùng font dự phòng).

## Đưa lên GitHub Pages

1. Tạo repository mới trên GitHub, đưa **toàn bộ file trong thư mục này** lên nhánh `main` (kéo thả trên web GitHub cũng được).
2. Vào **Settings → Pages → Build and deployment**: chọn **Deploy from a branch**, branch `main`, thư mục `/ (root)` → **Save**.
3. Chờ 1–2 phút, link có dạng `https://<tài-khoản>.github.io/<tên-repo>/`.
4. **Cập nhật ảnh xem trước khi chia sẻ link:** mở `index.html`, tìm 2 dòng `og:image` và `twitter:image` trong `<head>`, đổi `og-preview.jpg` thành URL đầy đủ, ví dụ `https://<tài-khoản>.github.io/<tên-repo>/og-preview.jpg`. Khi dán link vào Zalo/Facebook/Messenger sẽ hiện tấm thiệp xem trước thay vì nền trống.
5. (Tùy chọn) thêm `<meta property="og:url" content="https://<tài-khoản>.github.io/<tên-repo>/">`.

> **Lưu ý bản quyền nhạc:** `nhac-giang-sinh.mp3` là bản nhạc thương mại tải từ YouTube. Với tài khoản GitHub Free, GitHub Pages chỉ chạy cho repo **public**, nên file này có thể bị gỡ vì bản quyền. Cách an toàn: thay bằng bản nhạc không bản quyền (hoặc tự thu), hoặc để `musicUrl: ""` — trang sẽ tự chơi "Jingle Bells" bằng hộp nhạc Web Audio.

## Chỉnh sửa nội dung

Mở `index.html`, cuộn tới khối **`⭐ CHỈNH SỬA NỘI DUNG TẠI ĐÂY ⭐`** trong thẻ `<script>` cuối file:

| Trường trong `CONFIG` | Ý nghĩa |
| --- | --- |
| `recipient`, `sender` | Tên người nhận / người gửi (tự hiện trên bìa, thư, tên giữa màn hình ảnh bay) |
| `greeting` | Các đoạn lời chúc, hiện lần lượt kiểu máy đánh chữ |
| `signOff`, `ps` | Lời ký tên và tái bút (`""` để ẩn tái bút) |
| `quiz` | 4 câu hỏi kiểm tra: `question`, `answers` (mọi cách trả lời đúng, không phân biệt hoa/thường, dấu, khoảng trắng), `hint` |
| `photos` | Danh sách ảnh bay + xem lớn (`src` là tên file cùng thư mục, `caption` để `""` nếu không cần chú thích) |
| `musicUrl` | Tên file hoặc link MP3; để `""` để dùng nhạc synth |

Muốn đổi tông màu: sửa các biến trong `:root` ở đầu `<style>`. Chữ lớn trên bìa thiệp: sửa trong `<section class="cover">`.

## Cấu trúc file

| File | Vai trò |
| --- | --- |
| `index.html` | Toàn bộ thiệp (HTML + CSS + JS + `CONFIG` trong một file) |
| `anh-1.jpg` … `anh-7.jpg` | 7 ảnh kỷ niệm (được nhân bản ngẫu nhiên thành 20 ảnh bay) |
| `nhac-giang-sinh.mp3` | Nhạc nền, phát ngay khi mở web (nếu trình duyệt cho phép) |
| `og-preview.jpg` | Ảnh xem trước 1200×630 khi chia sẻ link |

## Ghi chú vận hành

- **Nhạc tự phát:** trang thử phát nhạc ngay khi tải; nếu trình duyệt chặn tự phát trước tương tác đầu tiên, nhạc sẽ tự mở ở cú chạm/bấm phím đầu tiên. Nút loa ở góc phải luôn bật/tắt được.
- **Trả lời đúng hết 4 câu mới vào được thiệp.** Sai sẽ rung ô trả lời, gợi ý tự hiện sau 2 lần sai hoặc bấm "Gợi ý".
- **Ảnh bay:** 20 ảnh (nhân bản từ 7 ảnh gốc, xáo trộn mỗi lần mở) tỏa theo 10 hướng, mỗi hướng 2 ảnh nối đuôi cách nửa vòng đời nên không dính nhau; chạm vào ảnh đang bay để xem lớn.
- **Máy yếu / tắt hiệu ứng chuyển động** (`prefers-reduced-motion`): bỏ hiệu ứng gấp thư, ảnh bay và lightbox.
- **"Mở lại món quà"** ở cuối trang đưa về màn hộp quà ban đầu (nhạc vẫn đang phát).
- Không cần Node, npm hay bước build. Tổng dung lượng ~6,7 MB.
