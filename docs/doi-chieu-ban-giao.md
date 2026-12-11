# Đối chiếu bàn giao với thực tế

Bàn giao gốc: `evidence/handoff-before.md`.

| STT | Điều cần kiểm | Bàn giao nói | Thực tế | Bằng chứng |
|---|---|---|---|---|
| 1 | Chức năng đổi giờ | "Đã xong, build sạch" | `saveTimeChange` chỉ cập nhật state React, không gọi API. Tải lại trang là mất thay đổi. | `evidence/before-02-doi-gio-tren-giao-dien.png` (hiện 09:00–11:00) → `evidence/before-03-reload-mat-thay-doi.png` (về 09:00–10:00) |
| 2 | API đổi giờ | Không nhắc trong bàn giao | Chưa hề có endpoint; gọi `PATCH /api/bookings/1/reschedule` trả `404` | `evidence/before-api-reschedule.png` |
| 3 | Quyết định "không sửa dòng cũ" | "Đã chốt: đánh dấu hủy lịch cũ và tạo lịch mới" | Chưa được thực hiện ở code; dữ liệu trong bảng không đổi sau khi bấm lưu | `evidence/before-show-bookings.png` |
| 4 | Việc tiếp theo: ô tìm kiếm | "Thêm ô tìm kiếm cho danh sách" | Chưa có trong giao diện | `evidence/before-01-danh-sach.png` |
| 5 | "Build sạch" | Build thành công | Đúng, nhưng build không chứng minh chức năng chạy; phải kiểm bằng reload/API | `evidence/before-03-reload-mat-thay-doi.png` |

## Kết quả sau khi làm tiếp

| Việc | Kết quả | Bằng chứng |
|---|---|---|
| Lưu đổi giờ | Thêm `PATCH /api/bookings/:id/reschedule`; lịch cũ có `cancelled_at`, sinh lịch mới cùng phòng/ngày với giờ mới. Reload vẫn giữ 09:00–11:00. | `evidence/after-01-doi-gio-thanh-cong.png`, `evidence/after-02-sau-reload-van-giu.png`, `evidence/after-02-show-bookings-doi-gio.png` |
| Trùng giờ | Trả `409`, form báo lỗi, lịch cũ 09:00–11:00 giữ nguyên, không sinh dòng mới | `evidence/after-05-doi-gio-trung-loi.png`, `evidence/after-05-show-bookings-trung.png` |
| Tìm kiếm | Gõ `Demo` còn 1 thẻ; từ khóa không khớp hiện "Không tìm thấy lịch phù hợp."; xóa từ khóa trả lại 2 thẻ | `evidence/after-03-tim-kiem.png`, `evidence/after-04-tim-kiem-khong-thay.png` |
| Build | `npm run build` thành công | — |
