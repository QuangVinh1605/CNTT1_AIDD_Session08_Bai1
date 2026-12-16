# Plan tự viết: Tìm kiếm và lọc GET /tasks

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Chuẩn hóa chuỗi tìm kiếm và hàm kiểm tra query trong input.js

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` có sẵn trong `src/utils/input.js`; `isValidDate` trong `src/utils/date.js`.
- Produces: `normalizeQueryText(text)` và `validateTaskQuery(query)` trả về `{ filters }` hoặc `{ errorCode, message }`.

- [ ] **Step 1: Viết `normalizeQueryText(text)` để bỏ dấu NFD, chuyển `đ`/`Đ` thành `d`, lowercase, gộp khoảng trắng và trim.**
- [ ] **Step 2: Viết `validateTaskQuery(query)` kiểm tra khóa hợp lệ (`q`, `done`, `assignee_id`, `due_from`, `due_to`), bỏ qua giá trị rỗng, kiểm tra `due_from <= due_to`.**

Run: `npm run check`
Expected: mã thoát 0, `Kiểm tên: 0 lỗi.` và toàn bộ test hiện có pass.

### Task 2: Xử lý lọc và tìm kiếm trong handleListTasks và cập nhật docs/api.md

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `normalizeQueryText`, `validateTaskQuery` từ Task 1 (`src/utils/input.js`).
- Produces: `handleListTasks` lọc theo `q`, `done`, `assignee_id`, `due_from`, `due_to` và dòng `GET /tasks` trong `docs/api.md` liệt kê đủ 5 tham số.

- [ ] **Step 1: Gọi `validateTaskQuery(query)` trong `handleListTasks`, trả 400 `INVALID_QUERY` nếu có lỗi; lọc tuần tự theo từng tham số đang bật.**
- [ ] **Step 2: Cập nhật bảng API `GET /tasks` trong `docs/api.md`.**

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, trả về 2 việc `#1`, `#5`.

Run: `node scripts/try-request.js GET "/tasks?q=ANDROID"`
Expected: HTTP 200, trả về 1 việc `#5`.

Run: `node scripts/try-request.js GET "/tasks?q=  bao   cao  "`
Expected: HTTP 200, trả về 1 việc `#3`.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, trả về đủ 6 việc `#1`, `#2`, `#3`, `#4`, `#5`, `#6`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, trả về 2 việc `#2`, `#3`.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&assignee_id=3&done=false"`
Expected: HTTP 200, trả về 1 việc `#5`.

Run: `node scripts/try-request.js GET "/tasks?q=khongtontai"`
Expected: HTTP 200, mảng rỗng `[]`.

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-15&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

### Task 3: Viết bộ test tự động cho tìm kiếm và lọc

**Files:**
- Create: `test/search-filter.test.js`

**Interfaces:**
- Consumes: `handleListTasks` hoàn chỉnh từ Task 2; `startApp` từ `test/test-helpers.js`.
- Produces: `test/search-filter.test.js` kiểm tra toàn bộ các trường hợp biên và lỗi 400 `INVALID_QUERY`.

- [ ] **Step 1: Viết các test case dùng `startApp` trong `test/search-filter.test.js`.**
- [ ] **Step 2: Chạy kiểm tra tên và test.**

Run: `npm run check`
Expected: mã thoát 0, `Kiểm tên: 0 lỗi.` và toàn bộ test (cũ và mới) pass.
