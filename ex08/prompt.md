# Lời giao viết sẵn — Bài 08 (`starter-booking-app`)

## Lời giao bước 1 (nêu phạm vi, nguồn dữ liệu, phần không được đụng và yêu cầu đề xuất cách làm trước)

```text
Tôi muốn thêm tính năng hiển thị số lịch trong ngày của từng phòng trên màn "Phòng họp" trong dự án `starter-booking-app`.

1. Phạm vi tính năng:
- Thêm 1 ô chọn ngày (`<input type="date">`) ở màn "Phòng họp", giá trị mặc định là `2026-12-14` (14/12/2026).
- Trên mỗi thẻ phòng, hiển thị số lịch chưa hủy của phòng đó trong ngày đang chọn, kể cả khi số lịch là `0` (ví dụ: "1 lịch trong ngày", "0 lịch trong ngày").
- Khi đổi ngày ở ô chọn ngày, số lịch trên cả 3 thẻ phòng cập nhật theo dữ liệu thật của ngày đó.

2. Nguồn dữ liệu:
- Lấy từ dữ liệu thật trong SQLite (`server/data.db`), bảng `rooms` và bảng `bookings`.
- Chỉ đếm các dòng thuộc phòng đó, đúng `date` đang chọn và có `cancelled_at IS NULL` (không đếm lịch đã hủy).
- Đảm bảo lời gọi `GET /api/rooms` không có tham số `date` (đang dùng ở màn Đặt phòng) vẫn hoạt động nguyên như cũ.

3. Phần KHÔNG được đụng:
- Không sửa `src/BookingForm.jsx`, `src/MyBookings.jsx`, `src/main.jsx`, `server/db.js`, `server/show-bookings.js`.
- Không thêm ảnh phòng, không thêm bộ lọc sức chứa, không thêm ô tìm kiếm hay bất kỳ tính năng phụ nào khác.

4. Yêu cầu trước khi sửa mã nguồn:
- Chưa chỉnh sửa tệp nào ngay. Hãy trình bày ngắn gọn cách làm dự kiến (endpoint/query backend, state/UI frontend, các tệp sẽ chạm tới) để tôi duyệt trước.
```

## Lời giao bước 2 (chọn / chỉnh phương án rồi cho thực hiện)

```text
Đồng ý với phương án mở rộng `GET /api/rooms?date=YYYY-MM-DD` dùng `LEFT JOIN` đếm `COUNT(b.id)` với điều kiện `b.date = ? AND b.cancelled_at IS NULL`.
Bổ sung thêm 2 điểm nhỏ trước khi làm:
1. Nếu tham số `date` truyền lên không đúng dạng `YYYY-MM-DD`, trả mã `400` kèm `{error: 'Ngày không hợp lệ'}`.
2. Trên thẻ phòng, nhãn số lịch khi `> 0` dùng tông màu chính `#b3121b` nhạt, còn khi bằng `0` dùng tông xám trung tính để trưởng nhóm nhìn nhanh phòng đang rảnh.

Hãy thực hiện đúng phạm vi trong `server/index.js`, `src/Rooms.jsx`, `src/styles.css`, rồi chạy `npm run build` để kiểm tra.
```

