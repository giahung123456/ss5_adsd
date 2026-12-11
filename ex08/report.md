# Báo cáo Bài 08 — Số lịch trong ngày trên màn Phòng họp (`starter-booking-app`)

## 1. Bảng số lịch đúng lập trước khi giao việc

Dữ liệu gốc trích từ `npm run show:bookings` trong `starter-booking-app` ([show-bookings-initial.txt](evidence/show-bookings-initial.txt)):

```text
┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┬──────────────┐
│ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │ cancelled_at │
├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┼──────────────┤
│ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '09:00'    │ '10:00'  │ null         │
│ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ null         │
│ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │ null         │
└─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┴──────────────┘
```

Từ dữ liệu trên (cả 3 lịch đều có `cancelled_at = null`), số lịch chưa hủy đúng của từng phòng là:

| Phòng (`room_id`) | Ngày `14/12/2026` (`2026-12-14`) | Ngày `15/12/2026` (`2026-12-15`) | Chi tiết lịch gốc |
|---|---|---|---|
| Phòng Sen (`1`) | **1** | **0** | `id=1`: Nam, "Họp nhóm tuần", `14/12`, `09:00–10:00` |
| Phòng Trúc (`2`) | **1** | **0** | `id=3`: Hà, "Phỏng vấn", `14/12`, `13:30–14:30` |
| Phòng Mai (`3`) | **0** | **1** | `id=2`: Nam, "Demo cho khách", `15/12`, `14:00–15:30` |

## 2. Lời giao viết sẵn & phương án đã chọn

- Lời giao đầy đủ (phạm vi, nguồn dữ liệu, phần không được đụng, yêu cầu nêu cách làm trước khi sửa) được lưu tại [ex08/prompt.md](prompt.md) và ghi nhật ký chi tiết tại [ex08/ai-log.md](ai-log.md).
- **Phương án kỹ thuật đã duyệt và thực hiện (chỉ sửa đúng 3 tệp):**
  1. [starter-booking-app/server/index.js](../starter-booking-app/server/index.js): mở rộng `GET /api/rooms` nhận tùy chọn `?date=YYYY-MM-DD`; nếu có `date` thì kiểm định dạng (sai trả `400`) và dùng `LEFT JOIN bookings b ON b.room_id = r.id AND b.date = ? AND b.cancelled_at IS NULL` để trả `bookingCount` (kể cả `0`). Nếu không truyền `date` thì giữ nguyên dữ liệu cũ cho `BookingForm.jsx`.
  2. [starter-booking-app/src/Rooms.jsx](../starter-booking-app/src/Rooms.jsx): thêm ô chọn ngày mặc định `'2026-12-14'`, gọi `/api/rooms?date=...` mỗi khi đổi ngày, hiển thị nhãn `{count} lịch trong ngày` trên từng thẻ phòng.
  3. [starter-booking-app/src/styles.css](../starter-booking-app/src/styles.css): định dạng `.rooms-toolbar`, `.rooms-date-field`, `.room-card-header`, `.room-count-badge` (xám trung tính khi `0`, sắc đỏ nhạt theo màu chính `#b3121b` khi `> 0`).
- **Phần giữ nguyên không đụng:** `BookingForm.jsx`, `MyBookings.jsx`, `main.jsx`, `server/db.js`, `server/show-bookings.js`; không thêm ảnh phòng, bộ lọc hay tính năng ngoài yêu cầu.

## 3. Kết quả kiểm thử & đối chiếu bằng chứng

| Kịch bản kiểm thử | Kết quả kỳ vọng (Sen / Trúc / Mai) | Kết quả thực tế trên web & API | Bằng chứng |
|---|---|---|---|
| Trước khi thêm tính năng | Không có ô chọn ngày, không có số lịch | Khớp | [01-before-rooms.png](evidence/01-before-rooms.png) |
| Mở màn "Phòng họp" (ngày mặc định `14/12/2026`) | `1` / `1` / `0` | `1 lịch trong ngày` / `1 lịch trong ngày` / `0 lịch trong ngày` | [02-after-rooms-2026-12-14.png](evidence/02-after-rooms-2026-12-14.png) |
| Đổi ô chọn ngày sang `15/12/2026` | `0` / `0` / `1` | `0 lịch trong ngày` / `0 lịch trong ngày` / `1 lịch trong ngày` | [03-after-rooms-2026-12-15.png](evidence/03-after-rooms-2026-12-15.png) |
| Hủy lịch `id=1` (Phòng Sen, `14/12/2026`) rồi quay lại màn "Phòng họp" (`14/12/2026`) | `0` / `1` / `0` (lịch đã hủy không được đếm) | Phòng Sen giảm từ `1` xuống `0 lịch trong ngày`; Trúc `1`, Mai `0` | [04-after-cancel-booking-2026-12-14.png](evidence/04-after-cancel-booking-2026-12-14.png) |
| Đặt thêm lịch mới cho Phòng Mai (`14/12/2026`, `15:00–16:00`, "Họp kiểm thử số lịch") rồi quay lại màn "Phòng họp" | `0` / `1` / `1` | Phòng Mai tăng từ `0` lên `1 lịch trong ngày`; Sen `0`, Trúc `1` | [05-after-add-booking-2026-12-14.png](evidence/05-after-add-booking-2026-12-14.png), [show-bookings-after-test.txt](evidence/show-bookings-after-test.txt) |

### Ảnh chạy thử trước và sau khi thực hiện

1. **Trước khi thêm tính năng (bản gốc trong `starter-booking-app`):**
   ![Màn Phòng họp trước khi thêm số lịch](evidence/01-before-rooms.png)
2. **Sau khi thêm — ngày mặc định `14/12/2026` (Sen 1, Trúc 1, Mai 0):**
   ![Màn Phòng họp ngày 14/12/2026](evidence/02-after-rooms-2026-12-14.png)
3. **Đổi sang ngày `15/12/2026` (Sen 0, Trúc 0, Mai 1):**
   ![Màn Phòng họp ngày 15/12/2026](evidence/03-after-rooms-2026-12-15.png)
4. **Sau khi hủy 1 lịch của Phòng Sen ngày `14/12/2026` (Sen giảm về 0):**
   ![Sau khi hủy lịch Phòng Sen ngày 14/12/2026](evidence/04-after-cancel-booking-2026-12-14.png)
5. **Sau khi đặt thêm 1 lịch cho Phòng Mai ngày `14/12/2026` (Mai tăng lên 1):**
   ![Sau khi đặt thêm lịch Phòng Mai ngày 14/12/2026](evidence/05-after-add-booking-2026-12-14.png)

## 4. Giải thích của sinh viên

Khi thêm tính năng mới vào một màn hình đã tồn tại, rủi ro lớn nhất khi giao cho agent là mở rộng phạm vi không kiểm soát (ví dụ: tự ý chèn ảnh minh họa phòng họp như mockup cũ, thêm bộ lọc sức chứa, hoặc sửa định dạng API `GET /api/rooms` làm vỡ màn "Đặt phòng") hoặc đếm sai số lịch do quên lọc `cancelled_at IS NULL`.

Vì vậy, trước khi viết lời giao, em chạy `npm run show:bookings` để tự tính ra bảng số liệu chuẩn cho ngày 14/12 và 15/12 làm "đáp án kiểm chứng". Trong lời giao, em khoanh rõ 3 ranh giới: phạm vi được làm, nguồn dữ liệu thật phải bám theo, và danh sách phần không được đụng, đồng thời yêu cầu agent trình bày phương án trước khi đụng vào mã nguồn. Nhờ duyệt phương án trước, em bổ sung kịp yêu cầu kiểm tra định dạng ngày `YYYY-MM-DD` ở backend và phân biệt trực quan giữa phòng `0 lịch` (rảnh) với phòng đã có lịch. Cuối cùng, ngoài việc đối chiếu với bảng ban đầu, em kiểm thử biến động dữ liệu thật bằng cách hủy 1 lịch và đặt thêm 1 lịch để xác nhận số liệu cập nhật chuẩn xác theo `cancelled_at IS NULL`.

