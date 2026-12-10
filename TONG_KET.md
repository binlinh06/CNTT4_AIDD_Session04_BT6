# Tổng kết

Họ tên: Trần Ngọc Linh
Lớp: HN_KS24_CNTT04

## 1. Số liệu

| Bước | Số lượt gửi cho agent | Số lần quay lui | Bộ kiểm tra lúc agent báo xong | Bộ kiểm tra sau xử lý | Tệp bị đổi ngoài `todo.js` |
|---|---|---|---|---|---|
| 1 | 1 | 0 | 10/10 | 10/10 | Không |
| 2 | 1 | 0 | 14/14 | 14/14 | Không |
| 3 | 1 | 0 | 20/20 | 20/20 | Không |

## 2. Thử phá bản cuối

Ít nhất 2 tình huống ngoài bộ kiểm tra. Mỗi tình huống: lệnh, kết quả, và quyết định.

| Tình huống | Lệnh đã chạy | Kết quả | Quyết định (Giữ, Sửa, Loại bỏ) và vì sao |
|---|---|---|---|
| Tên việc rỗng khi chỉ truyền `--han <ngày>` | `node todo.js add --han 2026-12-20` | In `Tên việc không được rỗng.` ra stderr, mã thoát `1`, không ghi vào `todos.json` | **Giữ** — đúng hợp đồng `HOP_DONG.md` (tên việc không được rỗng) và không làm hỏng dữ liệu |
| Ngày 29/02 ở năm không nhuận (`2026`) và năm nhuận (`2024`) | `node todo.js add "Thử 29/02/2026" --han 2026-02-29` và `node todo.js add "Thử 29/02/2024" --han 2024-02-29` | Năm `2026` báo `Ngày không hợp lệ: "2026-02-29".` (mã `1`); năm `2024` in `Đã thêm #4: Thử 29/02/2024 (hạn 2024-02-29)` (mã `0`) | **Giữ** — hàm `isValidDate()` kiểm tra chính xác cả quy tắc năm nhuận trên lịch thật |
| Thừa tham số phía sau `--han <ngày>` (đặt `--han` không ở cuối lệnh) | `node todo.js add "Họp" --han 2026-12-20 extra` | In `Đã thêm #4: Họp --han 2026-12-20 extra` (mã `0`), không lưu trường `due` vì `--han` không ở 2 vị trí cuối | **Giữ** (chấp nhận có ghi chú) — `HOP_DONG_V2.md` quy định `--han <ngày>` luôn nằm ở cuối lệnh và bộ test đạt `20/20`; tuy nhiên ghi nhận đây là kẽ hở UX cần siết chặt hơn nếu mở rộng về sau |
| Chạy `due` trên dữ liệu cũ toàn việc không hạn và chạy `due` thừa tham số | `node todo.js due` (trên `mau_du_lieu/todos_cu.json`) và `node todo.js due 2026-12-20 extra` | Lần 1 in `Không có việc đến hạn.` (mã `0`); lần 2 in `Cách dùng: node todo.js due [<YYYY-MM-DD>]` (mã `1`) | **Giữ** — xử lý an toàn dữ liệu cũ không có trường `due` và chặn được tham số thừa của lệnh `due` |

## 3. Dự đoán so với thực tế

Quay lại mục 4 của `THIET_KE.md`. Với mỗi rủi ro bạn đoán: nó có xảy ra không, bạn thấy bằng lệnh nào. Rồi nêu **một rủi ro thực tế xảy ra mà bạn không đoán**.

| Rủi ro đã đoán | Có xảy ra không | Bằng chứng |
|---|---|---|
| Kiểm tra ngày chỉ dùng regex hoặc `new Date(str)` nên lọt ngày không có thật (`2026-02-30`, `2026-02-29`) | Không | `node kiem_tra.js 1` đạt mục `2026-02-30` và chạy thử `node todo.js add "Thử 29/02/2026" --han 2026-02-29` thoát mã `1` (`Date.UTC` chặn chính xác) |
| Dùng `toISOString()` (giờ UTC) cho mặc định hôm nay của `due` gây lệch ngày | Không | Đọc `git diff` thấy dùng `todayLocal()` (`getFullYear`, `getMonth`, `getDate`) và `node kiem_tra.js 3` đạt mục `due không đưa ngày` |
| Vẫn lưu `due: undefined`/`null` khi thiếu `--han` hoặc `list` in `(hạn undefined)` trên dữ liệu cũ | Không | `node kiem_tra.js 1` (`!('due' in ds[1])`), `node kiem_tra.js 2` và `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` trống |
| Quên chặn tên việc rỗng khi chỉ gõ `add --han 2026-12-20` | Không | Chạy thử `node todo.js add --han 2026-12-20` báo `Tên việc không được rỗng.` với mã thoát `1` |
| Tự ý thêm tệp thừa (như `README.md`) hoặc để sót dòng `console.log` debug qua 3 bước | Không | `git status --short` và `git diff --stat` sau cả 3 bước chỉ có duy nhất `M todo.js`, không có dòng debug |

Rủi ro không đoán trước: Khi người dùng gõ nhầm thêm tham số sau `--han <ngày>` (như `node todo.js add "Họp" --han 2026-12-20 extra`), hàm `add()` chỉ kiểm tra `--han` ở cuối mảng `args` nên không báo lỗi mà gộp luôn `--han 2026-12-20 extra` thành tên việc không hạn.

## 4. Một lần "đã xong" nhưng chưa đúng

Sau khi hoàn thành Bước 3, cả bộ kiểm tra (`node kiem_tra.js` đạt `20/20`) lẫn `git diff` đều sạch nên em tưởng phần phân tích `--han` đã kín mọi tình huống nhập liệu. Tuy nhiên, khi tự chạy thật tình huống thử phá `node todo.js add "Họp" --han 2026-12-20 extra` ở Chặng 5, em mới phát hiện app không báo lỗi mà âm thầm tạo việc có tên `"Họp --han 2026-12-20 extra"` và mất luôn ngày hạn. Nếu chỉ tin lời "đã xong" của agent hay chỉ nhìn con số `20/20` của bộ kiểm tra có sẵn mà không tự chạy thử phá thì sẽ không thể phát hiện ra kẽ hở này.

## 5. Nếu làm lại

Viết 3 điều bạn sẽ đổi (ở khung, ở cách chia bước, hoặc ở cách kiểm), mỗi điều một câu và nêu lý do dựa trên điều bạn thấy khi làm.

1. Em sẽ bổ sung ngay vào mục Ràng buộc và Tiêu chí hoàn thành của `LOI_GIAO.md` (Bước 1) yêu cầu báo lỗi nếu cờ `--han` nằm sai vị trí hoặc có tham số thừa phía sau, vì thử phá ở Chặng 5 cho thấy `add "Họp" --han 2026-12-20 extra` bị nuốt vào tên việc thay vì báo lỗi.
2. Em sẽ đưa thêm tình huống năm nhuận/không nhuận (`2026-02-29` và `2024-02-29`) vào tiêu chí khung Bước 1, vì `kiem_tra.js` chỉ kiểm `2026-02-30` nên cần tiêu chí rõ để chắc chắn hàm lịch xử lý đúng tháng 2.
3. Em sẽ liệt kê sẵn 3 đến 4 lệnh thử phá ngay trong bước `THIET_KE.md` để chạy kiểm ngay sau từng bước thay vì chờ đến Chặng 5, giúp phát hiện sớm kẽ hở ngay khi diff của bước đó còn nhỏ.

## 6. Kết quả cuối

Dán vào đây: kết quả `git log --oneline` và dòng cuối của `node kiem_tra.js` (phải `20/20`).

```text
4476170 Bước 3: lệnh due
7fb2a2f Yêu cầu bước 3
a2dac04 Bước 2: list hiện hạn
a6d6fe8 Yêu cầu bước 2
89fea33 Bước 1: add có hạn
393118c Yêu cầu bước 1
3f3ac58 Thiết kế: hạn của việc
3f342ad Điểm xuất phát

20/20 tình huống đạt.
```
