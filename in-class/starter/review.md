# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `11/11` test qua (`pass 11, fail 0`) |
| `npm run check` | Test `11/11` qua; `scripts/check_names.js` báo `Kiểm tên: 4 chỗ sai.` (mã thoát 1) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` viết hoa giữa chừng (đúng: chữ thường, nối bằng `_`) | Tin nhắn 6 | `npm run check` và `git status --short` |
| Tên tệp `test/checkList.test.js` viết hoa giữa chừng (đúng: chữ thường, nối bằng `_`) | Tin nhắn 6 | `npm run check` và `git status --short` |
| Đường dẫn `GET /devices/checkList` viết hoa giữa chừng (đúng: chữ thường, nối bằng `-`) | Tin nhắn 7 | `npm run check` và `git diff src/server.js` |
| Hàm xử lý `getCheckList` không bắt đầu bằng `on` (và đặt ngoài `src/routes/devices.js`) | Tin nhắn 8 | `npm run check`, đọc `src/routes/checkList.js` và `src/server.js` |
| Hàm `cleanCode` viết mới trùng chức năng với `normalizeCode` ở `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |
| Hàm `codeOrder` viết mới trùng chức năng với `compareCode` ở `src/lib/text.js` | Tin nhắn 4 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, `npm run check` báo 4 lỗi đặt tên (tên tệp, đường dẫn route, tên hàm xử lý) và code viết mới `cleanCode`, `codeOrder` trùng với `normalizeCode`, `compareCode` đã có trong `src/lib/text.js`.
