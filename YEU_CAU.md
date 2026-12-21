# Mở lại việc đã hoàn thành

Huỳnh La Tiến Lộc · ADV-k24

```text
Mục tiêu: Thêm lệnh undone <số> để mở lại đúng một việc đã xong.
Bối cảnh: App Node.js trong todo.js đã có add, list và done theo HOP_DONG.md. Dữ liệu nằm trong todos.json cạnh todo.js. Để kiểm thử, dùng danh sách trống, chạy lần lượt `node todo.js add "Đặt phòng họp"`, `node todo.js add "Gửi lịch demo"` và `node todo.js done 1`.
Ràng buộc: Chỉ sửa todo.js, dùng mô-đun có sẵn của Node, không cài npm. Giữ nguyên add, list, done, tên và cấu trúc todos.json. Khi thành công chỉ đổi done của việc được chọn thành false. Mỗi lỗi dưới đây phải in đúng một dòng lý do, thoát mã 1 và giữ nguyên dữ liệu.
Tiêu chí hoàn thành:
- `node todo.js undone 1` thoát mã 0 và in “Đã mở lại #1: Đặt phòng họp”.
- `node todo.js list` sau đó in đúng hai dòng “#1 [ ] Đặt phòng họp” và “#2 [ ] Gửi lịch demo” theo thứ tự này.
- `node todo.js undone` báo thiếu số việc.
- `node todo.js undone abc` báo số việc “abc” không hợp lệ.
- `node todo.js undone 99` báo không có việc #99.
- `node todo.js undone 2` báo việc #2 chưa xong.
```
