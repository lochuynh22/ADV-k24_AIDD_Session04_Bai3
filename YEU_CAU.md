# Yêu cầu cho lệnh `undone`

Họ tên: Huỳnh La Tiến Lộc
Lớp: ADV-k24

```text
Mục tiêu: Thêm lệnh `undone <số>` để mở lại một việc đã đánh dấu xong, in `Đã mở lại #<số>: <tên việc>` và đưa việc đó về trạng thái `[ ]` khi xem bằng `list`.
Bối cảnh: App nằm trong `todo.js` ở thư mục gốc, hiện có các lệnh `add`, `list`, `done`; dữ liệu được lưu trong `todos.json` cùng thư mục với `todo.js`.
Ràng buộc: Chỉ sửa `todo.js`; không cài gói npm, không đổi tên hoặc định dạng lưu của `todos.json`, và giữ nguyên hành vi của `add`, `list`, `done`. Lệnh `undone` chỉ đổi đúng việc được chỉ định. Khi lỗi phải in một dòng nêu lý do, thoát mã 1 và giữ nguyên dữ liệu.
Tiêu chí hoàn thành:
- `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js undone 1`, `node todo.js list` lần lượt in `Đã thêm #1: Đặt phòng họp`, `Đã xong #1: Đặt phòng họp`, `Đã mở lại #1: Đặt phòng họp`, `#1 [ ] Đặt phòng họp`.
- `node todo.js undone` in một dòng báo thiếu số, thoát mã 1 và giữ nguyên `todos.json`.
- `node todo.js undone abc` in một dòng báo số không hợp lệ, thoát mã 1 và giữ nguyên `todos.json`.
- `node todo.js undone 99` in một dòng báo không có việc #99, thoát mã 1 và giữ nguyên `todos.json`.
- `node todo.js undone 2` với việc #2 chưa xong in một dòng báo việc chưa xong, thoát mã 1 và giữ nguyên `todos.json`.
- `node todo.js add "A"`, `node todo.js list`, `node todo.js done 1` vẫn cho đầu ra và trạng thái như hợp đồng `HOP_DONG.md`.
```
