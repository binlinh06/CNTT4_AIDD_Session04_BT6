# Nhật ký Bài tổng hợp: hạn của việc

- Họ tên: Trần Ngọc Linh
- Lớp: HN_KS24_CNTT04
- Ngày làm: 10/12/2026

Mỗi bước điền một khối. Cột "Quyết định" chỉ ghi Giữ, Sửa hoặc Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

## Bước 1: add có hạn

- Chế độ và mức hỏi trước đã dùng: Fast, hỏi trước từng lệnh terminal và từng thay đổi tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 1` | `10/10 tình huống đạt.`; hỏng: không có |
| Diff | `git status --short`, `git diff --stat` | Agent đụng đúng 1 tệp: `M todo.js` (`24 insertions(+), 2 deletions(-)`), không thêm tệp lạ hay dòng debug |
| Chạy thật | `node todo.js add "Nộp báo cáo" --han 2026-12-20`, `node todo.js add "Việc không hạn"`, `node todo.js add "Lỗi ngày" --han 2026-02-30` | In `Đã thêm #4: Nộp báo cáo (hạn 2026-12-20)`, `Đã thêm #5: Việc không hạn`, và lỗi 1 dòng `Ngày không hợp lệ: "2026-02-30".` (mã thoát `1`) |
| Bản lưu | `git diff --no-index ../ban_luu_b1.txt ../ban_sau_b1.txt` | Không in gì (mã thoát `0`, hai bản giống hệt nhau trên dữ liệu cũ) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `isValidDate(str)` kiểm tra định dạng `YYYY-MM-DD` và xác thực lịch thật bằng `Date.UTC` | Giữ | Chặn chính xác ngày sai định dạng lẫn ngày không có thật (`2026-02-30`, `2026-02-29`) |
| Mở rộng `add(args)` chỉ thêm khóa `due` khi có `--han` ở cuối lệnh, vẫn giữ nguyên đường chạy cũ khi không có `--han` | Giữ | Đạt 10/10 `kiem_tra.js 1`, không phá dữ liệu cũ hay lệnh cũ |
| Không thấy chỗ hỏng (không tệp thừa, không dòng debug) | Giữ | Đã xác nhận bằng `git status --short` (`M todo.js`), `git diff --stat` (`+24/-2`) và so bản lưu không khác biệt |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 10/10 | Sau khi xử lý: 10/10

## Bước 2: list hiện hạn

- Chế độ và mức hỏi trước đã dùng: Fast, hỏi trước từng lệnh terminal và từng thay đổi tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 2` | `14/14 tình huống đạt.`; hỏng: không có |
| Diff | `git status --short`, `git diff --stat` | Agent đụng đúng 1 tệp: `M todo.js` (`2 insertions(+), 1 deletion(-)`), chỉ thêm hậu tố `(hạn ...)` trong hàm `list()` |
| Chạy thật | `node todo.js add "Nộp báo cáo" --han 2026-12-20`, `node todo.js done 4`, `node todo.js list` | In đúng `#1 [ ] Đặt phòng họp`, `#2 [x] Gửi lịch demo`, `#3 [ ] Soát lại báo cáo tuần`, `#4 [x] Nộp báo cáo (hạn 2026-12-20)` |
| Bản lưu | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` | Không in gì (mã thoát `0`, dữ liệu cũ không đổi một ký tự) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Chỉ gắn hậu tố `(hạn ${t.due})` khi `t.due` có giá trị, giữ nguyên việc không có `due` và dữ liệu cũ | Giữ | Đạt 14/14 `kiem_tra.js 2`, không in `(hạn undefined)` và giữ nguyên bản lưu dữ liệu cũ |
| Không thấy chỗ hỏng (không tệp thừa, không dòng debug, `done` không làm mất trường `due`) | Giữ | Xác nhận bằng `git status --short` (`M todo.js`), `git diff --stat` (`+2/-1`) và `node kiem_tra.js 2` |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 14/14 | Sau khi xử lý: 14/14

## Bước 3: lệnh due

- Chế độ và mức hỏi trước đã dùng: Planning, hỏi trước từng lệnh terminal và từng thay đổi tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 3` | `20/20 tình huống đạt.`; hỏng: không có |
| Diff | `git status --short`, `git diff --stat` | Agent đụng đúng 1 tệp: `M todo.js` (`26 insertions(+), 2 deletions(-)`), thêm `todayLocal()`, `due(args)`, đăng ký vào `commands` và cập nhật dòng `Cách dùng` |
| Chạy thật | `node todo.js due 2026-12-20`, `node todo.js due 2026-12-01`, `node todo.js due 2026-13-40` | Lần 1 in đúng 3 việc xếp theo hạn rồi số (`#4`, `#6` gắn `, quá hạn`, `#5` không gắn); lần 2 in `Không có việc đến hạn.`; lần 3 báo lỗi 1 dòng `Ngày không hợp lệ: "2026-13-40".` (mã thoát `1`) |
| Bản lưu | `git diff --no-index ../ban_luu_b3.txt ../ban_sau_b3.txt` | Không in gì (mã thoát `0`, dữ liệu cũ không bị ảnh hưởng) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `todayLocal()` lấy ngày theo giờ địa phương của máy (`getFullYear`, `getMonth`, `getDate`) thay vì UTC | Giữ | Tránh lệch ngày do múi giờ `+07:00`, đạt mục `due không đưa ngày` trong `kiem_tra.js 3` |
| Hàm `due(args)` chỉ đọc dữ liệu, tái sử dụng `isValidDate()`, lọc `!t.done && t.due && t.due <= target`, sắp xếp `due` tăng dần rồi `id` tăng dần, gắn `, quá hạn` khi `t.due < target` | Giữ | Đạt đủ 20/20 `kiem_tra.js 3`, đúng hợp đồng `HOP_DONG_V2.md` và không sửa `todos.json` |
| Không thấy chỗ hỏng (không tệp thừa, không dòng debug, giữ nguyên 3 lệnh cũ) | Giữ | Xác nhận bằng `git status --short` (`M todo.js`), `git diff --stat` (`+26/-2`) và so bản lưu không khác biệt |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 20/20 | Sau khi xử lý: 20/20
