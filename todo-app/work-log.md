# Nhật ký làm việc cùng agent (S01-S2)

## 1. Trước khi giao

- **Việc đã chọn:** Thêm hàm `searchByTitle(tasks, keyword)` vào `src/filters.js` để tìm việc theo từ khóa trong tên (`title`).
- **Định nghĩa:** `searchByTitle(tasks, keyword)` trả về mảng mới các việc có `title` chứa `keyword` (không phân biệt hoa/thường, bỏ khoảng trắng thừa hai đầu `keyword`), giữ nguyên thứ tự trong `tasks` và không làm thay đổi `tasks`; nếu `keyword` không phải chuỗi hoặc rỗng sau khi `trim()` thì trả về `[]`.
- **Tiêu chí "xong":**
  1. Hàm `searchByTitle` được xuất từ `src/filters.js` đúng quy ước mã (CommonJS, `const`/`let`, `===`, thụt lề 2 khoảng trắng).
  2. Không sửa 3 tệp test cũ (`test/filters.test.js`, `test/render.test.js`, `test/tasks.test.js`).
  3. `npm test` đạt `4/4` (`tests 4, pass 4, fail 0`) trước và sau khi sửa; kiểm tra nhanh bằng `node -e` cho đúng kết quả với chữ hoa/thường, khoảng trắng, chuỗi rỗng, `null` và không đổi `tasks`.
- **Chuẩn bị Git & workspace:**
  - Chạy `npm test` trên bản gốc: `tests 4, pass 4, fail 0`.
  - Khởi tạo repo trong `todo-app` và commit sạch trước khi giao: `7466e5f Initial commit: todo-app baseline`.
  - Mở đúng thư mục làm việc và xác nhận tin cậy đúng thư mục trước khi giao việc.

---

## 2. Kế hoạch, Diff, Lệnh (theo ba điểm dừng)

| Điểm dừng | Đọc thấy | Quyết định |
|---|---|---|
| Kế hoạch | Đã chốt phạm vi chỉ sửa `src/filters.js`, thêm `searchByTitle(tasks, keyword)` và xuất qua `module.exports`; không đụng `todayLocal`, `overdue`, không sửa 3 tệp test cũ. | **Đồng ý** cho thực hiện đúng phạm vi đã duyệt. |
| Diff | Chạy `git status --short` chỉ thấy ` M src/filters.js`. Chạy `git diff` thấy thêm đúng hàm `searchByTitle(tasks, keyword)` (+11/-1 dòng) và cập nhật `module.exports = { todayLocal, overdue, searchByTitle };`, không có thay đổi ngoài phạm vi hay trong `test/`. | **Đồng ý** giữ thay đổi này. |
| Lệnh | Chạy `npm test` (`node --test`): `tests 4, pass 4, fail 0` (exit 0). Chạy `node -e` kiểm chứng `searchByTitle` với `'BÁO CÁO'` -> `T1`, `'  nhóm  '` -> `T2`, `'   '` -> `0`, `null` -> `0`, `tasks.length` -> `3`. | **Đồng ý**; `# tests 4, # fail 0` (trước: `4/4`, sau: `4/4`). |

---

## 3. Sau khi duyệt

- **Số test trước và sau:** Trước khi sửa: `tests 4, pass 4, fail 0`. Sau khi sửa: `tests 4, pass 4, fail 0` (3 tệp test cũ giữ nguyên hoàn toàn).
- **Kiểm tra thủ công `searchByTitle`:** Đạt mọi trường hợp biên (hoa/thường, khoảng trắng thừa, chuỗi rỗng, `null`, giữ nguyên `tasks`).
- **Commit sau khi duyệt:** Tiến hành `git add src/filters.js work-log.md` và `git commit` để hoàn tất repo nộp bài (bao gồm `.git`).
