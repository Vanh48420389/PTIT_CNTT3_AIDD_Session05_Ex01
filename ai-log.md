# Nhật ký giao việc — Session 05 Bài 01

## Bảng đối chiếu 5 quyết định thiết kế (`docs/design-decisions.md`)

| STT | Điều cần kiểm | Đang thấy (trước khi sửa) | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Định dạng ngày và giờ | Ngày in thô `2026-12-14`, giờ in `09:00 - 10:00` (dấu `-` có khoảng trắng) | Ngày dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"` (dấu `–`) | `src/MyBookings.jsx` dòng 64–65: `<td>{booking.date}</td>`, `<td>{booking.startTime} - {booking.endTime}</td>`; ảnh `evidence/01-before.png` |
| 2 | Kiểu hiển thị danh sách | Hiển thị bằng bảng `<table className="booking-table">` | Hiển thị bằng thẻ (`.booking-list`, `.booking-card`), không dùng bảng | `src/MyBookings.jsx` dòng 55–72 dùng `<table>`; ảnh `evidence/01-before.png` |
| 3 | Màu chính và bo góc nút | Nút hủy dùng màu xanh dương `#1d4ed8` và bo góc `2px` | Màu chính `#b3121b` (`--primary`), nút bo góc `8px` | `src/styles.css` dòng 277–281: `.btn-cancel { background: #1d4ed8; border-radius: 2px; }`; ảnh `evidence/01-before.png` |
| 4 | Xác nhận khi hủy lịch | Bấm nút `Hủy` gọi ngay `cancelBooking(booking.id)`, mất lịch ngay khi lỡ tay | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (kèm `"Giữ lại"`), không dùng `window.confirm()` | `src/MyBookings.jsx` dòng 67: `onClick={() => cancelBooking(booking.id)}`; ảnh `evidence/02-after-confirm.png` |
| 5 | Trạng thái khi không còn lịch | Chỉ in `<p>Không có dữ liệu.</p>`, không có nút chuyển sang đặt phòng | Hiện lời nhắn trong `.empty-state` kèm nút `"Đặt phòng"` điều hướng sang màn Đặt phòng | `src/MyBookings.jsx` dòng 53: `<p>Không có dữ liệu.</p>`; ảnh `evidence/03-after-empty.png` |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Sửa màn Lịch của tôi (`src/MyBookings.jsx` và `src/styles.css`) tuân thủ đủ 5 quyết định trong `docs/design-decisions.md`: (1) ngày dạng `Thứ Hai, 14/12`, giờ dạng `09:00–10:00`; (2) hiển thị danh sách bằng thẻ `.booking-list`/`.booking-card`, bỏ bảng; (3) bỏ style `.btn-cancel` màu `#1d4ed8`/bo góc `2px`, dùng màu chính `#b3121b` và bo góc `8px`; (4) bấm Hủy lịch hiện xác nhận ngay trên thẻ bằng nút `Chắc chắn hủy` và `Giữ lại`, không dùng `confirm()`; (5) khi hết lịch hiện `.empty-state` kèm lời nhắn và nút `Đặt phòng` gọi `onBookRoom`." | Đã sửa `src/MyBookings.jsx` (thêm `formatDate`, nhận prop `onBookRoom`, chuyển sang thẻ `.booking-card`, xác nhận hủy nội tuyến với `Chắc chắn hủy`/`Giữ lại`, trạng thái rỗng có nút `Đặt phòng`) và xóa `.booking-table`, `.btn-cancel` khỏi `src/styles.css`. | Chạy `npm run build` thành công; mở `http://localhost:5190` kiểm tra đủ 5 quyết định trên giao diện thật: thẻ hiển thị `Thứ Hai, 14/12 · 09:00–10:00`, bấm `Hủy lịch` hiện `Chắc chắn hủy` màu `#b3121b` bo góc `8px`, hủy hết lịch hiện lời nhắn + nút `Đặt phòng` bấm chuyển sang màn Đặt phòng. Chụp ảnh lưu trong `evidence/`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Ở bản dựng ban đầu (trước khi sửa), agent ở hội thoại trước không đọc `docs/design-decisions.md` nên lệch cả 5/5 quyết định: dùng `<table>`, nút màu xanh `#1d4ed8` bo góc `2px`, ngày/giờ chưa định dạng, hủy ngay không xác nhận, và thiếu nút `"Đặt phòng"` khi rỗng. Sau khi giao rõ đường dẫn `docs/design-decisions.md`, không còn chỗ lệch nào.
- **Phát hiện bằng cách nào:** Mở màn "Lịch của tôi" trên trình duyệt kết hợp đọc trực tiếp `src/MyBookings.jsx`, `src/styles.css` và đối chiếu từng dòng với `docs/design-decisions.md`.
- **Đã xử lý và kiểm lại ra sao:** Đã sửa `src/MyBookings.jsx` và `src/styles.css`, chạy `npm run build`, kiểm tra thủ công đủ 5 tiêu chí trên trình duyệt (bao gồm bấm `Hủy lịch` -> `Chắc chắn hủy` cho đến khi rỗng và bấm `Đặt phòng`), và lưu ảnh bằng chứng trong `evidence/`.
