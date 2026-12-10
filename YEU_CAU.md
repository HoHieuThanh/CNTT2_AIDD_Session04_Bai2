# Yêu cầu cho lệnh `undone`

Họ tên: Hồ Hiểu Thanh
Lớp: CNTT2

Trong thư mục này còn có: `todo.js` (app hiện tại, chạy thử để biết app in ra gì), `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác) và `kiem_khung.js` (công cụ kiểm hình thức khung).

Chạy thử (không bắt buộc): `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list`, và thử `node todo.js done abc` để xem một thông báo lỗi trông thế nào.

Nhiệm vụ: viết khung bốn phần cho lệnh mới `undone <số>`, dựa trên `HOP_DONG.md` (hợp đồng app Todo hiện tại) và mục "Việc cần làm" bên dưới. Chỉ viết, chưa giao cho agent (việc giao là Bài 3).

## Việc cần làm (đề bài)

Thêm lệnh `undone <số>`: mở lại một việc đã đánh dấu xong, để nó trở lại chưa xong.

- Làm được: in `Đã mở lại #<số>: <tên việc>`, việc đó trở lại `[ ]` khi `list`.
- Chỉ đổi đúng việc được chỉ định, các việc khác giữ nguyên.
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: thiếu số, số không hợp lệ (ví dụ `abc`), số không có trong danh sách, việc đó chưa xong.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi tên hay đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành từ 4 đến 6 gạch, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi (nhớ có cả trường hợp lỗi và lệnh cũ).

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại việc đã xong được chỉ định và đưa việc đó về trạng thái chưa xong.
Bối cảnh: App chạy bằng `node todo.js <lệnh>` trên Node 22; tệp chính là `todo.js`, dữ liệu lưu trong `todos.json` cùng thư mục. Các lệnh hiện có là `add`, `list`, `done`; `list` in việc chưa xong theo dạng `#<số> [ ] <tên>` và việc đã xong theo dạng `#<số> [x] <tên>`. Lệnh `done 1` thành công in `Đã xong #1: Đặt phòng họp`; lỗi số không hợp lệ như `done abc` in một dòng nêu lý do và thoát mã 1.
Ràng buộc: Chỉ sửa `todo.js`; không cài gói npm, không đổi tên hoặc cách lưu của `todos.json`. Lệnh `undone` chỉ đổi trạng thái việc được chỉ định; việc khác giữ nguyên. Khi không làm được, in một dòng nêu lý do, thoát mã 1 và giữ nguyên dữ liệu. Ba lệnh cũ `add`, `list`, `done` phải giữ nguyên hành vi.
Tiêu chí hoàn thành:
- Với việc #1 đã xong tên `Đặt phòng họp`, chạy `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp`, đổi việc #1 về `[ ]` khi xem bằng `list` và giữ nguyên trạng thái các việc khác.
- Khi thiếu số, chạy `node todo.js undone` in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Với đối số không hợp lệ, chạy `node todo.js undone abc` in đúng `Số việc không hợp lệ: "abc".`, thoát mã 1 và giữ nguyên `todos.json`.
- Khi việc #99 không tồn tại, chạy `node todo.js undone 99` in `Không có việc #99.`, thoát mã 1 và giữ nguyên `todos.json`.
- Với việc #1 đang chưa xong, chạy `node todo.js undone 1` in một dòng nêu việc chưa xong, thoát mã 1 và giữ nguyên `todos.json`.
- Trên dữ liệu trống, chạy `node todo.js add "A" && node todo.js list && node todo.js done 1` lần lượt in `Đã thêm #1: A`, `#1 [ ] A`, `Đã xong #1: A`.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 4 6`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng với kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Đủ bốn trường hợp lỗi và cả lệnh cũ.
