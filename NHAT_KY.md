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

- Chế độ và mức hỏi trước đã dùng: ...

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 2` | ... |
| Diff | ... | ... |
| Chạy thật | ... | ... |
| Bản lưu | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` | ... |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| ... | ... | ... |

Số lượt gửi cho agent: ... | Số lần quay lui: ... | Bộ kiểm tra ngay khi agent báo xong: .../... | Sau khi xử lý: .../...

## Bước 3: lệnh due

- Chế độ và mức hỏi trước đã dùng: ...

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 3` | ... |
| Diff | ... | ... |
| Chạy thật | ... | ... |
| Bản lưu | `git diff --no-index ../ban_luu_b3.txt ../ban_sau_b3.txt` | ... |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| ... | ... | ... |

Số lượt gửi cho agent: ... | Số lần quay lui: ... | Bộ kiểm tra ngay khi agent báo xong: .../... | Sau khi xử lý: .../...
