# Thiết kế: thêm "hạn của việc" cho app Todo

Họ tên: Trần Ngọc Linh
Lớp: HN_KS24_CNTT04

Đọc `HOP_DONG_V2.md` trước. Điền cả bốn mục. Mục 1 và 2 viết **trước khi giao bất cứ việc gì** cho agent.

## 1. Khung tổng cho cả tính năng

Khung này nói về tính năng nhìn từ xa (chưa tách bước). Tiêu chí hoàn thành 6 đến 10 gạch, mỗi gạch là một lệnh cộng kết quả mong đợi, phải có cả dữ liệu cũ và các trường hợp lỗi.

```text
Mục tiêu: Thêm tính năng "hạn của việc" cho app Todo theo `HOP_DONG_V2.md`, gồm thêm việc có hạn (`add ... --han <YYYY-MM-DD>`), hiển thị hạn trong `list`, và truy vấn việc đến hạn/quá hạn bằng lệnh `due [<ngày>]`.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục `todo.js`. Dữ liệu cũ (mẫu ở `mau_du_lieu/todos_cu.json`) chỉ có các trường `id`, `title`, `done` và không có trường `due`.

Ràng buộc: Chỉ sửa `todo.js`, không thêm tệp khác và không cài gói npm. Ngày luôn theo định dạng `YYYY-MM-DD` và phải có thật trên lịch. Không có `--han` thì việc không có trường `due` và chạy như bản cũ. Dữ liệu cũ không có trường `due` phải đọc và in y như bản cũ. Lệnh `due` chỉ đọc, không ghi `todos.json`. Ba lệnh cũ `add`, `list`, `done` giữ nguyên hành vi và không in dòng debug thừa.

Tiêu chí hoàn thành:
- Thêm việc có hạn (nhiều từ không cần dấu nháy): `node todo.js add Đặt phòng họp --han 2026-12-20` in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` (mã 0) và lưu `due: "2026-12-20"` trong `todos.json`.
- Thêm việc không hạn giữ nguyên bản cũ: `node todo.js add "Gửi lịch demo"` in `Đã thêm #2: Gửi lịch demo` và object trong `todos.json` không chứa khóa `due`.
- Lỗi ngày hoặc thiếu giá trị khi `add`: `node todo.js add A --han 20-12-2026`, `node todo.js add A --han 2026-02-30` và `node todo.js add A --han` đều in đúng một dòng lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Hiển thị hạn trong `list`: với việc #1 có hạn `2026-12-20` (cả khi chưa xong `[ ]` lẫn đã xong `[x]`) và #2 không hạn, `node todo.js list` in `#1 [ ] Đặt phòng họp (hạn 2026-12-20)` (hoặc `[x]`) và `#2 [ ] Gửi lịch demo`.
- Tương thích dữ liệu cũ: khi dùng `mau_du_lieu/todos_cu.json`, `node todo.js list` in đúng 3 dòng `#1 [ ] Đặt phòng họp`, `#2 [x] Gửi lịch demo`, `#3 [ ] Soát lại báo cáo tuần` (mã 0, không sập).
- Lệnh `due <ngày>`: `node todo.js due 2026-12-20` chỉ in việc chưa xong có hạn `<= 2026-12-20`, xếp theo hạn tăng dần (cùng hạn thì số nhỏ trước), gắn `, quá hạn` nếu hạn `< 2026-12-20`; không có việc nào thì in `Không có việc đến hạn.` (mã 0).
- Mặc định hôm nay, chỉ đọc và kiểm tra ngày sai của `due`: `node todo.js due` dùng ngày hôm nay theo giờ máy và không thay đổi `todos.json`; `node todo.js due 2026-13-40` và `node todo.js due abc` in một dòng lý do và thoát mã 1.
- Ba lệnh cũ giữ nguyên: `node todo.js add "A"`, `node todo.js done 1`, `node todo.js list` chạy đúng như `HOP_DONG.md` và `done 1` trên việc có hạn không làm mất trường `due`.
```

## 2. Chia thành ba bước

Mỗi bước phải: (a) làm xong thì app **vẫn chạy được** và kiểm được ngay, (b) nhỏ đủ để đọc hết diff trong vài phút, (c) có lệnh kiểm riêng. Bước sau dựa trên bước trước.

| Bước | Việc làm | Lệnh kiểm (nêu kết quả mong đợi) | Vì sao đặt ở thứ tự này |
|---|---|---|---|
| 1 | Mở rộng `add` hỗ trợ `--han <YYYY-MM-DD>` ở cuối lệnh, kiểm tra ngày hợp lệ có thật trên lịch, lưu trường `due` vào `todos.json` (không có `--han` thì không tạo khóa `due`) | `node kiem_tra.js 1` đạt 10/10; `node todo.js add "Họp" --han 2026-12-20` in `Đã thêm #1: Họp (hạn 2026-12-20)`; `node todo.js add A --han 2026-02-30` thoát mã 1 | Phải tạo dữ liệu `due` và hàm kiểm tra ngày trước thì bước hiển thị và truy vấn mới có dữ liệu thật để chạy; dừng ở bước 1 app vẫn chạy ổn định |
| 2 | Cập nhật `list` hiển thị `(hạn <ngày>)` cho việc có trường `due` (cả `[ ]` và `[x]`), giữ nguyên việc không có `due` và dữ liệu cũ | `node kiem_tra.js 2` đạt 14/14; `node todo.js list` trên `todos_cu.json` giống hệt `../ban_luu_b2.txt` | Dựa trên trường `due` đã lưu ở Bước 1, giúp người dùng thấy hạn ngay trong danh sách mà chưa đụng tới logic lọc/sắp xếp phức tạp |
| 3 | Thêm lệnh `due [<ngày>]`: lọc việc chưa xong có hạn `<= ngày` (mặc định hôm nay của máy), xếp hạn tăng dần rồi số nhỏ trước, đánh dấu `, quá hạn` nếu `< ngày`, chỉ đọc | `node kiem_tra.js 3` đạt 20/20; `node todo.js due 2026-12-20` in đúng thứ tự và nhãn `, quá hạn`; `node todo.js due 2026-13-40` thoát mã 1 | Tái sử dụng hàm kiểm tra ngày của Bước 1 và quy ước định dạng của Bước 2; tách phần logic nhiều nhánh ra bước cuối để dễ soi diff và kiểm chứng |

## 3. Cách giao cho Antigravity cho từng bước

Với mỗi bước chọn **chế độ** (Fast hay Planning) và **mức hỏi trước** (xin duyệt từng lệnh, duyệt từng thay đổi tệp), kèm lý do ngắn. Bước nào dễ lệch hơn thì cần duyệt kỹ hơn.

| Bước | Chế độ | Mức hỏi trước | Lý do |
|---|---|---|---|
| 1 | Fast | Hỏi trước từng lệnh terminal và từng thay đổi tệp | Phạm vi gói gọn trong hàm `add` và hàm kiểm tra ngày theo khung đã chi tiết; hỏi trước để kiểm kỹ logic kiểm tra ngày có thật và không thêm khóa `due` khi thiếu `--han` |
| 2 | Fast | Hỏi trước từng lệnh terminal và từng thay đổi tệp | Sửa đổi rất nhỏ ở hàm `list`; Fast đủ nhanh gọn, còn hỏi trước giúp chắc chắn không làm hỏng định dạng dữ liệu cũ |
| 3 | Planning | Hỏi trước từng lệnh terminal và từng thay đổi tệp | Lệnh `due` có nhiều nhánh xử lý (mặc định ngày máy địa phương, lọc hai điều kiện, sắp xếp hai tiêu chí, gắn `, quá hạn`, không ghi dữ liệu) nên cần xem kế hoạch rõ trước khi sửa |

## 4. Rủi ro đoán trước

Ghi **ít nhất 4 chỗ** bạn đoán agent dễ làm sai hoặc làm thừa trong tính năng này, và cách bạn sẽ phát hiện từng chỗ (lệnh nào, thấy gì). Cuối bài, bạn so với thực tế ở `TONG_KET.md`.

| Chỗ dễ sai | Vì sao tôi đoán vậy | Cách phát hiện (lệnh và kết quả) |
|---|---|---|
| Kiểm tra ngày chỉ dùng regex hoặc `new Date(str)` nên chấp nhận ngày không có thật như `2026-02-30` hoặc `2026-02-29` | Trong JavaScript, `new Date("2026-02-30")` tự cuộn sang `2026-03-02` thay vì báo `Invalid Date` | Chạy `node todo.js add A --han 2026-02-30` và `node kiem_tra.js 1`: phải báo 1 dòng lỗi, mã thoát `1`, không ghi vào `todos.json` |
| Dùng `new Date().toISOString().slice(0, 10)` (giờ UTC) cho mặc định hôm nay của `due` | Cách viết ngắn hay được agent chọn nhưng sẽ lệch ngày so với múi giờ địa phương `+07:00` vào đầu ngày | Đọc `git diff` hàm lấy ngày hôm nay và chạy `node kiem_tra.js 3` (tình huống `due không đưa ngày`) |
| Vẫn lưu `due: undefined`/`due: null` khi không có `--han`, hoặc `list` in `(hạn undefined)` trên dữ liệu cũ | Viết gộp mẫu chuỗi mà quên kiểm tra `if (t.due)` hoặc gán mặc định trường `due` cho mọi object | Chạy `node kiem_tra.js 1`, `node kiem_tra.js 2` và so `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` (phải không có khác biệt) |
| Quên chặn tên việc rỗng khi người dùng chỉ gõ `add --han 2026-12-20` hoặc xử lý sai khi dư tham số sau `--han <ngày>` | Khi tách `--han` ở cuối `args`, phần tên việc phía trước thành mảng rỗng; nếu không kiểm tra rỗng lại sẽ tạo việc không tên | Chạy thử phá `node todo.js add --han 2026-12-20` (phải báo lỗi mã `1` và không ghi dữ liệu) |
| Tự ý thêm tệp thừa (như `README.md`) hoặc để sót dòng `console.log` debug qua 3 bước | Agent hay thêm tài liệu hướng dẫn hoặc quên xóa log kiểm tra khi làm tính năng nhiều bước | Chạy `git status --short` và `git diff --stat` sau mỗi bước: chỉ được thấy `M todo.js` |
