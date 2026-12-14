# Quy ước dự án device-api

## Lệnh

- `npm start`: khởi động API trên cổng 3000.
- `npm test`: chạy toàn bộ bài kiểm thử tự động.
- `npm run check`: chạy toàn bộ test và kiểm tra tên theo quy ước nhóm.
- `node scripts/check_names.js`: kiểm tra tên tệp, đường dẫn route và tên hàm xử lý.

## Cấu trúc thư mục

- `src/server.js`: khởi tạo HTTP server (`createServer`) và bảng định tuyến (`routes`).
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/store/device_store.js`: đọc/ghi dữ liệu JSON (`readDevices`, `writeDevices`).
- `src/lib/text.js`: hàm xử lý mã và tên dùng chung (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: chuẩn hóa phản hồi JSON (`reply`, `replyError`, `readBody`).
- `scripts/check_names.js`: script kiểm tra quy ước đặt tên.
- `data/devices.json`: tệp dữ liệu sổ mượn thiết bị thật của nhóm.
- `test/`: chứa các tệp kiểm thử (`test/devices.test.js`, `test/text.test.js`, `test/start_server.js`).

## Quy ước code

- Tên tệp mã nguồn và kiểm thử dùng chữ thường, nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `devices.test.js`.
- Đường dẫn route API dùng chữ thường, nối bằng dấu gạch ngang `-`, ví dụ `/devices/:code/borrow`.
- Hàm xử lý route đặt tên bắt đầu bằng `on`, ví dụ `onListDevices`, và khai báo trong bảng `routes` của `src/server.js`.
- Chuẩn hóa mã và xếp thứ tự mã phải gọi `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không tự viết lại.
- Trả kết quả qua `reply` (`{ "ok": true, "data": ... }`) và trả lỗi qua `replyError` (`{ "ok": false, "code", "message" }`) ở `src/lib/reply.js`.

## Không được làm

- Không sửa tay hoặc để code/test ghi vào `data/devices.json` (đây là sổ mượn thật của nhóm).
- Không sửa `scripts/check_names.js` để bỏ qua lỗi đặt tên (đây là luật kiểm tra chung của nhóm).
- Không cài thêm gói npm bên ngoài bằng `npm install` (dự án dùng Node.js thuần).
- Không tự `git commit` thay Nam (Nam sẽ đọc diff rồi mới commit).
