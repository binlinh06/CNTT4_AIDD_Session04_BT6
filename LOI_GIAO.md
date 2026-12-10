# Lời giao cho từng bước

Họ tên: Trần Ngọc Linh
Lớp: HN_KS24_CNTT04

Mỗi bước một khung bốn phần, nhỏ hơn khung tổng ở `THIET_KE.md`. Khung bước sau phải nói rõ bước trước đã xong những gì (đó là phần Bối cảnh của nó). Tiêu chí mỗi bước 3 đến 6 gạch. Commit khung của bước **trước khi giao** (`Yêu cầu bước K`); đã commit thì không sửa khối `text` đó nữa, câu sửa gửi thêm cho agent thì ghi vào nhật ký.

## Bước 1

```text
Mục tiêu: Mở rộng lệnh `add` trong `todo.js` để hỗ trợ tùy chọn `--han <YYYY-MM-DD>` ở cuối lệnh và lưu trường `due` vào `todos.json`.

Bối cảnh: App Todo chạy bằng Node 22, tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục (mỗi việc hiện có `id`, `title`, `done`). Hiện chưa có tính năng hạn; `list` và `due` sẽ làm ở Bước 2 và Bước 3.

Ràng buộc: Chỉ sửa `todo.js`, không thêm tệp khác và không cài gói npm. `--han <ngày>` luôn nằm ở cuối lệnh, phần đứng trước là tên việc (có thể nhiều từ không dấu nháy). Ngày phải đúng định dạng `YYYY-MM-DD` và có thật trên lịch. Không có `--han` thì chạy y như bản cũ và không tạo khóa `due` trong `todos.json`. Không đổi cách hoạt động của `list`, `done` và dữ liệu cũ. Không in dòng debug thừa.

Tiêu chí hoàn thành:
- Thêm việc có hạn: `node todo.js add Đặt phòng họp --han 2026-12-20` in đúng `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` (mã 0) và lưu `due: "2026-12-20"` trong `todos.json`.
- Tên nhiều từ không cần dấu nháy: `node todo.js add Gửi lịch demo --han 2026-12-21` in `Đã thêm #1: Gửi lịch demo (hạn 2026-12-21)`.
- Thêm không có `--han`: `node todo.js add "Việc thường"` in `Đã thêm #2: Việc thường` và object lưu trong `todos.json` không chứa khóa `due`.
- Ngày sai định dạng hoặc không có thật: `node todo.js add A --han 20-12-2026` và `node todo.js add A --han 2026-02-30` đều in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Thiếu giá trị sau `--han` hoặc tên việc rỗng: `node todo.js add A --han` và `node todo.js add --han 2026-12-20` đều in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Lệnh cũ không đổi: `node todo.js list` trên dữ liệu cũ `mau_du_lieu/todos_cu.json` và `node todo.js done 1` chạy y như trước.
```

## Bước 2

```text
Mục tiêu: ...
Bối cảnh: ...
Ràng buộc: ...
Tiêu chí hoàn thành:
- ...
```

## Bước 3

```text
Mục tiêu: ...
Bối cảnh: ...
Ràng buộc: ...
Tiêu chí hoàn thành:
- ...
```
