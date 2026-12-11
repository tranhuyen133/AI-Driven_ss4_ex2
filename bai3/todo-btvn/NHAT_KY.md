# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Trần Thị Khánh Huyền (theo `YEU_CAU.md`)
- Lớp: Chưa có thông tin trong repo
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Không có ghi nhận trong repo
- Cài đặt hỏi trước đã bật: Không có ghi nhận trong repo
- Ngày bổ sung nhật ký: 2026-12-11

## 1. Các lệnh đã chạy, kết quả đọc được

Các kết quả dưới đây là lần kiểm chứng bản hiện có trong phiên bổ sung nhật ký này. Repo không lưu kết quả chạy trước khi giao cho agent hay phiên Antigravity ban đầu.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Kiểm tra bộ tình huống | `node kiem_tra.js` | `8/8 tình huống đạt.` (Node `v26.13.0` trong môi trường kiểm tra; hợp đồng yêu cầu Node 22.) |
| Thử luồng thành công trong thư mục tạm | `node todo.js add "Đặt phòng họp"`; `node todo.js done 1`; `node todo.js undone 1`; `node todo.js list` | In lần lượt `Đã thêm #1: Đặt phòng họp`, `Đã xong #1: Đặt phòng họp`, `Đã mở lại #1: Đặt phòng họp`, `#1 [ ] Đặt phòng họp`. |
| Thử lỗi trong thư mục tạm | `node todo.js undone 99`; `node todo.js undone abc`; `node todo.js undone` | Lần lượt in `Không có việc #99.`, `Số việc không hợp lệ: "abc".`, `Số việc không hợp lệ: "".`; cả ba thoát mã 1. |
| Kiểm tra lịch sử | `git log --oneline` | `09a5609 Yêu cầu: lệnh undone`<br>`b0ae7cd Thêm lệnh undone`<br>`eff4cdc first commit` |
| Kiểm tra phạm vi commit triển khai | `git show --stat --oneline b0ae7cd -- bai3/todo-btvn` | Commit `b0ae7cd` chỉ đổi `bai3/todo-btvn/todo.js` (15 dòng thêm, 3 dòng xóa). |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` trong `bai3/todo-btvn` | Cả 8 tình huống đạt: lệnh cũ, mở lại, chỉ đổi đúng việc, và bốn lỗi đều giữ nguyên dữ liệu, in một dòng, thoát mã 1. |
| Lịch sử và phạm vi thay đổi | Chạy `git log --oneline` và `git show --stat --oneline b0ae7cd -- bai3/todo-btvn` | Có ba commit như bảng trên. Commit triển khai chỉ sửa `todo.js`; commit tiếp theo thêm `YEU_CAU.md`. |
| Tự chạy app | Chạy lệnh add/done/undone/list và ba trường hợp lỗi trong bản sao tạm | Việc #1 mở lại đúng, `list` hiện `[ ]`; các lỗi số không tồn tại, sai định dạng và thiếu số đều thoát mã 1. Bộ kiểm tra bao gồm thêm trường hợp việc đã chưa xong. |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Lệnh `undone` mở lại đúng việc; ba lệnh cũ vẫn đạt kiểm tra | Giữ | Khớp yêu cầu và 8/8 tình huống kiểm tra. |
| Bốn trường hợp lỗi đều không đổi dữ liệu, in một dòng và thoát mã 1 | Giữ | Đúng hành vi lỗi quy định trong `YEU_CAU.md`. |
| Chú thích “Bản dựng lại cố định của Lần 0 (người soạn viết, qua 8/8 test lần 0), dùng khi không còn repo buổi 2.” trong `todo.js` | Loại bỏ | Không ảnh hưởng chức năng, không thuộc yêu cầu; lịch sử Git hiện có không chứng minh được thông tin “Lần 0” và kết quả test được nêu trong chú thích. |
| Nội dung và số liệu phiên Antigravity ban đầu (số lượt gửi, chế độ, cài đặt hỏi trước, kết quả ngay khi agent xong) | Sửa | Không có bản ghi trong repo; đánh dấu rõ là chưa xác minh thay vì bịa số liệu. |

## 4. Số liệu

- Số lượt em gửi cho agent: Không xác minh được; repo không lưu phiên Antigravity.
- Bộ kiểm tra ngay khi agent báo xong: Không có bản ghi để xác minh.
- Bộ kiểm tra trong lần bổ sung nhật ký này: 8/8.
- Agent có sửa tệp nào ngoài `todo.js` không: Commit triển khai `b0ae7cd` chỉ sửa `todo.js`; không có dữ liệu phiên để xác minh các thay đổi chưa commit lúc agent làm việc.
