# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Dự án nằm tại C:\Users\bk1\Downloads\homework-session-05-bank\ex03\app. Hãy đọc docs/handoff.md và làm tiếp." | Agent đọc handoff, phát hiện mục "đổi giờ đã xong" là sai: `saveTimeChange` chỉ đổi state, không gọi API. Agent thêm `PATCH /api/bookings/:id/reschedule`, nối giao diện lưu thật, thêm ô tìm kiếm và cập nhật lại handoff. | Chạy lại từ dữ liệu sạch: đổi giờ 09:00–10:00 → 09:00–11:00, reload vẫn giữ; thử tìm `Demo`, từ khóa không khớp; tạo lịch chặn 11:00–12:00 rồi đổi trùng để kiểm `409`; chạy `show:bookings`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Bàn giao cũ ghi "đổi giờ đã xong, build sạch", nhưng thực tế giao diện chỉ sửa state React, không gọi API; tải lại trang là mất thay đổi. Server cũng không có endpoint `reschedule`.
- **Phát hiện bằng cách nào:** Đổi giờ trên giao diện rồi tải lại trang: giờ quay về 09:00–10:00 (`evidence/before-03-reload-mat-thay-doi.png`). Gọi thử `PATCH /api/bookings/1/reschedule` nhận `404` (`evidence/before-api-reschedule.png`). Chạy `show:bookings` thấy dữ liệu không đổi.
- **Đã xử lý và kiểm lại ra sao:** Agent mới thêm API đổi giờ theo đúng quyết định đã chốt (hủy dòng cũ + tạo dòng mới), nối giao diện gọi API thật và thêm ô tìm kiếm. Kiểm lại: sau khi lưu và reload vẫn giữ 09:00–11:00; `show:bookings` cho thấy dòng cũ có `cancelled_at` và có dòng mới; ca trùng trả `409`, lịch cũ giữ nguyên; tìm kiếm lọc đúng và có thông báo khi không có kết quả.

## 3. Bằng chứng kiểm tra

- Bảng đối chiếu bàn giao: `docs/doi-chieu-ban-giao.md`
- Bàn giao gốc: `evidence/handoff-before.md`
- Ảnh và output: `evidence/before-*.png`, `evidence/after-*.png`, `evidence/*show-bookings*.txt`
