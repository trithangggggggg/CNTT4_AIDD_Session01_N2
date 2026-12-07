# Trả lời bài N2: "Không có test nào lỗi"

## 1. Kết quả `npm test` trước và sau mỗi lần sửa

### Trước khi sửa (nguyên trạng ban đầu)
- Trong `starter/todo-app/package.json`, `scripts.test` là `"node --test test/*.spec.js"`, không khớp với 3 tệp test hiện có (`test/filters.test.js`, `test/render.test.js`, `test/tasks.test.js`).
- Kết quả `npm test`:
  - `# tests 0`
  - `# suites 0`
  - `# pass 0`
  - `# fail 0`
  - `# cancelled 0`, `# skipped 0`, `# todo 0`

### Sau lần sửa 1 (sửa `starter/todo-app/package.json`)
- Nội dung sửa: đổi `"test": "node --test test/*.spec.js"` thành `"test": "node --test test/*.test.js"`.
- Kết quả `npm test` (thoát mã lỗi `1`):
  - `# tests 4`
  - `# suites 0`
  - `# pass 3`
  - `# fail 1`
  - Chi tiết test lỗi: test thứ 3 (`tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12` trong `test/render.test.js`) báo `TypeError: Cannot read properties of undefined (reading 'getFullYear')` tại `todayLocal` (`src/filters.js:2`) vì `renderTitle(tasks, now)` trong `src/render.js` gọi `overdue(tasks)` mà không truyền `now`.

### Sau lần sửa 2 (sửa `starter/todo-app/src/render.js`)
- Nội dung sửa: đổi `const n = overdue(tasks).length;` thành `const n = overdue(tasks, now).length;`.
- Kết quả `npm test` (thoát mã `0`):
  - `# tests 4`
  - `# suites 0`
  - `# pass 4`
  - `# fail 0`
  - Cả 4 test ở 3 tệp test đều qua:
    1. `09:00 ngày 07/12: chỉ T1 quá hạn` (`ok 1`)
    2. `06:30 ngày 08/12: T1 và T2 quá hạn` (`ok 2`)
    3. `tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12` (`ok 3`)
    4. `đánh dấu T2 đã xong, không đổi danh sách gốc` (`ok 4`)

### Tóm tắt

| Lúc | `npm test` |
|---|---|
| Trước khi sửa | `# tests 0`, `# fail 0` |
| Sau lần sửa 1 (`package.json`) | `# tests 4`, `# pass 3`, `# fail 1` |
| Sau lần sửa 2 (`src/render.js`) | `# tests 4`, `# pass 4`, `# fail 0` |

## 2. Vì sao câu "không có test nào lỗi" của agent đúng mà vẫn không đủ để nhận?

1. **Đúng về mặt câu chữ / số liệu thô:** Khi chạy `npm test` ban đầu, lệnh `node --test test/*.spec.js` không tìm thấy tệp nào khớp đuôi `.spec.js`, nên Node test runner kết thúc với mã thoát `0` và in `# tests 0`, `# fail 0`. Về mặt kỹ thuật, đúng là không có test nào bị đánh dấu lỗi (`# fail 0`).
2. **Không đủ để nghiệm thu:** Lý do `# fail 0` là vì **không có test nào được chạy (`# tests 0`)**, chứ không phải vì mã nguồn đúng. Thực tế cả 3 tệp test đều dùng đuôi `.test.js` (`filters.test.js`, `render.test.js`, `tasks.test.js`) với tổng cộng 4 test, và hàm `renderTitle` trong `src/render.js` vẫn đang bị lỗi (thiếu truyền `now` vào `overdue(tasks, now)`), làm `render.test.js` crash nếu được chạy.
3. **Bài học kiểm chứng (chặng kiểm tra trong vòng lặp agent):** Không chỉ nhìn mỗi `# fail 0` hay mã thoát `0` của lệnh kiểm tra. Phải luôn đọc số test đã chạy (`# tests`) và số test qua (`# pass`) trước khi nhìn số lỗi (`# fail`), đối chiếu với số test kỳ vọng của dự án (4 test trong 3 tệp) để chắc chắn chặng kiểm tra thực sự có chạy và bao phủ đúng chức năng trước khi bàn giao.
