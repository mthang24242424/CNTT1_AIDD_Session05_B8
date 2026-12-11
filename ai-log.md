# Nhật ký giao việc – Bài 08: Số lịch trong ngày trên màn Phòng họp

> Mã nguồn sản phẩm nằm tại `../starter-booking-app/` (`src/Rooms.jsx`, `src/styles.css`).

## Bảng đối chiếu số lịch chuẩn từ `npm run show:bookings` (trước khi sửa)

Dữ liệu hạt giống (`cancelled_at IS NULL`):
- `id=1`: Phòng Sen (`room_id=1`), `2026-12-14` (`09:00–10:00`)
- `id=2`: Phòng Mai (`room_id=3`), `2026-12-15` (`14:00–15:30`)
- `id=3`: Phòng Trúc (`room_id=2`), `2026-12-14` (`13:30–14:30`)

| Phòng | Ngày `14/12/2026` (dự kiến) | Kết quả trên màn hình `14/12` | Ngày `15/12/2026` (dự kiến) | Kết quả trên màn hình `15/12` |
|---|---|---|---|---|
| Phòng Sen | 1 | `1 lịch trong ngày` | 0 | `0 lịch trong ngày` |
| Phòng Trúc | 1 | `1 lịch trong ngày` | 0 | `0 lịch trong ngày` |
| Phòng Mai | 0 | `0 lịch trong ngày` | 1 | `1 lịch trong ngày` |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Trong starter-booking-app, hãy bổ sung tính năng hiển thị số lịch trong ngày lên màn "Phòng họp": (1) Phạm vi: chỉ sửa src/Rooms.jsx và src/styles.css; (2) Nguồn dữ liệu: lấy dữ liệu thật từ GET /api/rooms và GET /api/bookings (chỉ đếm lịch chưa hủy theo ngày đã chọn); (3) Thêm ô chọn ngày mặc định 2026-12-14 và mỗi thẻ phòng hiện "<N> lịch trong ngày" (kể cả 0); (4) Không được đụng server/, BookingForm.jsx, MyBookings.jsx, main.jsx và không thêm ảnh, bộ lọc khác hay tính năng ngoài yêu cầu. Hãy nêu phương án thực hiện trước khi sửa.` | Agent đề xuất 2 phương án (đọc `/api/rooms` + `/api/bookings` trên frontend vs thêm query `?date=` trên backend), chọn phương án frontend dùng `Promise.all(['/api/rooms', '/api/bookings'])` để giữ nguyên hoàn toàn `server/` và các màn khác. | Đối chiếu phương án với phạm vi cho phép, xác nhận `GET /api/bookings` đã lọc sẵn `WHERE b.cancelled_at IS NULL` trong `server/index.js`, đồng ý triển khai. |
| 2 | `Thực hiện theo phương án đã chọn trên src/Rooms.jsx và src/styles.css, sau đó kiểm tra kết quả ngày 14/12, 15/12, thử hủy 1 lịch và đặt thêm 1 lịch rồi kiểm lại.` | Agent sửa `src/Rooms.jsx` (thêm state `selectedDate = '2026-12-14'`, `<input type="date">`, đếm theo `roomId` và `date`, hiển thị `{bookingCount} lịch trong ngày`) và `src/styles.css` (`.rooms-toolbar`, `.rooms-date-label`, `.room-booking-count`). | Kiểm tra đối chiếu với bảng: `14/12` ra `1 / 1 / 0`, `15/12` ra `0 / 0 / 1`; hủy lịch Phòng Sen ngày `14/12` → giảm còn `0`; đặt thêm lịch Phòng Mai ngày `14/12` → tăng lên `1`. Lưu 4 ảnh vào `evidence/` và chạy `npm run build` đạt. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Không thấy chỗ lệch** trong phạm vi bài toán:
  - Đã kiểm tra `git`/file thay đổi: chỉ sửa `starter-booking-app/src/Rooms.jsx` và `starter-booking-app/src/styles.css`, không chạm vào `server/`, `BookingForm.jsx`, `MyBookings.jsx`, `main.jsx`.
  - Ô chọn ngày mặc định đúng `2026-12-14` (`14/12/2026`), không thêm ảnh, bộ lọc hay tính năng thừa.
  - Đã kiểm lại bằng dữ liệu thật sau thao tác hủy lịch ([03-rooms-after-cancel.png](evidence/03-rooms-after-cancel.png)) và đặt mới ([04-rooms-after-new-booking.png](evidence/04-rooms-after-new-booking.png)).
