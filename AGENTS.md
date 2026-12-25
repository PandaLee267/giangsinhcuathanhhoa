# Ghi chú dự án — Thiệp Giáng Sinh (PandaLee → Hứa Thị Thanh Hoa)

File này tóm tắt toàn bộ trạng thái để phiên chat mới nắm ngay, không cần đọc lại lịch sử.

## Trạng thái hiện tại
- **Đã xong, sẵn sàng up GitHub Pages.** Chưa deploy thử, chưa test trên điện thoại thật.
- Thư mục này **không phải git repo**, máy không có Node/npm. Mọi thứ là HTML/CSS/JS thuần trong một file `index.html` (~111 KB, không build).
- File trong thư mục: `index.html`, `anh-1.jpg` … `anh-7.jpg`, `nhac-giang-sinh.mp3` (~5 MB), `og-preview.jpg` (1200×630), `README.md`, `AGENTS.md`.

## Yêu cầu & quyết định của chủ dự án
- Thiệp cá nhân hoá: **PandaLee** gửi **Hứa Thị Thanh Hoa**. Biệt danh trong thư: người nhận là **"Khỉ già"**, người gửi là **"Gấu thúi"**; ký tên vẫn là PandaLee, `signOff: "Thương mến,"`.
- Phong cách: đỏ Giáng Sinh, xanh thông đậm, trắng tuyết, vàng kim loại; font **Great Vibes** (script, có subset tiếng Việt) + **Quicksand** (Google Fonts); cảm giác editorial/premium.
- Luồng bắt buộc:
  1. Mở web → **nhạc phát ngay** (nếu trình duyệt chặn tự phát thì tự phát ở cú chạm/bấm phím đầu tiên).
  2. Màn hộp quà → bấm hộp quà → **quiz 4 câu**, trả lời đúng hết mới vào thiệp. Đáp án: `PandaLee`/`Panda`; `Khỉ già`; `Gấu thúi`; `Hứa Thị Thanh Hoa`/`Thanh Hoa`. Chuẩn hoá bỏ hoa/thường, dấu, dấu câu, khoảng trắng. Sai thì rung; gợi ý tự hiện sau 2 lần sai hoặc bấm "Gợi ý".
  3. Thư hiện kiểu máy đánh chữ → chờ 10 giây (có nút "Hiện hết chữ" để bỏ qua đánh máy) → thư gấp bay đi, thiệp mờ dần.
  4. **Ảnh bay xuyên không gian**: 20 ảnh nhỏ (nhân bản ngẫu nhiên từ 7 ảnh gốc `anh-1..7.jpg`), tỏa theo 10 hướng đều quanh tâm, mỗi hướng 2 ảnh nối đuôi cách nửa vòng đời (9 giây/vòng), phóng to dần + mờ dần khi vươn tới mép, lặp lại. Giữa màn hình là tên 2 dòng chéo **"Hứa Thị" / "Thanh Hoa"**, kicker "Mùa Giáng Sinh", dòng "Chúc bạn một mùa Giáng Sinh an lành". Ảnh nằm sau khối tên (`.flight-center` z-index 36). Chạm ảnh đang bay (opacity ≥ 0.5) để mở lightbox.
  5. Nút "Mở lại món quà" reset về màn hộp quà (nhạc không dừng khi reset).
- `prefers-reduced-motion`: bỏ gấp thư, ảnh bay, lightbox.
- Đã bỏ mục "Kỷ niệm của chúng mình" và chữ footer; footer chỉ còn nút mở lại.

## Chi tiết kỹ thuật quan trọng
- Toàn bộ nội dung chỉnh trong khối `CONFIG` (tìm `⭐ CHỈNH SỬA NỘI DUNG TẠI ĐÂY ⭐`) trong `<script>` cuối `index.html`.
- Hàm chính: `onGiftClick`, `showQuiz`, `checkQuizAnswer`, `revealCard`, `playTypewriter`, `skipTyping`, `onLetterDone`, `foldLetterAway`, `startPhotoFlight`, `stopPhotoFlight`, `openLightbox`, `closeLightbox`, `replay`, `setMusic`, `fallbackToSynth`, `fitScriptLines`, `normalizeAnswer`, `isCorrectAnswer`.
- DOM chính: `#bgMusic`, `#giftBtn`, `#quizOverlay`, `#photoFlight`, `#flightCenter`, `#flightNameTop`, `#flightNameBottom`, `#photoLightbox`, `#lightboxImg`, `#replayBtn`, `#musicBtn`, `#skipBtn`, `.postcard`, `#letter`, `#letterBody`.
- **Nhạc:** `CONFIG.musicUrl = "nhac-giang-sinh.mp3"`. Cuối `<script>`: `setMusic(true)` ngay khi khởi tạo + listener `pointerdown`/`keydown` `{once:true}` để phát lại nếu bị chặn. `setMusic` bỏ `muted` trước khi `play()`, lỗi `NotAllowedError` thì giữ `wantsMusic = false`; lỗi khác/file hỏng → `fallbackToSynth()` (Jingle Bells Web Audio). Trong `startPhotoFlight` vẫn còn timeout 900ms dự phòng bật nhạc nếu lúc đó chưa phát và người dùng chưa chủ động tắt (`musicTouched`). `onGiftClick` chỉ prime muted nếu nhạc chưa phát.
- **Gấp thư:** `.folding` → 1250ms `startPhotoFlight()` → 1500ms `.postcard.leaving` → 1980ms ẩn thư → 2700ms `.postcard.gone`; chống race bằng token `foldRun`; `replay()` dọn timer/class.
- **Ảnh bay:** kích thước `pw` ~92–118px desktop / 60–76px mobile; 10 hướng (8 nếu `vh < 340`); `phase = k/2 ± 0.025`; hiện rõ trong khoảng `p ∈ [0.28, 1)`; `scale = 0.25 + 0.95*((p-0.28)/0.72)`; `dx = cos*p*(vw/2-6)`, `dy = sin*p*(vh/2-6)`; xoay ngẫu nhiên ±9°; mỗi lần mở xáo trộn ảnh bằng Fisher–Yates.
- **Nạp trước ảnh:** ngay cuối khối khởi tạo, `CONFIG.photos.forEach((p) => { if (p && p.src) new Image().src = p.src; })`. Đã kiểm chứng qua HTTP cục bộ: cả 7 ảnh `anh-1..7.jpg` được tải ngay lúc mở trang (trước khi bấm hộp quà). Ở `file://` Chrome không ghi resource timing cho file nội bộ nên đừng lấy đó làm bằng chứng.
- **SEO/share:** `<head>` có `og:title/description/image` + `twitter:card` + favicon SVG inline. `og:image` và `twitter:image` đang là đường dẫn tương đối `og-preview.jpg` — **sau khi deploy phải đổi thành URL tuyệt đối** `https://<tài-khoản>.github.io/<tên-repo>/og-preview.jpg` (xem README).
- Font script tự co giãn/wrap bằng `fitScriptLines()` (dưới 20px thì xuống dòng).

## Cách kiểm tra nhanh
- Mở bằng in-app browser: `tools.browser.tabs.open({ path: "index.html" })` (đường dẫn thư mục có dấu tiếng Việt nên headless Chrome `file://` đôi khi lỗi; in-app browser chạy tốt).
- Luồng test: đợi ~2s xem `#bgMusic` `paused:false` → click `#giftBtn` → đợi 1.4s → nhập lần lượt 4 đáp án vào `#quizAnswer`, submit `#quizForm button`, đợi ~1s mỗi câu → đợi 1.5s → click `#skipBtn` → đợi ~12.5s → đo ảnh bay: đếm cặp chồng lấp bounding rect (kỳ vọng 0), tổng 20 ảnh, tên giữa màn hình đúng, nhạc vẫn phát → click `#replayBtn` kiểm tra reset.
- Lưu ý: headless `--virtual-time-budget` không tiến rAF ổn định; tab in-app ở viewport dọc nhỏ đôi khi không chạy nhịp hình. Đo ảnh bay thực tế đã đạt 0 chồng lấp ở 1000×700 và 800×656 (desktop/landscape).

## Việc còn lại / lưu ý
- Deploy GitHub Pages (README hướng dẫn từng bước) rồi cập nhật URL tuyệt đối cho `og:image`/`twitter:image`.
- Chưa test trên Safari/điện thoại thật: chính sách tự phát nhạc khác nhau; nút "Bật nhạc" góc phải luôn có để bật thủ công.
- **Bản quyền nhạc:** file MP3 là bản tải YouTube; repo public (GitHub Pages bản Free yêu cầu public) có nguy cơ bị gỡ. Khuyến nghị thay nhạc không bản quyền hoặc để `musicUrl: ""` (tự chơi Jingle Bells synth).
- `AGENTS.md` chỉ để lưu ngữ cảnh cho chat mới; có thể xóa trước khi up nếu không muốn đưa lên repo.
