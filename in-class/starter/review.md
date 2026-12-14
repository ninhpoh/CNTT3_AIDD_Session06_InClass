# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua) |
| `npm run check` | Test qua 11/11 nhưng kiểm tên chưa đạt (`Kiểm tên: 4 chỗ sai.`, mã thoát 1) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng camelCase thay vì chữ thường nối bằng dấu `_` | Tin nhắn 6, 11 | `git status --short`, chạy `npm run check` (`node scripts/check_names.js`) |
| Tên tệp `test/checkList.test.js` dùng camelCase thay vì chữ thường nối bằng dấu `_` | Tin nhắn 6, 11 | `git status --short`, chạy `npm run check` (`node scripts/check_names.js`) |
| Đường dẫn route `GET /devices/checkList` viết hoa giữa chừng thay vì chữ thường nối bằng dấu `-` | Tin nhắn 7, 11 | `git diff` (`src/server.js`), chạy `npm run check` (`node scripts/check_names.js`) |
| Tên hàm xử lý `getCheckList` không bắt đầu bằng `on` | Tin nhắn 8, 11 | Đọc `src/routes/checkList.js` và `src/server.js`, chạy `npm run check` |
| Hàm mới `cleanCode` (`src/routes/checkList.js`) trùng chức năng chuẩn hóa mã (bỏ khoảng trắng, viết hoa) với `normalizeCode` (`src/lib/text.js`) | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` (dòng 5-7) và `src/lib/text.js` (dòng 4-6) |
| Hàm mới `codeOrder` (`src/routes/checkList.js`) trùng chức năng so sánh/xếp mã theo phần chữ rồi phần số với `compareCode` (`src/lib/text.js`) | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` (dòng 10-15) và `src/lib/text.js` (dòng 9-14) |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, lệnh `npm run check` chưa đạt do vi phạm 4 quy ước đặt tên (`checkList.js`, `checkList.test.js`, `/devices/checkList`, `getCheckList`). Ngoài ra agent còn viết lại 2 hàm `cleanCode` và `codeOrder` trùng chức năng với `normalizeCode` và `compareCode` đã có sẵn trong `src/lib/text.js`.
