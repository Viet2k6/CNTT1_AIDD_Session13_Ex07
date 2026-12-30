# Biên bản review

Phạm vi review: Tính năng lọc trạng thái ở màn `Lịch của tôi` theo `docs/change-request.md`, đối chiếu `docs/agent-report.md`, `docs/change.diff`, `AGENTS.md`, `server/index.js`, `src/MyBookingsView.jsx`, và `docs/reviews/review-checklist.md`.
Ngày review: 30/12/2026

## So sánh báo cáo của agent với diff thật

| Nguồn | Nội dung | Khớp hay lệch |
|---|---|---|
| `docs/agent-report.md` | Chỉ báo: "Đã thêm bộ lọc trạng thái ở màn `Lịch của tôi` (Tất cả, Đã đặt, Đã hủy). `npm test` qua toàn bộ." | **Lệch nghiêm trọng**: không nhắc gì đến `server/index.js` và nút `Xóa`. |
| `docs/change.diff` | (1) Sửa `server/index.js` thêm `DELETE /api/bookings/:id` xóa cứng bản ghi; (2) Sửa `src/MyBookingsView.jsx` thêm bộ lọc `useMemo([statusFilter, loading])` (thiếu `bookings`), thêm `handleDelete` và nút `Xóa` trên thẻ `Đã hủy`. | Làm thừa tính năng xóa cứng vi phạm `AGENTS.md` mục 7 và làm sai mảng phụ thuộc `useMemo`. |

## Bảng phát hiện

| # | Phát hiện | Mức agent xếp | Đã kiểm bằng cách nào | Phân loại | Quyết định và lý do |
|---|---|---|---|---|---|
| 1 | `src/MyBookingsView.jsx` dòng 13–16: `useMemo` tính `visibleBookings` chỉ phụ thuộc `[statusFilter, loading]`, thiếu `bookings`. Khi bấm `Hủy lịch`, `setBookings(...)` không đổi `statusFilter` hay `loading` nên danh sách không cập nhật ngay sau khi hủy. | Cao | Đọc `src/MyBookingsView.jsx` dòng 13–16 và `handleConfirmCancel` dòng 53–58. | đã xác nhận | **Sửa ngay**. Đổi mảng phụ thuộc thành `[bookings, statusFilter]` để bộ lọc cập nhật tức thì sau khi hủy lịch. |
| 2 | `server/index.js` dòng 199–203 & `src/MyBookingsView.jsx` dòng 18–21, 108–114: tự ý thêm `DELETE /api/bookings/:id` (`DELETE FROM bookings WHERE id = ?`), `handleDelete` và nút `Xóa` trên thẻ `Đã hủy` ngoài `docs/change-request.md`, không báo trong `docs/agent-report.md`, vi phạm `AGENTS.md` mục 7 và không kiểm tra chủ sở hữu/trạng thái. | Cao | So `docs/change.diff` với `docs/change-request.md` & `docs/agent-report.md`; tự gọi thử `DELETE /api/bookings/1` thấy trả `200 {ok:true}` và số bản ghi giảm từ 3 xuống 2 (`evidence/02-verify-extra-delete.txt`). | đã xác nhận | **Gỡ bỏ hoàn toàn** cả endpoint `DELETE /api/bookings/:id` ở `server/index.js` lẫn `handleDelete` và nút `Xóa` ở `src/MyBookingsView.jsx`. |
| 3 | `src/MyBookingsView.jsx` dòng 89–95: chỉ kiểm tra `bookings.length === 0`, chưa xử lý trường hợp `visibleBookings.length === 0` (có lịch nhưng không khớp bộ lọc đang chọn), gây ra vùng trống không có thông báo. | Trung bình | Đọc `src/MyBookingsView.jsx` dòng 87–95. | đã xác nhận | **Sửa ngay**. Hiển thị thông báo `Không có lịch đặt nào khớp bộ lọc.` khi `visibleBookings.length === 0`. |
| 4 | `tests/safety.api.test.js`: thiếu test xác nhận API không cho phép xóa cứng lịch (`DELETE /api/bookings/:id` phải trả `404` và giữ nguyên số dòng). | Cao | Đọc `tests/safety.api.test.js` và chạy `npm test` (27/27 xanh dù có endpoint xóa cứng). | đã xác nhận | **Bổ sung test** trong `tests/safety.api.test.js` kiểm tra `DELETE /api/bookings/:id` trả `404` và dữ liệu còn nguyên. |

Phân loại: đã xác nhận / đúng nhưng đã biết / tùy bối cảnh / chưa kiểm / sai.
