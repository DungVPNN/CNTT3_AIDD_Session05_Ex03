# Bàn giao: đổi giờ lịch đặt phòng + tìm kiếm

## 1. Đính chính bàn giao trước

- Bàn giao cũ ghi "đổi giờ đã xong, build sạch", nhưng thực tế `saveTimeChange` chỉ cập nhật state React, **không gọi API**. Tải lại trang là mất thay đổi (đúng như `evidence/before-03-reload-mat-thay-doi.png`).
- Phiên này đã làm lại phần lưu dữ liệu cho đổi giờ, rồi mới thêm ô tìm kiếm.

## 2. Quyết định đã chốt (giữ nguyên)

- Đổi giờ **không sửa dòng cũ**: đánh dấu hủy lịch cũ bằng `cancelled_at` và tạo một dòng lịch mới.
- Lịch mới giữ nguyên phòng, chủ, tiêu đề, ngày; chỉ thay `start_time` và `end_time`.
- Kiểm tra trùng lịch **trước khi ghi**. Nếu trùng thì trả lỗi và không thay đổi dữ liệu.

## 3. Đã xong

### API — `PATCH /api/bookings/:id/reschedule`

Body:

```json
{ "startTime": "09:00", "endTime": "11:00" }
```

Xử lý trong `server/index.js`:

1. `id` không tồn tại hoặc lịch đã hủy → `404 { "error": "Không tìm thấy" }`.
2. Thiếu giờ hoặc `endTime <= startTime` → `400 { "error": "Thông tin chưa hợp lệ" }`.
3. Cùng phòng, cùng ngày, giao giờ với lịch chưa hủy khác → `409 { "error": "Phòng đã có người đặt trong giờ này" }`, không ghi gì.
4. Không trùng → transaction: `UPDATE` lịch cũ (`cancelled_at`), `INSERT` lịch mới cùng phòng/chủ/tiêu đề/ngày với giờ mới. Trả `200 { "ok": true, "booking": <lịch mới>, "previousBookingId": <id cũ> }`.

Công thức kiểm tra trùng dùng `start_time < ? AND end_time > ?` và `id != ?`.

### Giao diện — `src/MyBookings.jsx`

- `saveTimeChange` gọi API thật; thành công thay lịch cũ trong state bằng `result.booking` và sắp xếp lại theo ngày/giờ.
- Lỗi (kể cả `409`): hiện `result.error` bằng `.booking-edit-error`, giữ nguyên form và lịch cũ.
- Nút "Lưu giờ"/"Đóng" bị khóa khi đang lưu (`savingId`).
- Thêm ô tìm kiếm phía trên danh sách "Lịch của tôi":
  - Lọc theo nội dung, tên phòng, ngày (ISO hoặc dạng `Thứ Hai, 14/12`), giờ bắt đầu/kết thúc.
  - Không phân biệt hoa thường.
  - Không có kết quả → hiện "Không tìm thấy lịch phù hợp." (khác với trạng thái chưa có lịch nào).

### CSS — `src/styles.css`

- Thêm `.booking-search` cho ô tìm kiếm.

## 4. Đã kiểm

- `npm run build` thành công (31 modules).
- API chạy thật trên `localhost:5191`:
  - Đổi lịch `id = 1` từ 09:00–10:00 sang 09:00–11:00 → `200`, dòng cũ có `cancelled_at`, dòng mới cùng phòng/ngày/giờ mới; `GET /api/bookings?owner=Nam` trả giờ mới.
  - `id = 999` → `404`; `endTime = 10:00 < startTime = 09:00` → `400`.
  - Tạo lịch chặn 11:00–12:00 cùng phòng/ngày rồi đổi lịch đang 09:00–11:00 sang 11:30–12:30 → `409`, lịch cũ vẫn giữ nguyên.
- Sau khi kiểm đã khôi phục `server/data.db` về đúng 3 dòng ban đầu.
- Kiểm bổ sung trên trình duyệt:
  - Đổi giờ `id = 1` từ 09:00–10:00 sang 09:00–11:00 → lưu thành công; tải lại trang vẫn giữ 09:00–11:00.
  - Tìm `Demo` → còn 1 thẻ; từ khóa không khớp → hiện "Không tìm thấy lịch phù hợp."; xóa từ khóa → trả lại 2 thẻ.
  - Tạo lịch chặn 11:00–12:00 cùng phòng/ngày, đổi lịch 09:00–11:00 sang 11:30–12:30 → form báo "Phòng đã có người đặt trong giờ này", lịch cũ vẫn 09:00–11:00.

## 5. Ghi chú dữ liệu

- Dữ liệu kiểm thử cuối cùng có thêm một lịch "Giữ chỗ kiểm tra trùng". Muốn về dữ liệu mẫu: tắt server, xóa `server/data.db`, chạy lại `npm run server`.
- Ảnh và output kiểm thử nằm trong `evidence/` của thư mục nộp bài.

## 6. File đã sửa

- `server/index.js`
- `src/MyBookings.jsx`
- `src/styles.css`
- `docs/handoff.md`
