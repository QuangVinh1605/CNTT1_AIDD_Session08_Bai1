**Spec:** `docs/specs/task-search-filter.md`

# Plan: Triển khai tìm kiếm và lọc cho GET /tasks

### Task 1: Thêm hàm chuẩn hóa chuỗi tìm kiếm và kiểm tra tham số lọc

**Files:**
- Modify: `src/utils/input.js`
- Create: `test/search-filter-utils.test.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` trong `src/utils/input.js`; `isValidDate` trong `src/utils/date.js`.
- Produces: `normalizeSearchText(text)` (chuẩn hóa NFD, bỏ dấu, chuyển `đ`/`Đ` thành `d`, lowercase, gộp khoảng trắng thừa và cắt đầu/cuối) và `parseTaskFilters(query)` (kiểm tra danh sách tham số hợp lệ `q`, `done`, `assignee_id`, `due_from`, `due_to`, bỏ qua tham số rỗng, trả về `{ filters }` hoặc `{ error }` với mã `INVALID_QUERY`).

- [ ] **Step 1:** Trong `src/utils/input.js`, thêm `normalizeSearchText(text)` và `parseTaskFilters(query)` (kiểm tra khóa lạ, chuẩn hóa `q`, gọi `parseFlag` cho `done`, `parseId` cho `assignee_id`, `isValidDate` cho `due_from`/`due_to` và kiểm tra `due_from <= due_to`).
- [ ] **Step 2:** Tạo `test/search-filter-utils.test.js` kiểm thử đơn vị cho `normalizeSearchText` (hoa/thường, không dấu, chữ `đ`, khoảng trắng thừa) và `parseTaskFilters` (tham số rỗng, tham số lạ, sai định dạng, `due_from > due_to`).

Run: `node --test test/search-filter-utils.test.js`
Expected: mã thoát 0, toàn bộ test đơn vị trong `test/search-filter-utils.test.js` pass.

### Task 2: Tích hợp tìm kiếm theo tên và lọc theo người phụ trách trong handleListTasks

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `normalizeSearchText`, `parseTaskFilters` từ Task 1 (`src/utils/input.js`).
- Produces: `handleListTasks(req, res, params, query)` xử lý `q`, `done`, `assignee_id`, trả HTTP 400 `INVALID_QUERY` khi tham số lạ hoặc sai giá trị.

- [ ] **Step 1:** Trong `handleListTasks` (`src/routes/tasks.js`), gọi `parseTaskFilters(query)`; nếu có `error` thì gọi `sendError(res, 400, 'INVALID_QUERY', error)`.
- [ ] **Step 2:** Áp dụng lọc theo `q` (kiểm tra `normalizeSearchText(t.title).includes(filters.q)`), `done` (`t.done === filters.done`), và `assignee_id` (`t.assignee_id === filters.assignee_id`), giữ nguyên thứ tự gốc của mảng.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, trả về 2 việc `#1`, `#5`.

Run: `node scripts/try-request.js GET "/tasks?q=ANDROID"`
Expected: HTTP 200, trả về 1 việc `#5`.

Run: `node scripts/try-request.js GET "/tasks?q=  bao   cao  "`
Expected: HTTP 200, trả về 1 việc `#3`.

Run: `node scripts/try-request.js GET "/tasks?q=dat phong"`
Expected: HTTP 200, trả về 1 việc `#4`.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, trả về đủ 6 việc `#1`, `#2`, `#3`, `#4`, `#5`, `#6`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`
Expected: HTTP 200, trả về 2 việc `#2`, `#3`.

Run: `node scripts/try-request.js GET "/tasks?q=khongtontai"`
Expected: HTTP 200, mảng rỗng `[]`.

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

### Task 3: Bổ sung lọc theo khoảng hạn và cập nhật tài liệu API

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `parseTaskFilters` từ Task 1; `handleListTasks` đã có `q`, `done`, `assignee_id` từ Task 2.
- Produces: `handleListTasks` lọc thêm `due_from` và `due_to` (loại `due_date === null`, so sánh `due_from <= t.due_date <= due_to`) và dòng `GET /tasks` trong `docs/api.md` ghi đủ 5 tham số query.

- [ ] **Step 1:** Trong `handleListTasks` (`src/routes/tasks.js`), khi có `filters.due_from` hoặc `filters.due_to`, loại các việc có `t.due_date === null` và giữ các việc thỏa `t.due_date >= filters.due_from` và `t.due_date <= filters.due_to` theo điều kiện AND cùng các bộ lọc khác.
- [ ] **Step 2:** Cập nhật dòng `GET /tasks` trong `docs/api.md` để liệt kê rõ `q`, `done`, `assignee_id`, `due_from`, `due_to`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-08&due_to=2026-12-14"`
Expected: HTTP 200, trả về 4 việc `#1`, `#2`, `#3`, `#5`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`
Expected: HTTP 200, trả về 2 việc `#3`, `#6`.

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"`
Expected: HTTP 200, trả về 2 việc `#1`, `#2`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, trả về 2 việc `#2`, `#3`.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&assignee_id=3&done=false"`
Expected: HTTP 200, trả về 1 việc `#5`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-15&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

### Task 4: Viết test tích hợp HTTP và chạy kiểm tra hồi quy

**Files:**
- Create: `test/tasks-search-filter.test.js`

**Interfaces:**
- Consumes: `handleListTasks` hoàn chỉnh từ Task 3; `startApp` từ `test/test-helpers.js`.
- Produces: bộ test tích hợp trong `test/tasks-search-filter.test.js` bao phủ tìm kiếm, lọc đơn lẻ, kết hợp nhiều bộ lọc, trường hợp biên và lỗi 400 `INVALID_QUERY`.

- [ ] **Step 1:** Tạo `test/tasks-search-filter.test.js` dùng `startApp` để kiểm thử các trường hợp hợp lệ (200) và không hợp lệ (400 `INVALID_QUERY`) theo spec `docs/specs/task-search-filter.md`.
- [ ] **Step 2:** Chạy lệnh kiểm tra tên và toàn bộ test của nhóm.

Run: `npm run check`
Expected: mã thoát 0, 0 lỗi kiểm tên và toàn bộ test (cũ và mới) pass.
