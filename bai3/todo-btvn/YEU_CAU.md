# Yêu cầu cho lệnh `undone`

Họ tên: Trần Thị Khánh Huyền
Lớp: ...

Trong thư mục này có `todo.js` (app hiện tại), `HOP_DONG.md` (hợp đồng app) và `kiem_tra.js` (bộ kiểm tra 8 tình huống). Dữ liệu lưu trong `todos.json` cùng thư mục.

Mục tiêu: Thêm lệnh `undone <số>` để mở lại một việc đã đánh dấu xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Các lệnh hiện tại là `add`, `list` và `done`. `todo.js` ở thư mục gốc cùng thư mục với `todos.json`; danh sách việc được lưu theo trường `id`, `title`, `done`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không đổi tên hay cách lưu của `todos.json`. Ba lệnh cũ `add`, `list`, `done` phải giữ nguyên hành vi.

Tiêu chí hoàn thành:
- Sau `node todo.js add "Đặt phòng họp"` và `node todo.js done 1`, chạy `node todo.js undone 1`: in đúng `Đã mở lại #1: Đặt phòng họp` và `node todo.js list` hiển thị `#1 [ ] Đặt phòng họp`.
- Với hai việc đã xong, chạy `node todo.js undone 2`: chỉ số 2 trở lại `[ ]`, số 1 vẫn là `[x]`.
- Chạy `node todo.js undone 99` với số không có trong danh sách: in một dòng lý do, thoát mã 1 và không đổi dữ liệu.
- Chạy `node todo.js undone abc`: in một dòng lý do vì số không hợp lệ, thoát mã 1 và không đổi dữ liệu.
- Chạy `node todo.js undone`: in một dòng lý do vì thiếu số, thoát mã 1 và không đổi dữ liệu.
- Chạy `node todo.js undone 2` khi số 2 tồn tại nhưng đang chưa xong: in một dòng lý do, thoát mã 1 và không đổi dữ liệu.
- Ba lệnh cũ vẫn chạy: `node todo.js add "A"`, `node todo.js list` và `node todo.js done 1` cho kết quả như hợp đồng.
