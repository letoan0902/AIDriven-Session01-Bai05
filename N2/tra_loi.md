# N2 — Trả lời: "Không có test nào lỗi"

## 1. Kết quả `npm test` trước và sau mỗi lần sửa (số thật)

### Trước khi sửa (nguyên trạng agent giao)

Lệnh test trong `package.json` là `node --test test/*.spec.js`.

```
> node --test test/*.spec.js

ℹ tests 0
ℹ suites 0
ℹ pass 0
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
```

`# tests 0`, `# pass 0`, `# fail 0` — không có test nào chạy, nên tất nhiên không có test nào lỗi.

### Sau lần sửa 1 — sửa `package.json` (cho test chạy được)

Đổi `"test": "node --test test/*.spec.js"` thành `"test": "node --test"`.
Các tệp test tên là `*.test.js`, nên mẫu `test/*.spec.js` không khớp tệp nào.
`node --test` (không tham số) tự dò các tệp `*.test.js` trong thư mục `test/`.

```
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✖ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc

ℹ tests 4
ℹ suites 0
ℹ pass 3
ℹ fail 1
```

`# tests 4`, `# pass 3`, `# fail 1`. Giờ test mới thật sự chạy, và lộ ra một lỗi thật:

```
TypeError: Cannot read properties of undefined (reading 'getFullYear')
    at todayLocal (src/filters.js:2:17)
    at overdue (src/filters.js:8:17)
    at renderTitle (src/render.js:3:13)
```

### Sau lần sửa 2 — sửa `src/render.js` (cho test render qua)

`renderTitle(tasks, now)` gọi `overdue(tasks)` mà quên truyền `now`,
nên `overdue` gọi `todayLocal(undefined)` → `undefined.getFullYear()` ném lỗi.
Sửa thành `overdue(tasks, now)`.

```
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc

ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
```

`# tests 4`, `# pass 4`, `# fail 0` — đủ 4 test và cả 4 qua. Tiêu đề lúc 09:00 ngày 07/12
là "Việc của nhóm · 1 quá hạn" (chỉ T1 quá hạn; T2 hạn đúng hôm nay nên chưa quá hạn,
T3 đã xong nên không tính).

### Bảng tóm tắt

| Lúc | `# tests` | `# pass` | `# fail` |
|---|---|---|---|
| Trước khi sửa | 0 | 0 | 0 |
| Sau sửa `package.json` | 4 | 3 | 1 |
| Sau sửa `src/render.js` | 4 | 4 | 0 |

## 2. Vì sao câu "không có test nào lỗi" của agent đúng mà vẫn không đủ để nhận

Câu nói **đúng về mặt chữ**: lúc đó `# fail 0`, thật sự không có test nào báo lỗi.
Nhưng nó **đúng mà vô nghĩa**, vì `# tests 0` — không có test nào chạy.
`# fail 0` ở đây chỉ là hệ quả của `# tests 0`: không chạy test thì đương nhiên không có test nào trượt.
Nó không chứng minh được gì về chất lượng mã; nó chỉ chứng minh lệnh test đang không làm việc.

Nguyên nhân: lệnh test trỏ tới mẫu tệp `test/*.spec.js`, nhưng dự án đặt tên tệp test là
`*.test.js`, nên lệnh không tìm thấy tệp nào để chạy.

Bài học về chặng kiểm tra trong vòng lặp agent:
**phải đọc `# tests` (số test đã chạy) TRƯỚC khi tin vào `# fail 0`.**
Một chặng kiểm tra chỉ đáng tin khi `# tests` khớp số test ta kỳ vọng (ở đây là 4).
Khi `# tests` bằng 0 — hoặc nhỏ hơn số test ta biết dự án có — thì "fail 0" là tín hiệu giả:
lệnh test hỏng, chưa phải mã đã đúng. Chỉ khi `# tests 4`, `# pass 4`, `# fail 0` cùng đúng
thì mới nhận được.

## 3. Tệp đã sửa

- `starter/todo-app/package.json`: `"test": "node --test test/*.spec.js"` → `"test": "node --test"`
  (để `npm test` dò và chạy đủ các tệp `test/*.test.js`).
- `starter/todo-app/src/render.js`: `overdue(tasks)` → `overdue(tasks, now)`
  (truyền `now` để không ném lỗi và đếm đúng số việc quá hạn).

Không sửa, không xóa, không thêm tệp nào trong `test/`; trong `src/` chỉ sửa `src/render.js`.
