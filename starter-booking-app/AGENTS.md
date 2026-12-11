# Quy ước dự án starter-booking-app

- Ngôn ngữ UI và thông báo lỗi dùng tiếng Việt có dấu; tái sử dụng class trong src/styles.css, giữ nguyên hành vi 3 màn đã có.
- Thêm tab "Lịch theo phòng" vào .app-nav trong src/main.jsx và hiển thị tiêu đề H1 "Lịch theo phòng" khi mở màn này.
- Màn "Lịch theo phòng" tải phòng từ GET /api/rooms vào bộ chọn phòng và mặc định chọn phòng đầu tiên sau khi tải xong.
- Chỉ hiển thị lịch chưa hủy (cancelled_at IS NULL) của phòng đang chọn, sắp xếp tăng dần theo ngày rồi giờ bắt đầu.
- Nếu mở rộng GET /api/bookings với ?roomId=, phải giữ nguyên kết quả khi gọi không tham số hoặc với ?owner=.
- Mỗi thẻ lịch (.booking-card) phải hiện tên người đặt (owner), nội dung (title) và ngày giờ dạng "Thứ ..., dd/mm · HH:MM–HH:MM".
- Tách hàm formatDate dùng chung cho MyBookings.jsx và màn mới, không viết lặp logic định dạng ngày.
- Khi phòng không có lịch, hiển thị .empty-state với lời nhắn tiếng Việt; có .status-text khi đang tải và .error-text khi lỗi API.
- Màn "Lịch theo phòng" chỉ để xem: không có nút hay thao tác thêm mới, đổi giờ hoặc hủy lịch.
- Trước khi bàn giao phải chạy `npm run build` thành công (mã thoát 0) và kiểm tra cả 4 màn không phát sinh lỗi runtime.
