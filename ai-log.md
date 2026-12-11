# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Hãy đọc tệp d:\Downloads\BTVN\ss05\ex03\starter-booking-app\AGENTS.md và mã nguồn hiện có trong d:\Downloads\BTVN\ss05\ex03\starter-booking-app, rồi dựng thêm màn "Lịch theo phòng" cho lễ tân sử dụng để xem nhanh ai đặt phòng nào vào giờ nào khi trả lời điện thoại.`<br>`Làm đúng toàn bộ quy ước trong AGENTS.md, giữ nguyên hoạt động của 3 màn hiện tại, chạy npm run build trong thư mục dự án để kiểm tra, và báo cáo ngắn gọn các tệp đã sửa/thêm cùng kết quả build.` | Agent hội thoại mới tạo `src/formatDate.js`, `src/RoomSchedule.jsx`, cập nhật `src/MyBookings.jsx`, `src/main.jsx`, `server/index.js`, chạy `npm run build` (mã thoát 0, 33 modules) và `node --check server/index.js` (mã thoát 0). | Đọc lại toàn bộ 5 tệp đã thêm/sửa, chạy lại `npm run build`, gọi kiểm thử API (`GET /api/bookings`, `?owner=Nam`, `?roomId=1`, `?roomId=3`) và bấm kiểm thử trực tiếp cả 4 màn trên trình duyệt ở `http://localhost:5192`, lưu ảnh chụp vào `evidence/`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch hay thiếu so với `AGENTS.md`.
- Phát hiện bằng cách nào:
  - Đọc trực tiếp mã nguồn `src/formatDate.js`, `src/RoomSchedule.jsx`, `src/MyBookings.jsx`, `src/main.jsx`, `server/index.js`.
  - Chạy `npm run build` trong `starter-booking-app` (thành công, mã thoát `0`, 33 modules, xuất `dist/`).
  - Kiểm thử API trực tiếp và bấm kiểm tra trên trình duyệt cho cả 4 màn (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`, `Lịch theo phòng`) với 0 lỗi console.
- Đã xử lý và kiểm lại ra sao: Không cần sửa lại mã nguồn từ agent; giữ nguyên bản cài đặt sạch, xóa `server/data.db` tạm sau khi test để giữ dữ liệu khởi tạo ban đầu cho lần chạy kế tiếp.

## 3. Bảng đối chiếu từng dòng quy ước trong `AGENTS.md`

| Dòng quy ước trong `starter-booking-app/AGENTS.md` | Đạt hay không | Đã bấm / đã kiểm gì |
|---|---|---|
| 1. Ngôn ngữ UI và thông báo lỗi dùng tiếng Việt có dấu; tái sử dụng class trong `src/styles.css`, giữ nguyên hành vi 3 màn đã có. | Đạt | Mở và kiểm tra text hiển thị trên cả 4 màn (`Phòng họp`, `Đặt phòng họp`, `Lịch của tôi`, `Lịch theo phòng`), kiểm tra `RoomSchedule.jsx` tái sử dụng `.status-text`, `.error-text`, `.empty-state`, `.booking-list`, `.booking-card`, `.booking-title`, `.booking-room`, `.booking-time` và không đổi CSS. |
| 2. Thêm tab `"Lịch theo phòng"` vào `.app-nav` trong `src/main.jsx` và hiển thị tiêu đề H1 `"Lịch theo phòng"` khi mở màn này. | Đạt | Bấm nút `"Lịch theo phòng"` trên thanh điều hướng `.app-nav`; xác nhận thẻ `<h1>` đổi thành `Lịch theo phòng` (ảnh `evidence/05-lich-theo-phong-sen.png`). |
| 3. Màn `"Lịch theo phòng"` tải phòng từ `GET /api/rooms` vào bộ chọn phòng và mặc định chọn phòng đầu tiên sau khi tải xong. | Đạt | Khi vừa bấm tab `"Lịch theo phòng"`, ô chọn `<select id="room-schedule-select">` tự động chọn sẵn `Phòng Sen (6 người)` với đầy đủ 3 tùy chọn từ `GET /api/rooms`. |
| 4. Chỉ hiển thị lịch chưa hủy (`cancelled_at IS NULL`) của phòng đang chọn, sắp xếp tăng dần theo ngày rồi giờ bắt đầu. | Đạt | Đặt thêm lịch `"Họp giao ban sáng"` (`2026-12-14`, `08:00–08:45`) ở Phòng Sen rồi đổi thành `08:00–08:50`; mở `"Lịch theo phòng"` thấy `"Họp giao ban sáng"` (`08:00–08:50`) xếp trước `"Họp nhóm tuần"` (`09:00–10:00`). Hủy lịch `"Demo cho khách"` của Phòng Mai ở `"Lịch của tôi"`, rồi chọn `Phòng Mai (20 người)` trên `"Lịch theo phòng"` thì lịch đã hủy không còn xuất hiện. |
| 5. Nếu mở rộng `GET /api/bookings` với `?roomId=`, phải giữ nguyên kết quả khi gọi không tham số hoặc với `?owner=`. | Đạt | Gọi trực tiếp `GET /api/bookings` (trả về 3 lịch chưa hủy của tất cả phòng), `GET /api/bookings?owner=Nam` (trả về 2 lịch của Nam), `GET /api/bookings?roomId=1` (2 lịch Phòng Sen) và `GET /api/bookings?roomId=3` (mảng rỗng `[]`). |
| 6. Mỗi thẻ lịch (`.booking-card`) phải hiện tên người đặt (`owner`), nội dung (`title`) và ngày giờ dạng `"Thứ ..., dd/mm · HH:MM–HH:MM"`. | Đạt | Kiểm tra thẻ trên Phòng Sen (`Họp giao ban sáng` / `Người đặt: Nam` / `Thứ Hai, 14/12 · 08:00–08:50`) và khi chọn `Phòng Trúc (10 người)` (`Phỏng vấn` / `Người đặt: Hà` / `Thứ Hai, 14/12 · 13:30–14:30`). |
| 7. Tách hàm `formatDate` dùng chung cho `MyBookings.jsx` và màn mới, không viết lặp logic định dạng ngày. | Đạt | Kiểm tra mã nguồn: `src/formatDate.js` export `formatDate`, cả `src/MyBookings.jsx` và `src/RoomSchedule.jsx` đều import từ `./formatDate.js`, không có bản sao `formatDate` nào khác. |
| 8. Khi phòng không có lịch, hiển thị `.empty-state` với lời nhắn tiếng Việt; có `.status-text` khi đang tải và `.error-text` khi lỗi API. | Đạt | Sau khi hủy lịch Phòng Mai, bấm chọn `Phòng Mai (20 người)` trong `<select>` và thấy khung `.empty-state` hiển thị `"Phòng này chưa có lịch đặt nào."` (ảnh `evidence/06-lich-theo-phong-mai-rong.png`); đọc `RoomSchedule.jsx` xác nhận có nhánh `.status-text` và `.error-text`. |
| 9. Màn `"Lịch theo phòng"` chỉ để xem: không có nút hay thao tác thêm mới, đổi giờ hoặc hủy lịch. | Đạt | Kiểm tra DOM trên màn `"Lịch theo phòng"`: không có nút đặt phòng, đổi giờ hay hủy lịch trong vùng nội dung, chỉ có 4 nút điều hướng trên header. |
| 10. Trước khi bàn giao phải chạy `npm run build` thành công (mã thoát 0) và kiểm tra cả 4 màn không phát sinh lỗi runtime. | Đạt | Chạy `npm run build` thành công (`exit 0`, 33 modules, 1.05s) và kiểm tra console trình duyệt qua cả 4 màn đều 0 lỗi. |

## 4. Kiểm tra lại 3 màn cũ

| Màn | Thao tác đã bấm | Kết quả | Ảnh bằng chứng |
|---|---|---|---|
| Phòng họp | Mở trang mặc định, xem 3 thẻ phòng (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`), bấm `"Đặt phòng này"` trên Phòng Sen | Chạy bình thường, chuyển sang màn Đặt phòng với Phòng Sen được chọn sẵn | `evidence/01-phong-hop.png` |
| Đặt phòng | Nhập `"Họp giao ban sáng"`, ngày `2026-12-14`, giờ `08:00`–`08:45`, bấm `"Đặt phòng"` | Hiện thông báo `"Đã đặt phòng"`, dữ liệu lưu thành công | `evidence/02-dat-phong.png` |
| Lịch của tôi | Bấm tab `"Lịch của tôi"`, bấm `"Đổi giờ"` đổi sang `08:00–08:50` rồi `"Lưu giờ"`; bấm `"Hủy lịch"` → `"Chắc chắn hủy"` trên `"Demo cho khách"` | Đổi giờ cập nhật đúng, hủy lịch xóa thẻ khỏi danh sách, 0 lỗi console | `evidence/03-lich-cua-toi.png`, `evidence/04-lich-cua-toi-sau-huy.png` |
