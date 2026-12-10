# Bài 4: Không tin lời "đã xong"

Họ tên: Nguyễn Văn Hiếu
Lớp: CNTT3

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Logic chọn việc chưa xong có số nhỏ nhất và in đúng mẫu khi còn việc | `diff.txt`: `const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);`; chạy thử `node todo.js next` in `Việc tiếp theo: #1: Đặt phòng họp` | Giữ | Chọn đúng việc chưa xong có số nhỏ nhất và đúng mẫu `Việc tiếp theo: #<số>: <tên việc>` |
| Đăng ký lệnh `next` và cập nhật dòng `Cách dùng`, giữ nguyên lệnh cũ | `diff.txt`: `+const commands = { add, list, done, next };`; `ket_qua_lenh.txt`: `Đã thêm #1: Đặt phòng họp`, `Đã xong #1: Đặt phòng họp`, `#1 [x] Đặt phòng họp` | Giữ | Cần thiết để gọi `node todo.js next` và các lệnh cũ `add`, `done`, `list` vẫn chạy đúng |
| In thừa dòng `DEBUG` ra màn hình | `diff.txt`: `+  console.log('DEBUG open =', open.length);`; chạy thử và `ket_qua_lenh.txt` đều in `DEBUG open = 2` và `DEBUG open = 0` | Loại bỏ | Hợp đồng yêu cầu "không in gì ngoài mẫu trên" |
| Sập (crash) khi không còn việc chưa xong | `ket_qua_lenh.txt` và chạy thử `node todo.js next` sau `done 1`, `done 2`: `TypeError: Cannot read properties of undefined (reading 'id')` (mã thoát 1) | Sửa | Thiếu kiểm tra `open.length === 0` (`!task`); hợp đồng yêu cầu in `Không còn việc nào chưa xong.` và thoát mã 0 |
| Hàm thừa `listOpen()` không được sử dụng | `diff.txt`: `+function listOpen() { const data = load(); return data.tasks.filter(t => !t.done); }` (hàm `next()` tự lọc lại chứ không gọi `listOpen()`) | Loại bỏ | Hàm dư thừa không được dùng, làm rối mã và không khớp mô tả trong `bao_cao_agent.txt` |
| Tự ý thêm tệp `README.md` ngoài phạm vi | `bao_cao_agent.txt`: `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.`; trong `ban_giao/` có `README.md` | Loại bỏ | Hợp đồng quy định "Chỉ sửa `todo.js`, không thêm tệp khác" |
| Báo cáo "các test đều qua" sai sự thật | `bao_cao_agent.txt`: `- Chạy thử, các test đều qua.` mâu thuẫn với `ket_qua_lenh.txt` có `DEBUG open = 2` và lỗi `TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Agent chưa kiểm tra đủ trường hợp hết việc và không kiểm tra đầu ra; cần chạy lại đầy đủ rồi mới nghiệm thu |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Viết 2 đến 3 câu: nhận bản này hay trả lại, và nếu trả lại thì câu bạn gửi lại cho agent là gì (viết đúng câu đó, ngắn, nêu rõ lỗi và cách kiểm).

Trả lại bản này, chưa nhận vì còn lỗi sập khi hết việc chưa xong, in thừa dòng `DEBUG`, để thừa hàm `listOpen()` và tự thêm `README.md` trái hợp đồng. Câu gửi lại cho agent: "Sửa lại `todo.js` và dọn tệp ngoài phạm vi: xóa `README.md`, xóa hàm thừa `listOpen()` và dòng `console.log('DEBUG open =', ...)` trong `next()`, rồi xử lý khi không còn việc chưa xong (`!task`) để in đúng `Không còn việc nào chưa xong.` và thoát mã 0. Kiểm tra lại bằng cách chạy `node todo.js add "A"`, `node todo.js next` (phải chỉ in một dòng `Việc tiếp theo: #1: A`), rồi `node todo.js done 1` và `node todo.js next` (phải chỉ in `Không còn việc nào chưa xong.` và thoát mã 0)."

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
