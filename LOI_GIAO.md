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
Mục tiêu: Cập nhật lệnh `list` trong `todo.js` để hiển thị `(hạn <ngày>)` cho các việc có trường `due`, đồng thời giữ nguyên định dạng cho việc không có hạn và dữ liệu cũ.

Bối cảnh: Bước 1 đã hoàn thành: lệnh `add` trong `todo.js` đã hỗ trợ `--han <YYYY-MM-DD>`, kiểm tra ngày hợp lệ bằng `isValidDate()` và lưu trường `due` vào `todos.json` (việc không có `--han` không chứa khóa `due`). Dữ liệu cũ ở `mau_du_lieu/todos_cu.json` cũng không có trường `due`. Lệnh `due` sẽ làm ở Bước 3.

Ràng buộc: Chỉ sửa `todo.js`, không thêm tệp khác và không cài gói npm. Chỉ cập nhật phần hiển thị của `list`; giữ nguyên logic của `add` và `done` (khi `done` một việc có hạn không được làm mất trường `due`). Việc không có `due` và dữ liệu cũ phải in y hệt bản cũ, không hiện `(hạn undefined)`. Không in dòng debug thừa.

Tiêu chí hoàn thành:
- Việc có hạn và việc không hạn cùng tồn tại: sau `node todo.js add A --han 2026-12-20` và `node todo.js add B`, chạy `node todo.js list` in đúng `#1 [ ] A (hạn 2026-12-20)` và `#2 [ ] B`.
- Việc đã xong vẫn hiện hạn: sau `node todo.js done 1`, chạy `node todo.js list` in `#1 [x] A (hạn 2026-12-20)` và trường `due` trong `todos.json` vẫn giữ `"2026-12-20"`.
- Tương thích dữ liệu cũ: khi `todos.json` chép từ `mau_du_lieu/todos_cu.json`, chạy `node todo.js list` in đúng 3 dòng cũ (`#1 [ ] Đặt phòng họp`, `#2 [x] Gửi lịch demo`, `#3 [ ] Soát lại báo cáo tuần`) với mã thoát 0.
- Danh sách rỗng vẫn như cũ: khi chưa có việc nào, `node todo.js list` in `Chưa có việc nào.`.
```

## Bước 3

```text
Mục tiêu: Thêm lệnh `due [<ngày>]` vào `todo.js` để in các việc chưa xong có hạn nhỏ hơn hoặc bằng `<ngày>` (mặc định là hôm nay theo giờ máy), sắp xếp theo hạn và đánh dấu quá hạn.

Bối cảnh: Bước 1 và Bước 2 đã hoàn thành: `todo.js` đã có hàm `isValidDate(str)`, lệnh `add ... --han <YYYY-MM-DD>` lưu trường `due` vào `todos.json`, và lệnh `list` hiển thị `(hạn <ngày>)` cho việc có hạn trong khi giữ nguyên việc không hạn và dữ liệu cũ (`mau_du_lieu/todos_cu.json`).

Ràng buộc: Chỉ sửa `todo.js`, không thêm tệp khác và không cài gói npm. Lệnh `due` chỉ đọc, tuyệt đối không ghi hay làm đổi `todos.json`. Ngày mặc định phải lấy theo giờ địa phương của máy (không dùng UTC để tránh lệch ngày). Giữ nguyên hành vi của `add`, `list`, `done` và dữ liệu cũ. Không in dòng debug thừa.

Tiêu chí hoàn thành:
- Lọc, sắp xếp và đánh dấu quá hạn: khi có các việc chưa xong hạn `2026-12-18` (#1, #4), `2026-12-20` (#2), `2026-12-30` (#5), việc không hạn (#3) và việc đã xong hạn `2026-12-15` (#6), chạy `node todo.js due 2026-12-20` in đúng 3 dòng `#1 [ ] ... (hạn 2026-12-18, quá hạn)`, `#4 [ ] ... (hạn 2026-12-18, quá hạn)`, `#2 [ ] ... (hạn 2026-12-20)` (mã 0).
- Không có việc đến hạn: khi mọi việc có hạn đều sau mốc, chạy `node todo.js due 2026-12-01` in `Không có việc đến hạn.` và thoát mã 0.
- Mặc định ngày hôm nay của máy: có việc hạn đúng hôm nay và việc hạn `2999-01-01`, chạy `node todo.js due` chỉ in việc hôm nay (không có `, quá hạn`) với mã thoát 0.
- Ngày không hợp lệ: chạy `node todo.js due 2026-13-40` và `node todo.js due abc` đều in một dòng nêu lý do ra stderr và thoát mã 1.
- Chỉ đọc dữ liệu và không ảnh hưởng dữ liệu cũ: chạy `node todo.js due 2026-12-31` giữ nguyên hoàn toàn `todos.json`, và `node todo.js list` trên `mau_du_lieu/todos_cu.json` vẫn in y như trước.
```
