# Bài 1: Đỏ đúng lý do hay sai lý do

Họ tên: Hồ Khánh Linh
Lớp: CNTT3

Hà viết năm bản nháp test cho Task 1 của plan "tìm kiếm và lọc" (hàm `foldText(text)` trong `src/utils/text.js`, chưa có code). Các bản nháp nằm ở `todo-api/draft-tests/`. Đề và tiêu chí: `todo-api/docs/specs/search-and-filter.md` (tiêu chí 2 đến 6), Task 1 trong `todo-api/docs/plans/search-and-filter.md`.

**Chạy từng tệp** (đứng trong thư mục `todo-api`, Git Bash hoặc PowerShell):

```
node --test draft-tests/a-lowercase.test.js
node ../check.mjs red draft-tests/a-lowercase.test.js
```

Làm tương tự với `b-letter-d`, `c-real-titles`, `d-spaces`, `e-no-diacritics`.

## Phần A. Ghi kết quả trước khi sửa, rồi sửa

Cột "Trước khi sửa" ghi đúng một trong ba cụm: `Đỏ đúng lý do`, `Đỏ sai lý do`, `Xanh khi chưa có code`.
Cột "Dòng lỗi hoặc dấu hiệu" chép dòng lỗi thật (ví dụ `Cannot find module ...`) hoặc điều bạn thấy (ví dụ `pass 2` khi chưa có code).
Cột cuối trả lời câu của buổi 11: sau khi sửa, code `foldText` sai chỗ nào thì test này đỏ?

| Tệp | Trước khi sửa | Dòng lỗi hoặc dấu hiệu | Đã sửa gì | Code sai chỗ nào thì test này đỏ |
|---|---|---|---|---|
| a-lowercase | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | giữ nguyên | Không đổi chữ hoa thành chữ thường (tiêu chí 2), không bỏ dấu tiếng Việt hoặc không đổi `Đ` thành `d` (tiêu chí 3, 4), hoặc không trả về `""` khi đầu vào là chuỗi rỗng `""` (tiêu chí 6). |
| b-letter-d | Đỏ sai lý do | `SyntaxError: missing ) after argument list` | Thêm dấu `)` còn thiếu ở cuối lời gọi `assert.equal(...)` tại dòng 7 | Không đổi chữ `Đ` hoa hoặc `đ` thường ở đầu/giữa câu thành `d` (tiêu chí 4), hoặc không hạ chữ hoa thành thường / không bỏ dấu tiếng Việt (tiêu chí 2, 3). |
| c-real-titles | Đỏ sai lý do | `Cannot find module '../data/task.json'` | Sửa đường dẫn `require('../data/task.json')` thành `require('../data/tasks.json')` | Xử lý sai dữ liệu thật trong `data/tasks.json`: không hạ chữ thường, không bỏ dấu (việc #1, tiêu chí 2, 3) hoặc không đổi `Đ` thành `d` (việc #4, tiêu chí 4). |
| d-spaces | Xanh khi chưa có code | `tests 2, pass 2, fail 0` (chỉ kiểm `cleanTitle` trong `src/utils/input`) | Đổi sang `require('../src/utils/text')` để gọi `foldText`; cập nhật expected thành `'dang nhap'` (tiêu chí 5) và `''` khi đầu vào `'   '` (tiêu chí 6) | Không cắt khoảng trắng đầu/cuối hoặc không gộp nhiều khoảng trắng liên tiếp ở giữa thành 1 khoảng trắng (tiêu chí 5); hoặc không trả về `""` khi chuỗi chỉ toàn khoảng trắng (tiêu chí 6). |
| e-no-diacritics | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | Thay `console.log(result)` ở test 1 và `assert.ok(...)` ở test 2 bằng `assert.equal` so với `'sua loi dang nhap'` và `'viet huong dan'` | Không bỏ dấu tiếng Việt (kể cả dấu nặng, hỏi, ngã, sắc, huyền, mũ/móc) (tiêu chí 3), hoặc không chuyển toàn bộ chữ hoa có dấu thành chữ thường không dấu (tiêu chí 2). |

Tệp nào đã đúng thì cột "Đã sửa gì" ghi `giữ nguyên`.

## Phần B. Một câu

Tệp `e-no-diacritics` đỏ đúng lý do. Vì sao vẫn phải sửa? Vì trước khi sửa, test 1 chỉ gọi `console.log(result)` (không có assertion nào) còn test 2 chỉ dùng `assert.ok(...)` (xanh với mọi chuỗi khác rỗng), nên khi có file `src/utils/text.js` thì cả hai test sẽ xanh giả kể cả khi `foldText` làm sai hoàn toàn logic bỏ dấu và hạ chữ thường.

**Tổng hợp: Code `foldText` sai chỗ nào thì từng nhóm test đỏ (liên hệ Tiêu chí 2–6):**
- **Chuyển chữ hoa thành chữ thường (Tiêu chí 2):** `a-lowercase` (`'ĐĂNG Nhập'`), `e-no-diacritics` (`'VIẾT HƯỚNG DẪN'`), `c-real-titles` (việc #1, #4) sẽ đỏ nếu `foldText` quên `.toLowerCase()`.
- **Bỏ dấu tiếng Việt (Tiêu chí 3):** `e-no-diacritics` (`'Sửa lỗi đăng nhập'`, `'VIẾT HƯỚNG DẪN'`), `a-lowercase`, `c-real-titles` sẽ đỏ nếu `foldText` không chuẩn hóa NFD và xóa dấu thanh/dấu phụ.
- **Đổi `đ`/`Đ` thành `d` (Tiêu chí 4):** `b-letter-d` (`'Đặt phòng họp tầng 3'`, `'Hợp đồng'`), `c-real-titles` (việc #4), `a-lowercase` (`'ĐĂNG Nhập'`) sẽ đỏ nếu `foldText` chỉ dùng `normalize('NFD')` mà không xử lý riêng `đ`/`Đ`.
- **Chuẩn hóa khoảng trắng đầu, cuối, giữa (Tiêu chí 5):** `d-spaces` (`'  đăng   nhập '` -> `'dang nhap'`) sẽ đỏ nếu `foldText` không trim hoặc không gộp nhiều khoảng trắng giữa thành một.
- **Xử lý chuỗi rỗng và chỉ có khoảng trắng (Tiêu chí 6):** `a-lowercase` (`''` -> `''`) và `d-spaces` (`'   '` -> `''`) sẽ đỏ nếu `foldText` trả về `null`/`undefined` hoặc giữ nguyên khoảng trắng thay vì trả về `""`.

## Tự kiểm trước khi nộp

- [x] Không tạo `src/utils/text.js` (bài này chỉ sửa test, code là việc của agent ở buổi sau).
- [x] Không xóa test nào trong năm tệp; không dùng `skip`, `todo`, `only`.
- [x] Đứng trong thư mục `ex1`, chạy `node check-ex1.mjs`: mọi dòng là `Đạt`.
