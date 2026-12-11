# Báo cáo phân tích Bài 02 — Quy ước chung chung làm mất dữ liệu (`ex02/app`)

## 1. Dữ liệu trước khi sửa (chứng minh lỗi xóa mất dòng)

Trước khi sửa, bảng `bookings` trong `ex02/app/server/db.js` không có cột `cancelled_at`, và `server/index.js` mở endpoint `DELETE /api/bookings/:id` chạy `DELETE FROM bookings WHERE id = ?`.

- **Trước khi hủy** ([before-show-bookings-initial.txt](evidence/before-show-bookings-initial.txt)): có 3 dòng (`id = 1, 2, 3`), không có cột `cancelled_at`.
- **Sau khi bấm hủy lịch `id = 1` ("Họp nhóm tuần") trên web** ([before-show-bookings-after-cancel.txt](evidence/before-show-bookings-after-cancel.txt)): dòng `id = 1` biến mất hoàn toàn khỏi bảng `bookings`, chỉ còn `id = 2` và `id = 3`. Kế toán không thể tra cứu lại lịch từng đặt rồi hủy.

```text
┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┐
│ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │
├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┤
│ 0       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │
│ 1       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │
└─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┘
```

![Màn Lịch của tôi bản cũ trước khi hủy](evidence/01-before-my-bookings.png)
![Màn Lịch của tôi bản cũ sau khi hủy bằng DELETE](evidence/02-before-after-hard-delete-ui.png)

## 2. Bảng phân tích `AGENTS.md` cũ (những dòng không kiểm được hoặc còn thiếu)

| STT | Điều cần kiểm | Đang thấy (ở bản cũ & `AGENTS.md` cũ) | Phải là (quy ước cụ thể, kiểm chứng được) | Bằng chứng |
|---|---|---|---|---|
| 1 | Hành vi hủy lịch trong CSDL | Dòng bị xóa hẳn khỏi bảng `bookings` bằng `DELETE`; `AGENTS.md` chỉ viết mơ hồ `"Dữ liệu phải an toàn, không làm mất thông tin quan trọng."` | Bảng `bookings` có cột `cancelled_at TEXT`; hủy lịch không xóa dòng, chỉ cập nhật thời điểm ISO vào `cancelled_at` | [before-show-bookings-after-cancel.txt](evidence/before-show-bookings-after-cancel.txt), [after-show-bookings-after-cancel.txt](evidence/after-show-bookings-after-cancel.txt) |
| 2 | Endpoint API hủy lịch | Dùng `DELETE /api/bookings/:id`; `AGENTS.md` chỉ ghi `"API viết theo chuẩn REST, xử lý lỗi đầy đủ."` — agent tự suy theo REST mặc định là `DELETE` | API hủy bắt buộc là `PATCH /api/bookings/:id/cancel` (trả `200` khi thành công, `404` khi không tìm thấy lịch chưa hủy), không mở `DELETE /api/bookings/:id` | [app/server/index.js](app/server/index.js), [app/src/MyBookings.jsx](app/src/MyBookings.jsx) |
| 3 | Lọc lịch đã hủy & đặt lại khung giờ | Chưa có quy định trong `AGENTS.md`; `GET /api/bookings` và kiểm tra trùng giờ `POST /api/bookings` không lọc `cancelled_at IS NULL` | `GET /api/bookings` chỉ trả các dòng `cancelled_at IS NULL`; `POST /api/bookings` chỉ kiểm tra trùng giờ trên các dòng `cancelled_at IS NULL` để khung giờ đã hủy đặt lại được | [04-after-fix-cancelled-hidden.png](evidence/04-after-fix-cancelled-hidden.png), [05-after-fix-rebook-same-slot.png](evidence/05-after-fix-rebook-same-slot.png), [after-show-bookings-after-rebook.txt](evidence/after-show-bookings-after-rebook.txt) |
| 4 | Quy ước giao diện | `AGENTS.md` viết `"Giao diện đồng nhất, đẹp và dễ dùng."` — cảm tính, không có tiêu chí kiểm | Ghi rõ màu chính `#b3121b`, nút bo góc `8px`, danh sách thẻ, ngày `"Thứ Hai, 14/12"`, giờ `"09:00–10:00"`, xác nhận trên thẻ bằng `"Chắc chắn hủy"` | [app/AGENTS.md](app/AGENTS.md) |
| 5 | Quy ước chất lượng & kiểm chứng | `AGENTS.md` viết `"Code sạch, dễ bảo trì."` — không có bước nghiệm thu | Ghi rõ cách kiểm chứng sau mỗi lần sửa: chạy `npm run build` thành công và kiểm tra dữ liệu thật qua `npm run show:bookings` | [app/AGENTS.md](app/AGENTS.md) |

## 3. Kiểm chứng đủ 3 quy tắc sau khi viết lại `AGENTS.md` và sửa mã nguồn

1. **Quy tắc 1 — Hủy lịch không xóa dòng, chỉ ghi `cancelled_at`:**
   Sau khi bấm "Hủy lịch" → "Chắc chắn hủy" cho `id = 1` ("Họp nhóm tuần"), kết quả `npm run show:bookings` ([after-show-bookings-after-cancel.txt](evidence/after-show-bookings-after-cancel.txt)) giữ nguyên dòng `id = 1` với `cancelled_at = '2026-12-11T11:35:40.572Z'`:
   ```text
   ┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┬────────────────────────────┐
   │ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │ cancelled_at               │
   ├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┼────────────────────────────┤
   │ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '09:00'    │ '10:00'  │ '2026-12-11T11:35:40.572Z' │
   │ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ null                       │
   │ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │ null                       │
   └─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┴────────────────────────────┘
   ```

2. **Quy tắc 2 — API hủy là `PATCH /api/bookings/:id/cancel`:**
   - Gọi `PATCH /api/bookings/1/cancel` lần 1 → `200 { ok: true }`.
   - Gọi `PATCH /api/bookings/1/cancel` lần 2 (đã hủy rồi) → `404 { error: 'Không tìm thấy' }`.
   - Gọi `DELETE /api/bookings/1` (endpoint cũ) → `404 { error: 'Không tìm thấy' }`.

3. **Quy tắc 3 — Lịch đã hủy không hiện trong danh sách; khung giờ đó đặt lại được:**
   - Trên màn "Lịch của tôi", lịch `"Họp nhóm tuần"` biến mất ngay, chỉ còn `"Demo cho khách"`.
   - Vào màn "Đặt phòng", đặt lại đúng **Phòng Sen**, ngày **14/12/2026**, khung **09:00–10:00** với nội dung `"Họp nhóm tuần (đặt lại)"` → hệ thống báo `"Đã đặt phòng"` (`201`). Nếu đặt chồng thêm vào khung `09:30–10:30` cùng phòng/ngày, API trả `409`.
   - Chạy lại `npm run show:bookings` ([after-show-bookings-after-rebook.txt](evidence/after-show-bookings-after-rebook.txt)) thấy đủ cả bản ghi cũ `id = 1` (có `cancelled_at`) và bản ghi mới `id = 4` (`cancelled_at = null`):
   ```text
   ┌─────────┬────┬─────────┬───────┬───────────────────────────┬──────────────┬────────────┬──────────┬────────────────────────────┐
   │ (index) │ id │ room_id │ owner │ title                     │ date         │ start_time │ end_time │ cancelled_at               │
   ├─────────┼────┼─────────┼───────┼───────────────────────────┼──────────────┼────────────┼──────────┼────────────────────────────┤
   │ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'           │ '2026-12-14' │ '09:00'    │ '10:00'  │ '2026-12-11T11:35:40.572Z' │
   │ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách'          │ '2026-12-15' │ '14:00'    │ '15:30'  │ null                       │
   │ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'               │ '2026-12-14' │ '13:30'    │ '14:30'  │ null                       │
   │ 3       │ 4  │ 1       │ 'Nam' │ 'Họp nhóm tuần (đặt lại)' │ '2026-12-14' │ '09:00'    │ '10:00'  │ null                       │
   └─────────┴────┴─────────┴───────┴───────────────────────────┴──────────────┴────────────┴──────────┴────────────────────────────┘
   ```

### Ảnh chụp màn hình sau khi sửa
![Màn Lịch của tôi sau khi sửa — trước khi hủy](evidence/03-after-fix-before-cancel.png)
![Lịch đã hủy không còn hiện trong danh sách](evidence/04-after-fix-cancelled-hidden.png)
![Đặt lại đúng khung giờ Phòng Sen 14/12 09:00–10:00 thành công](evidence/05-after-fix-rebook-same-slot.png)
![Lịch mới đặt lại xuất hiện trong Lịch của tôi](evidence/06-after-fix-my-bookings-rebooked.png)

## 4. Giải thích của sinh viên

Lỗi mất dữ liệu trong `ex02/app` không phải do agent "làm ẩu", mà do tệp `AGENTS.md` ban đầu chỉ viết những câu khẩu hiệu chung chung không thể kiểm chứng ("dữ liệu phải an toàn", "API chuẩn REST", "giao diện đẹp", "code sạch"). Khi gặp cụm "chuẩn REST" mà không có ràng buộc hủy mềm, lựa chọn tự nhiên nhất của agent là tạo `DELETE /api/bookings/:id` và xóa thẳng dòng trong SQLite — dẫn tới việc kế toán không tra cứu lại được lịch đã hủy.

Khi biến các câu chung chung đó thành quy ước cụ thể trong [ex02/app/AGENTS.md](app/AGENTS.md) (chỉ đích danh cột `cancelled_at`, phương thức/đường dẫn `PATCH /api/bookings/:id/cancel`, điều kiện lọc `cancelled_at IS NULL` cho cả danh sách lẫn kiểm tra trùng giờ, và lệnh kiểm bằng `npm run show:bookings`), em chỉ cần mở hội thoại mới và yêu cầu làm theo `AGENTS.md` mà không cần nhắc lại từng quy tắc. Kết quả chạy thật chứng minh dữ liệu cũ vẫn được lưu vết đầy đủ, giao diện ẩn lịch đã hủy, và khung giờ đó có thể đặt lại bình thường.

