# Bài 3 · Kiểm chứng lệnh `undone`

Huỳnh La Tiến Lộc · ADV-k24 · 21/12/2026

Mình không dùng Antigravity Agent. Mình triển khai trực tiếp trong `todo.js` theo khung đã commit rồi kiểm bằng bộ kiểm tra, diff và chạy thật. Vì không gửi yêu cầu cho Agent nên không chọn Fast/Planning và không có lượt duyệt thay đổi trong Antigravity.

## 1. Các lệnh đã chạy và kết quả

| Bước | Lệnh | Kết quả |
|---|---|---|
| Môi trường | `node ..\..\kiem_moi_truong.js` | 4/4 đạt; Node 24.15.0, Git 2.55.0.windows.4; công cụ báo Antigravity cần cài và đăng nhập riêng. |
| Điểm xuất phát | `git init`, `git add .`, `git commit -m "Điểm xuất phát"` | Commit `2630fab`; 5 tệp gốc. `todos.json` được loại trừ bởi `.gitignore`. |
| Kiểm tra khung | `node ..\..\bai2\kiem_khung.js YEU_CAU.md 4 6` | Tất cả 12 mục `ĐẠT`; khung có 6 tiêu chí. |
| Commit khung | `git add YEU_CAU.md`, `git commit -m "Yêu cầu: lệnh undone"` | Commit `9b2a614`. |
| Tạo dữ liệu | `node todo.js add "Đặt phòng họp"`; `node todo.js add "Gửi lịch demo"`; `node todo.js done 1` | Thêm #1, #2 và đánh dấu #1 xong. |
| Bản lưu | `node todo.js list > ../ban_luu.txt` | #1 `[x]` Đặt phòng họp; #2 `[ ]` Gửi lịch demo. |
| Bộ kiểm tra | `node kiem_tra.js` | 8/8 tình huống đạt. |
| Phạm vi sửa | `git status --short`; `git diff --stat`; `git diff -- todo.js` | Chỉ `todo.js` đã đổi; 16 dòng thêm, 3 dòng xóa. Thêm `undone`, đăng ký lệnh và cập nhật hướng dẫn. |
| Chạy thành công | `node todo.js undone 1`; `node todo.js list` | `Đã mở lại #1: Đặt phòng họp`; danh sách cho thấy #1 và #2 đều `[ ]`. |
| Lỗi thiếu số | `node todo.js undone` | `Thiếu số việc.`; mã thoát 1; dữ liệu giữ nguyên. |
| Lỗi sai định dạng | `node todo.js undone abc` | `Số việc không hợp lệ: "abc".`; mã thoát 1; dữ liệu giữ nguyên. |
| Lỗi không có việc | `node todo.js undone 99` | `Không có việc #99.`; mã thoát 1; dữ liệu giữ nguyên. |
| Lỗi việc chưa xong | `node todo.js undone 2` | `Việc #2 chưa xong.`; mã thoát 1; dữ liệu giữ nguyên. |
| Khôi phục bản lưu | `node todo.js done 1`; `node todo.js list > ../ban_sau.txt` | #1 trở lại `[x]`; danh sách khớp trạng thái trước khi thử. |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Mã thoát 0, không có khác biệt. |
| Trạng thái cuối trước commit này | `git status --short`; `git diff --stat` | Chỉ `todo.js` ở bước kiểm chứng; `todos.json` không nằm trong Git. |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy đủ bộ sau khi thêm lệnh | 8/8 đạt; có ca xác nhận ba lệnh cũ, mở lại, chỉ đổi việc chỉ định và bốn nhóm lỗi. |
| Diff | Xem `git status --short`, `git diff --stat` và `git diff -- todo.js` | Chỉ `todo.js` thay đổi; không có tệp lạ, dòng debug hoặc thay đổi trong `add`, `list`, `done`, `load`, `save`. |
| Chạy thật | Mở lại #1, đọc danh sách, thử bốn lỗi và kiểm hash `todos.json` trước/sau lỗi | #1 được mở lại; bốn lỗi trả mã 1 và không làm đổi dữ liệu. Sau `done 1`, `ban_sau.txt` khớp `ban_luu.txt`. |

## 3. Quyết định

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| `undone` kiểm tra thiếu số, định dạng, mã việc và trạng thái trước khi lưu | Giữ | Các lệnh lỗi đều trả mã 1 và hash dữ liệu không đổi. |
| Chú thích và dòng cách dùng có thêm `undone` | Giữ | Hướng dẫn phản ánh lệnh mới; các lệnh cũ vẫn qua ca kiểm tra. |
| Không có thay đổi ngoài `todo.js` ở bước triển khai | Giữ | `git status --short` và `git diff --stat` xác nhận đúng phạm vi. |

## 4. Số liệu

- Số lượt gửi cho Antigravity Agent: 0; lệnh được triển khai trực tiếp.
- Bộ kiểm tra sau triển khai: 8/8.
- Bộ kiểm tra sau các bước kiểm chứng: 8/8.
- Tệp được sửa ở bước triển khai: chỉ `todo.js`.

## 5. `git log --oneline` trước commit nhật ký và kết quả

```text
9b2a614 Yêu cầu: lệnh undone
2630fab Điểm xuất phát
```
