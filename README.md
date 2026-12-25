# STOSM — ST OS Manager (v1.0.1)

> **Dynamic Island gọn nhẹ viết bằng Rust dành riêng cho Windows 10 (22H2+) & Windows 11** — chạy `0.00%` Idle CPU khi đứng yên, `< 24 MB` RAM, 100% Portable (không đụng Registry) và an toàn với game Anti-Cheat.

---

## Tải về & Chạy nhanh (3 bước)

1. Mở mục **Releases** trên trang GitHub này để tải gói **`STOSM-v1.0.1-Portable-x64.zip`** kèm **`SHA256SUMS.txt`**.
2. Kiểm tra toàn vẹn tệp tải về *(khuyên dùng)* bằng PowerShell:
   ```powershell
   Get-FileHash .\STOSM-v1.0.1-Portable-x64.zip -Algorithm SHA256
   ```
   *(So khớp mã hash in ra với nội dung trong `SHA256SUMS.txt`).*
3. Giải nén toàn bộ vào một thư mục cố định (ví dụ `D:\Tools\STOSM\`) và chạy:
   - **`stosm.exe`** — Khởi chạy Dynamic Island trên màn hình (mọi thiết lập cá nhân lưu gọn trong thư mục `data\` đi kèm).
   - **`stosm-studio.exe`** *(hoặc bấm biểu tượng bánh răng `[⚙]` trên Đảo)* — Tùy chỉnh giao diện kính mờ, phím tắt, dự án Launcher, Khởi động cùng Windows và Thông báo Windows 1-Click.

---

## Tính năng chính

- **Dynamic Pill thông minh & Tùy chọn Super Mini:**
  - Tự động hiển thị theo ngữ cảnh: **Thanh âm lượng (Volume HUD)**, **Báo hết giờ Timer**, **Cuộc gọi (`Zalo`, `Google Meet`, `Discord`, `Teams`, `Zoom`, `Messenger`,...)**, **Toast Thông báo**, **Đếm ngược Timer**, **Nhạc & Sóng nhạc 5 vạch trực tiếp** kèm màu chủ đạo từ ảnh bìa, và **Đồng hồ tối giản + Chấm Privacy Mic/Cam**.
  - Có thể bật **Super Mini Pill (`78×30 DIP`)** trong Studio để thu siêu gọn chỉ còn đồng hồ lúc rảnh, tự giãn lên khi có nhạc/cuộc gọi/hẹn giờ.
  - Hỗ trợ **3 chế độ chờ** (`Luôn hiện Pill`, `Vạch mảnh 4px`, `Tự lặn thông minh + Touch Offset`) và **kéo thả tự do** cả lúc thu gọn lẫn khi đang mở rộng (`540×260 DIP`).
- **4 Preset kính mờ Liquid Glass:** `Obsidian Frost`, `Midnight Sapphire`, `Smoked Graphite`, `Classic` — tùy chỉnh thêm độ đục và độ mờ sương kính cho thẻ nội dung bên trong.
- **7 Tab tiện ích mở nhanh (`Alt+Space` hoặc rê/click vào Pill):**
  1. **Launcher:** Mở nhanh ứng dụng, thư mục, Windows Terminal, tìm kiếm tiếng Việt có/không dấu (hỗ trợ UniKey/IME).
  2. **Media:** Điều khiển phát/tạm dừng/chuyển bài, thanh tua, ảnh bìa và âm lượng nhanh.
  3. **Thông báo:** Đọc thông báo từ Windows Action Center (kích hoạt 1-click trong **Studio → Tab 5: Hệ thống & Portable**).
  4. **File Shelf:** Khay kéo-thả file/thư mục tạm hai chiều (`Move` hoặc `Copy`, tối đa `200` mục, không chiếm RAM chứa nội dung file).
  5. **Controls:** Âm lượng tổng, bật/tắt Mic nhanh, trạng thái cuộc gọi, chuyển thiết bị phát âm thanh, chế độ giữ sáng màn hình (**Awake**) và nút nguồn xác nhận 2 bước.
  6. **Timer:** Hẹn giờ nhanh (`1–180` phút), tự tạm dừng nhạc khi hết giờ kèm chuông báo nhẹ.
  7. **System:** Theo dõi CPU/RAM, top tiến trình và danh sách cổng Dev đang mở.
- **Thân thiện game & An toàn:** Tự ẩn ngay khi có ứng dụng/game toàn màn hình, không cài hook bàn phím/chuột cấp thấp (`WH_*_LL`) hay đọc bộ nhớ tiến trình game.

---

## Điểm mới ở phiên bản v1.0.1

- **Nhận diện cuộc gọi toàn diện hơn:** Hỗ trợ cuộc gọi đến (`Cuộc gọi đến`), cuộc gọi đi Zalo trước khi mở mic (`Đang gọi...`) và đếm thời lượng kèm biểu tượng tắt mic cho Zalo, Google Meet (kể cả Cốc Cốc/PWA), Discord, Teams, Zoom, Messenger...
- **Tùy biến giao diện sâu hơn:** Thêm tùy chọn **Super Mini Pill**, kéo thả **Panel mở rộng**, chỉnh **độ đục/mờ thẻ nội dung bên trong**, và đặt thứ tự ưu tiên **#1 → #2 → #3** kèm icon phụ trên Mini Pill.
- **Khắc phục lỗi hiển thị & ổn định 24/7:** Sửa triệt để lỗi Đảo bị tụt lớp hiển thị sau Sleep/Lock/`Win+D` hoặc kẹt nhận nhầm fullscreen, sửa lỗi bấm Tray liên tiếp bị cắt khung `230×40`, bổ sung mục chẩn đoán nhanh trên menu Tray, và hợp nhất trạng thái Thông báo Windows chính xác theo tiến trình đang chạy trong Studio Tab 5.

---

## Yêu cầu hệ thống & Bản quyền

- **Hệ điều hành:** Windows 10 (22H2 / Build 19041 trở lên) hoặc Windows 11 — kiến trúc **64-bit (`x64`)**. *(Để dùng tính năng Thông báo Windows 1-Click cần Windows Administrator khi đăng ký gói cục bộ trong Studio Tab 5).*
- **Bản quyền:** Phần mềm phát hành phục vụ mục đích tải về và sử dụng cá nhân (*All Rights Reserved* — không phân phối lại hoặc dùng cho mục đích thương mại khi chưa được phép).
