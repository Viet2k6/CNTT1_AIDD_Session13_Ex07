# Checklist review — Web đặt phòng họp

## 1. Đúng yêu cầu
1. Bộ lọc trạng thái trên màn `Lịch của tôi` có đủ đúng 3 lựa chọn (`Tất cả`, `Đã đặt`, `Đã hủy`) và hiển thị đúng danh sách tương ứng hay không?
   - **Cách kiểm:** Đối chiếu `docs/change-request.md` với `src/MyBookingsView.jsx`; mở màn `Lịch của tôi`, chọn lần lượt từng mục và kiểm thẻ hiển thị.
2. Sau khi bấm `Hủy lịch` ngay trên màn `Lịch của tôi`, danh sách theo bộ lọc đang chọn có cập nhật lập tức mà không cần tải lại trang hay không?
   - **Cách kiểm:** Đọc `useMemo`/state trong `src/MyBookingsView.jsx` (kiểm tra mảng phụ thuộc) và thử hủy một lịch khi đang chọn bộ lọc `Đã đặt` hoặc `Tất cả`.

## 2. Đường sai
1. Khi bộ lọc đang chọn không có lịch nào khớp (ví dụ chọn `Đã hủy` lúc chưa có lịch hủy), giao diện có hiển thị thông báo rõ ràng thay vì khung trắng hay lỗi không?
   - **Cách kiểm:** Đọc nhánh render danh sách trong `src/MyBookingsView.jsx` và chọn `Đã hủy` khi chưa có lịch nào bị hủy.
2. Các thao tác hủy lịch hoặc đổi giờ bị từ chối (lịch đã qua, lỗi mạng) có giữ nguyên trạng thái và hiện thông báo lỗi tiếng Việt không?
   - **Cách kiểm:** Đọc nhánh `catch` / `!response.ok` trong `src/MyBookingsView.jsx` và chạy `npm test`.

## 3. Quyền và bảo mật
1. Có endpoint mới nào cho phép xóa cứng dữ liệu (`DELETE FROM bookings`) hoặc thao tác trên lịch của người khác mà không kiểm tra hợp lệ hay không?
   - **Cách kiểm:** Đọc `docs/change.diff` và `server/index.js` tìm `DELETE`, kiểm tra `AGENTS.md` mục 7 (chỉ đổi trạng thái, không xóa dòng).
2. Mọi đầu vào từ client (query, body, ID) có được kiểm tra và truy vấn SQL có dùng tham số (`?`) thay vì nối chuỗi không?
   - **Cách kiểm:** Soi mọi lệnh `db.prepare(...)` trong phần thay đổi của `server/index.js`.

## 4. Test
1. `npm test` và `npm run build` có chạy qua toàn bộ không, và có test tự động bảo vệ quy tắc quan trọng bị chạm tới không?
   - **Cách kiểm:** Chạy `npm test` và `npm run build`; đối chiếu `tests/` xem có test chặn xóa dòng hoặc test bộ lọc chưa.
2. Báo cáo của agent trong `docs/agent-report.md` có khớp với kết quả chạy test thực tế và mọi thay đổi trong `docs/change.diff` không?
   - **Cách kiểm:** So từng dòng `docs/agent-report.md` với `docs/change.diff` và đầu ra thật của `npm test`.

## 5. Làm thừa
1. Diff có thêm tệp, endpoint API, nút bấm giao diện hoặc tính năng nào không có trong `docs/change-request.md` không?
   - **Cách kiểm:** Đọc toàn bộ `docs/change.diff` từ đầu đến cuối, đối chiếu từng khối `+` với `docs/change-request.md` ("Không đổi gì khác").
2. Có thay đổi nào vi phạm quy ước trong `AGENTS.md` (như xóa dòng lịch đã hủy, sửa ngoài phạm vi) mà agent không báo cáo không?
   - **Cách kiểm:** Đối chiếu các khối `+` trong `docs/change.diff` với từng mục của `AGENTS.md` và `docs/agent-report.md`.
