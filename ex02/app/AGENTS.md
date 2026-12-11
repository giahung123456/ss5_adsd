# Quy ước dự án

## 1. Dữ liệu và hủy lịch
- Bảng `bookings` có cột `cancelled_at TEXT`; không dùng `DELETE` để xóa dòng lịch đặt phòng.
- Khi hủy lịch, chỉ cập nhật `cancelled_at` bằng thời điểm ISO hiện tại (`new Date().toISOString()`) cho dòng đang có `cancelled_at IS NULL`.
- Mọi truy vấn hiển thị danh sách lịch đang hiệu lực hoặc kiểm tra trùng khung giờ phải lọc điều kiện `cancelled_at IS NULL`.
- Khi một lịch đã được ghi `cancelled_at`, lịch đó không xuất hiện trong danh sách `GET /api/bookings` và khung giờ đó có thể đặt lại bằng `POST /api/bookings`.

## 2. Hợp đồng API (cổng 5191)
- `GET /api/rooms`: trả danh sách phòng từ bảng `rooms`.
- `GET /api/bookings` (hỗ trợ `?owner=...`): trả các lịch có `cancelled_at IS NULL`, sắp xếp tăng dần theo `date`, `start_time`.
- `POST /api/bookings`: kiểm tra đủ `roomId`, `owner`, `title`, `date`, `startTime`, `endTime` và `endTime > startTime` (thiếu/sai trả `400`); kiểm tra trùng giờ cùng phòng và ngày trên các lịch có `cancelled_at IS NULL` (trùng trả `409`); tạo mới trả `201`.
- `PATCH /api/bookings/:id/cancel`: thực hiện hủy mềm bằng cách ghi `cancelled_at`; trả `200` nếu cập nhật được 1 dòng, trả `404` nếu không tìm thấy lịch chưa hủy. Không mở endpoint `DELETE /api/bookings/:id`.

## 3. Giao diện màn "Lịch của tôi"
- Màu chính `#b3121b`, nút bo góc `8px`.
- Hiển thị danh sách lịch bằng thẻ (`.booking-card`), không dùng bảng `<table>`.
- Ngày hiển thị dạng `"Thứ Hai, 14/12"`, giờ hiển thị dạng `"09:00–10:00"`.
- Hủy lịch xác nhận trực tiếp trên thẻ bằng nút `"Chắc chắn hủy"` và `"Giữ lại"`, không dùng `window.confirm()`.
- Khi không có lịch nào, hiển thị thông báo trống kèm nút `"Đặt phòng"`.

## 4. Kiểm chứng sau mỗi thay đổi
- Chạy `npm run build` thành công (không lỗi biên dịch).
- Kiểm tra dữ liệu thực tế bằng `npm run show:bookings` để xác nhận dòng đã hủy vẫn còn trong bảng `bookings` và có giá trị `cancelled_at`.
