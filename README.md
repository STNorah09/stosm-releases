# STOSM — ST OS Manager

> **Dynamic Island siêu nhẹ dành cho Windows 10 (22H2+) & Windows 11** — `0.00%` Idle CPU, `< 24 MB` RAM, **100% Portable** (không cần cài đặt, không chạm Registry) và **tuyệt đối sạch Anti-Cheat**.

---

## Tải xuống (Bản Portable x64)

👉 **[Tải phiên bản mới nhất tại trang Releases](https://github.com/STNorah09/<ten-repo-public>/releases/latest)**

- **Hệ điều hành hỗ trợ:** Windows 10 (22H2 / Build 19041+) & Windows 11 (64-bit).
- **Gói tải về gồm:** `STOSM-v<Phiên bản>-Portable-x64.zip` và file kiểm tra toàn vẹn `SHA256SUMS.txt`.

---

## Bắt đầu nhanh trong 3 bước

1. **Giải nén** file `STOSM-v*-Portable-x64.zip` vào bất kỳ thư mục nào (ví dụ `D:\Tools\STOSM\`).
2. **Chạy `stosm.exe`** — thanh Dynamic Island sẽ xuất hiện ở cạnh trên màn hình.
3. **Sử dụng ngay:**
   - Rê chuột vào Pill hoặc bấm **`Alt + Space`** để mở Đảo.
   - Bấm biểu tượng **`[⚙]`** trên Đảo (hoặc mở **`stosm-studio.exe`**) để tùy chỉnh kính, phím tắt và dự án.
   - Vào **Tab `5. Hệ thống & Portable`** trong Studio để bật **Khởi động cùng Windows** và **Thông báo Windows 1-Click**.

---

## Vì sao chọn STOSM?

| Tiêu chí | Điểm nổi bật |
| :--- | :--- |
| **Siêu nhẹ** | **`0.00%` CPU khi đứng yên**, chiếm **`< 24 MB` RAM** — không chạy trình duyệt ẩn hay Electron |
| **Kính mờ 4 lớp sắc nét** | Direct2D + DirectComposition với 4 bộ giao diện: **Obsidian Frost**, **Midnight Sapphire**, **Smoked Graphite** và **Classic** |
| **An toàn cho game thủ** | **100% sạch Anti-Cheat** (không dùng keyboard/mouse hook cấp thấp, không đọc bộ nhớ tiến trình khác) — tự ẩn tức thì `< 1ms` khi vào game hoặc video toàn màn hình |
| **100% Portable** | Toàn bộ cấu hình lưu gọn trong thư mục `data/` cạnh file `.exe`, **không ghi Registry** |

---

## Tính năng chính

### Dynamic Mini Pill thông minh
- **Tự đổi ngữ cảnh theo độ ưu tiên:** Thanh âm lượng nhanh → Nhắc hết giờ Timer (rê chuột để tắt) → Toast thông báo → Cuộc gọi đang diễn ra → Hẹn giờ / Nhạc đang phát → Đồng hồ tối giản & chấm cảnh báo Mic/Camera/Awake.
- **Đang phát nhạc/video** *(Spotify, YouTube trên Chrome/Edge/Firefox, VLC...)*: hiển thị ảnh bìa không viền + **sóng nhạc 5 vạch** chuyển động theo âm thanh thực và quầng sáng lấy theo màu chủ đạo ảnh bìa.
- **Linh hoạt mọi góc màn hình:** Kéo thả neo từ tính ở mọi cạnh/màn hình; hỗ trợ **Luôn hiện Pill**, **Vạch mảnh 4px (EdgeLip)** hoặc **Tự lặn thông minh (Smart Auto-Vanish)**.

### 7 Tab gọn gàng (biểu tượng sắc nét, rê chuột hiện tên)
1. **Launcher (`Alt+Space`):** Tìm kiếm nhanh hỗ trợ tiếng Việt (tương thích UniKey), mở app, thư mục, lệnh Terminal và mục gần đây.
2. **Media:** Điều khiển nhạc/video, thanh âm lượng nhanh, ảnh bìa lớn, sóng nhạc và thanh tua tương tác.
3. **Thông báo:** Xem thông báo Action Center *(Zalo, Messenger, Email...)*, click trực tiếp để nhảy tới ứng dụng liên quan và tự thu gọn Đảo.
4. **File Shelf:** Khay kéo-thả tạm thời cho tập tin/thư mục (hỗ trợ Copy hoặc Move, kéo ngược ra ứng dụng khác).
5. **Controls:** Chỉnh âm lượng tổng, tắt tiếng Mic, đổi nhanh loa/tai nghe, bật **Awake** (chống tắt màn hình) và thao tác nguồn xác nhận 2 bước.
6. **Timer:** Hẹn giờ nhanh (5/15/25/45 phút), gắn nhãn ngắn hiển thị ngay trên Mini Pill, tự tạm dừng nhạc khi hết giờ.
7. **System:** Theo dõi CPU/RAM, Top tiến trình (bảo vệ tiến trình hệ thống), theo dõi cổng Dev (`3000`, `5173`, `8000`, `8080`...) và lối tắt dự án.

---

## Bật Thông báo Windows (Tùy chọn — 1-Click)

Mặc định STOSM chạy hoàn toàn không cần cài đặt. Nếu muốn Tab **Thông báo** đọc được thông báo từ Windows Action Center:
1. Mở **`stosm-studio.exe`** → chọn **Tab `5. Hệ thống & Portable`**.
2. Bấm **`Bật / Cập nhật vị trí Thông báo`** và xác nhận quyền Administrator (UAC).
3. Khởi động lại `stosm.exe` → mở **Tab Thông báo (biểu tượng quả chuông)** và bấm cho phép khi Windows hỏi.

*(Nếu sau này bạn di chuyển thư mục Portable sang ổ đĩa khác, chỉ cần bấm lại nút **`Bật / Cập nhật vị trí Thông báo`** là xong.)*

---

## Kiểm tra toàn vẹn file tải về (SHA-256)

Mở PowerShell tại thư mục tải về và đối chiếu mã hash với file `SHA256SUMS.txt` đi kèm trong Release:

```powershell
Get-FileHash .\STOSM-v1.0.0-Portable-x64.zip -Algorithm SHA256
```

---

## Gỡ bỏ hoàn toàn

1. Nếu đã bật **Khởi động cùng Windows** hoặc **Thông báo Windows**, mở `stosm-studio.exe` → **Tab 5** → tắt Khởi động cùng Windows và bấm **`Gỡ Thông báo`**.
2. Đóng `stosm.exe` (bấm `[×]` 2 lần trên Đảo hoặc chuột phải biểu tượng ở khay hệ thống → Exit).
3. Xóa thư mục đã giải nén — không để lại rác hay khóa Registry nào trên máy.

---

## Phản hồi & Báo lỗi

Nếu gặp lỗi hoặc muốn góp ý tính năng, vui lòng mở mục **[Issues](https://github.com/STNorah09/<ten-repo-public>/issues)** kèm phiên bản Windows (Win 10/11) và phiên bản STOSM đang dùng.

## Giấy phép

MIT License.
