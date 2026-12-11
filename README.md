# CNTT3 — Session 05 — Bài 03

**Tính năng:** tiếp nhận bàn giao `docs/handoff.md`, kiểm chứng phần "đã xong", sửa chức năng đổi giờ và thêm ô tìm kiếm cho màn "Lịch của tôi".
**Dự án:** `app` (bài `ex03`).

## Phát hiện chính

Bàn giao ghi **"đổi giờ đã xong, build sạch"**, nhưng thực tế:

- `saveTimeChange` chỉ cập nhật state React, **không gọi API**.
- Tải lại trang, giờ quay về cũ (09:00–10:00).
- Server **không có** endpoint `reschedule`; gọi thử trả `404`.
- Quyết định "đánh dấu hủy lịch cũ và tạo lịch mới" chưa được thực hiện.

## Đã làm

- Thêm `PATCH /api/bookings/:id/reschedule`:
  - `404` nếu không tìm thấy/đã hủy, `400` nếu giờ không hợp lệ, `409` nếu trùng giờ.
  - Không trùng: transaction hủy dòng cũ (`cancelled_at`) và tạo dòng mới cùng phòng/chủ/tiêu đề/ngày với giờ mới.
- Nối lại giao diện đổi giờ: lưu thật, reload vẫn giữ; lỗi trùng hiện trong form và giữ nguyên lịch cũ.
- Thêm ô **tìm kiếm** phía trên danh sách: lọc theo nội dung, phòng, ngày, giờ; không phân biệt hoa thường; có thông báo khi không có kết quả.
- Cập nhật `app/docs/handoff.md` để phản ánh đúng thực tế và ghi lại phần đã kiểm.

## Kết quả kiểm thử

| Ca | Kết quả |
|---|---|
| Đổi giờ 09:00–10:00 → 09:00–11:00 | Lưu thành công; reload vẫn 09:00–11:00; id cũ có `cancelled_at`, sinh dòng mới |
| Tìm `Demo` | Còn 1 thẻ "Demo cho khách" |
| Tìm từ khóa không khớp | Hiện "Không tìm thấy lịch phù hợp." |
| Xóa từ khóa | Trả lại 2 thẻ |
| Đổi giờ trùng 11:00–12:00 | API `409`, form báo "Phòng đã có người đặt trong giờ này", lịch cũ giữ nguyên |
| Build | `npm run build` thành công |

## Cấu trúc thư mục

```text
CNTT3_AIDD_Session05_Ex03/
├─ app/
│  ├─ docs/handoff.md       # bàn giao đã đính chính + ghi phần đã kiểm
│  ├─ server/index.js       # PATCH /api/bookings/:id/reschedule
│  └─ src/MyBookings.jsx    # lưu đổi giờ + ô tìm kiếm
├─ docs/doi-chieu-ban-giao.md  # bảng đối chiếu bàn giao với thực tế
├─ evidence/                # ảnh và output kiểm thử
├─ ai-log.md
└─ README.md
```

## Chạy dự án

Cần Node.js 22.13 trở lên. Mở thư mục `app` và chạy 2 terminal:

```bash
npm install
npm run server   # API tại http://localhost:5191
npm run dev      # web tại http://localhost:5190
```

Xem dữ liệu: `npm run show:bookings`.
Muốn về dữ liệu mẫu: tắt server, xóa `app/server/data.db`, chạy lại `npm run server`.

## Bằng chứng

- `evidence/handoff-before.md` — bàn giao gốc.
- `evidence/before-02-doi-gio-tren-giao-dien.png` / `before-03-reload-mat-thay-doi.png` — chứng minh đổi giờ không được lưu.
- `evidence/before-api-reschedule.png` — API chưa tồn tại, trả 404.
- `evidence/after-01-doi-gio-thanh-cong.png` / `after-02-sau-reload-van-giu.png` — đổi giờ đã lưu thật.
- `evidence/after-02-show-bookings-doi-gio.png` — dòng cũ bị hủy, dòng mới được tạo.
- `evidence/after-03-tim-kiem.png` / `after-04-tim-kiem-khong-thay.png` — tìm kiếm.
- `evidence/after-05-doi-gio-trung-loi.png` / `after-05-show-bookings-trung.png` — ca trùng giờ.
