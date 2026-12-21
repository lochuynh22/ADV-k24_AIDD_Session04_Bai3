# Bài 3 · Kiểm chứng lệnh `undone`

Huỳnh La Tiến Lộc · ADV-k24 · 21/12/2026

Codex viết khung theo mẫu Bài 2, commit khung rồi triển khai trực tiếp. Đã mở dự án bằng Antigravity IDE nhưng không gửi yêu cầu cho Agent, không dùng Fast hay Planning và không thực hiện bước duyệt từng lệnh, từng thay đổi trong IDE.

## 1. Các lệnh và kết quả

| Bước | Lệnh | Kết quả |
|---|---|---|
| Môi trường tại S04_BTVN | `node kiem_moi_truong.js` | 4/4 mục đạt, Node 24.15.0 và Git 2.55.0.windows.4 |
| Khởi tạo tại bai3/todo-btvn | `git init`, `git add .`, `git commit -m "Điểm xuất phát"` | 5 tệp gốc |
| Kiểm tra ban đầu | `node kiem_tra.js` | 5/8, hỏng các tình huống 2, 3, 4 |
| Kiểm khung | `node ../../bai2/kiem_khung.js YEU_CAU.md 4 6` | Đủ bốn phần và sáu tiêu chí |
| Lưu khung | `git add YEU_CAU.md`, `git commit -m "Yêu cầu: lệnh undone"` | 8739d80 |
| Tạo dữ liệu | `node todo.js add "Đặt phòng họp"`, `node todo.js add "Gửi lịch demo"` | Đã thêm #1 và #2 |
| Bản lưu | `node todo.js done 1`, `node todo.js list > ../ban_luu.txt` | #1 [x] Đặt phòng họp, #2 [ ] Gửi lịch demo |
| Sau khi sửa | `node kiem_tra.js` | 8/8 tình huống đạt |
| Phạm vi | `git status --short`, `git diff --stat`, `git diff` | Chỉ M todo.js, thêm 16 dòng và xóa 4 dòng |
| Mở lại | `node todo.js undone 1` | Đã mở lại #1: Đặt phòng họp |
| Đọc lại | `node todo.js list` | `#1 [ ] Đặt phòng họp`<br>`#2 [ ] Gửi lịch demo` |
| Thiếu số | `node todo.js undone` | Thiếu số việc. |
| Sai định dạng | `node todo.js undone abc` | Số việc không hợp lệ: "abc". |
| Sai số việc | `node todo.js undone 99` | Không có việc #99. |
| Việc chưa xong | `node todo.js undone 2` | Việc #2 chưa xong. |
| Khôi phục | `node todo.js done 1`, `node todo.js list > ../ban_sau.txt` | Đã xong #1: Đặt phòng họp |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Mã 0, không có khác biệt. Git chỉ cảnh báo LF/CRLF |
| Kiểm lần cuối | `node kiem_tra.js` | 8/8 tình huống đạt |

## 2. Ba nguồn bằng chứng

| Nguồn | Cách kiểm | Nhận xét |
|---|---|---|
| Bộ kiểm tra | Đọc tình huống 4 và chạy lại cả bộ | Khi cả hai việc đều đã xong, mở #2 vẫn giữ #1 ở [x]. Tình huống 1 xác nhận ba lệnh cũ. |
| Diff | Xem từng dòng trước khi ghi nhật ký | Thêm hàm undone, đăng ký lệnh, cập nhật chú thích và hướng dẫn. Không đổi add, list, done, load hay save. Không có dòng debug hoặc tệp lạ. |
| Chạy thật | Đọc lại danh sách từ tiến trình mới, kiểm mã thoát và so nội dung todos.json sau từng lỗi | Trạng thái mở lại được lưu. Cả bốn lỗi đều in một dòng, trả mã 1 và giữ nguyên tệp. Sau khi đánh dấu xong lại, danh sách khớp bản lưu. |

## 3. Quyết định

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm undone kiểm tra trạng thái trước khi lưu | Giữ | Gọi trên #2 chưa xong trả lỗi và không ghi lại dữ liệu. |
| Thêm undone vào dòng hướng dẫn | Giữ | Người dùng thấy cú pháp mới khi gọi sai lệnh. Đầu ra ba lệnh cũ vẫn đúng. |
| Suy luận rằng bốn lỗi đã được xử lý đúng ngay từ lần chạy 5/8 | Loại bỏ | Khi chưa có undone, dòng hướng dẫn chung cũng qua các ca 5–8 vì bộ kiểm chỉ đếm dòng lỗi, kiểm mã thoát, đầu ra và dữ liệu. Cần đọc trực tiếp lý do của từng lỗi. |

## 4. Số liệu

- Số lượt gửi Antigravity là 0. Codex triển khai một lượt, không cần sửa lại mã sau kiểm thử.
- Ngay sau triển khai đạt 8/8. Sau khi kiểm tra thủ công vẫn đạt 8/8.
- Trong bước triển khai chỉ sửa `todo.js`. Khung và nhật ký được viết ở hai bước riêng.

## 5. Kết quả `git log --oneline` sau ba commit của bài, trước khi bổ sung mục này

```text
cf36d70 Thêm lệnh undone
8739d80 Yêu cầu: lệnh undone
cd634b0 Điểm xuất phát
```
