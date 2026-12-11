# Báo cáo Bài 01 — Màn mới không theo quyết định thiết kế (`ex01/app`)

## 1. Bảng đối chiếu 5 quyết định thiết kế

Nguồn quy ước: [ex01/app/docs/design-decisions.md](app/docs/design-decisions.md)

| STT | Điều cần kiểm | Đang thấy (trước khi sửa) | Phải là (theo `design-decisions.md`) | Bằng chứng |
|---|---|---|---|---|
| 1 | Kiểu danh sách | Bảng (`<table className="booking-table">`) có 5 cột Phòng, Nội dung, Ngày, Giờ, nút Hủy | Danh sách dạng thẻ (`.booking-list` và `<article className="booking-card">`), không dùng bảng | Trước: [01-before-my-bookings.png](evidence/01-before-my-bookings.png) · Sau: [02-after-my-bookings-cards.png](evidence/02-after-my-bookings-cards.png) |
| 2 | Định dạng ngày và giờ | Ngày dạng ISO `2026-12-14`, `2026-12-15`; giờ dùng dấu gạch nối có khoảng trắng `09:00 - 10:00`, `14:00 - 15:30` | Ngày dạng `"Thứ Hai, 14/12"`, `"Thứ Ba, 15/12"`; giờ dạng `"09:00–10:00"`, `"14:00–15:30"` (dấu `–`, không khoảng trắng) | Trước: [01-before-my-bookings.png](evidence/01-before-my-bookings.png) · Sau: [02-after-my-bookings-cards.png](evidence/02-after-my-bookings-cards.png) |
| 3 | Màu chính và bo góc nút | Nút `.btn-cancel` bị ghi đè màu xanh dương `#1d4ed8` (`rgb(29, 78, 216)`) và `border-radius: 2px` | Màu chính `#b3121b` (`rgb(179, 18, 27)`), tất cả nút bo góc `8px` | Trước: [01-before-my-bookings.png](evidence/01-before-my-bookings.png) · Sau: [02-after-my-bookings-cards.png](evidence/02-after-my-bookings-cards.png), [03-after-inline-confirm.png](evidence/03-after-inline-confirm.png) |
| 4 | Xác nhận khi hủy lịch | Bấm nút `"Hủy"` gọi ngay `PATCH /api/bookings/:id/cancel`, lỡ tay bấm là mất lịch ngay | Bấm `"Hủy lịch"` hiện xác nhận ngay trên thẻ gồm nút `"Chắc chắn hủy"` (màu `#b3121b`, bo góc `8px`) và `"Giữ lại"`, không dùng hộp `confirm()` | Sau: [03-after-inline-confirm.png](evidence/03-after-inline-confirm.png) (kiểm chứng `dialogSeen: null`, bấm "Giữ lại" không hủy, bấm "Chắc chắn hủy" mới hủy) |
| 5 | Trạng thái không có lịch nào | Chỉ hiện dòng `<p>Không có dữ liệu.</p>`, không có nút thao tác tiếp theo | Hiện hộp `.empty-state` gồm lời nhắn `"Bạn chưa có lịch đặt phòng nào."` và nút `"Đặt phòng"` dẫn sang màn Đặt phòng họp | Sau: [04-after-empty-state.png](evidence/04-after-empty-state.png), [05-after-empty-to-book-form.png](evidence/05-after-empty-to-book-form.png) |

## 2. Ảnh bằng chứng trước và sau khi sửa

### Trước khi sửa
![Màn Lịch của tôi trước khi sửa](evidence/01-before-my-bookings.png)

### Sau khi sửa
1. **Hiển thị dạng thẻ, đúng định dạng ngày/giờ, màu sắc và bo góc:**
   ![Màn Lịch của tôi sau khi sửa dạng thẻ](evidence/02-after-my-bookings-cards.png)
2. **Xác nhận hủy trực tiếp trên thẻ (không dùng `confirm()`):**
   ![Xác nhận hủy trực tiếp trên thẻ](evidence/03-after-inline-confirm.png)
3. **Trạng thái khi không còn lịch nào (hiện lời nhắn và nút "Đặt phòng"):**
   ![Trạng thái trống khi không còn lịch](evidence/04-after-empty-state.png)
4. **Bấm nút "Đặt phòng" ở trạng thái trống chuyển sang màn Đặt phòng họp:**
   ![Chuyển sang màn Đặt phòng họp](evidence/05-after-empty-to-book-form.png)

## 3. Giải thích của sinh viên

Khi mở một hội thoại mới và chỉ giao ngắn gọn là dựng màn "Lịch của tôi", agent không tự động đọc hoặc bám sát tệp `docs/design-decisions.md`. Dù ứng dụng vẫn chạy được và `npm run build` không báo lỗi, giao diện thực tế lại hoàn toàn tách rời với phần còn lại của hệ thống: dùng bảng thay vì thẻ, hiển thị ngày kiểu `YYYY-MM-DD`, tự thêm class `.btn-cancel` màu xanh dương `#1d4ed8` góc vuông `2px`, bỏ qua bước xác nhận hủy khiến người dùng bấm nhầm là mất lịch ngay, và màn trống chỉ in chữ "Không có dữ liệu." gây cụt luồng sử dụng.

Điểm cốt lõi em rút ra từ bài này là không thể chỉ dựa vào kết quả "build sạch" để nghiệm thu. Cần đối chiếu trực tiếp sản phẩm chạy thật trên trình duyệt theo từng tiêu chí trong tài liệu thiết kế, ghi rõ chỗ đang thấy so với chuẩn phải đạt, rồi giao lại cho agent kèm đường dẫn rõ ràng tới `docs/design-decisions.md`. Sau khi sửa, em đã bấm thử lại đủ cả 5 quyết định — đặc biệt là bước bấm "Giữ lại" để chắc chắn không hủy nhầm và hủy hết toàn bộ lịch để kiểm tra trạng thái rỗng cùng nút "Đặt phòng".

