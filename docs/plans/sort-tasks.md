# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`) để app xếp danh sách việc.

**Architecture:** Thêm `src/utils/sort.js` chứa các hàm so sánh xử lý `due_date: null` và tiếng Việt; `handleListTasks` đọc và kiểm tra `sort`, lọc `done` trước rồi xếp danh sách.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã `INVALID_QUERY`.
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Viết hàm so sánh theo hạn (có xử lý null) và theo tên tiếng Việt

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Produces: `compareByDue(a, b, desc)`, `compareByTitle(a, b, desc)`, `parseSort(value)` (trả về `{ field, desc }` hoặc `null` nếu `sort` không hợp lệ).

- [ ] **Step 1: Viết `src/utils/sort.js`**
  Xử lý `due_date === null` luôn đứng cuối bất kể `desc`; so sánh chuỗi `YYYY-MM-DD` khi cả hai đều khác `null`. Với `title`, dùng `a.title.localeCompare(b.title, 'vi')`. `parseSort` chỉ nhận `due_date`, `-due_date`, `title`, `-title`.

Run: `node -e "const { compareByDue, compareByTitle } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log([...t].sort((a,b)=>compareByDue(a,b,false)).map(x=>x.id).join(',')); console.log([...t].sort((a,b)=>compareByTitle(a,b,false)).map(x=>x.id).join(','))"`
Expected: dòng 1 in `1,2,5,3,6,4`, dòng 2 in `2,1,4,3,5,6`.

### Task 2: Tích hợp kiểm tra query và sắp xếp theo hạn vào GET /tasks

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `compareByDue`, `parseSort` từ Task 1 (`src/utils/sort.js`).
- Produces: `handleListTasks` hỗ trợ `sort=due_date`, `sort=-due_date` và trả HTTP 400 `INVALID_QUERY` khi `sort` sai/rỗng hoặc có tham số lạ.

- [ ] **Step 1: Cập nhật `handleListTasks` trong `src/routes/tasks.js`**
  Kiểm tra chỉ cho phép các tham số `done`, `sort`; nếu có tham số lạ hoặc `parseSort` trả `null` thì gọi `sendError(res, 400, 'INVALID_QUERY', ...)`. Sao chép mảng trước khi `.sort()` theo `compareByDue`.

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200, trả về 6 việc theo thứ tự `#1`, `#2`, `#5`, `#3`, `#6`, `#4`.

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200, trả về 6 việc theo thứ tự `#6`, `#3`, `#5`, `#2`, `#1`, `#4`.

Run: `node scripts/try-request.js GET "/tasks?sort=priority"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?sort="`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?order=asc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

### Task 3: Bổ sung sắp xếp theo tên, kết hợp done=false và cập nhật docs/api.md

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `compareByTitle` từ Task 1; `handleListTasks` đã kiểm tra `sort` từ Task 2.
- Produces: `handleListTasks` hỗ trợ `sort=title`, `sort=-title`, kết hợp với `done=false`; dòng `GET /tasks` trong `docs/api.md` ghi rõ tham số `sort`.

- [ ] **Step 1: Bổ sung nhánh `title` / `-title` trong `handleListTasks` (`src/routes/tasks.js`)**
  Dùng `compareByTitle` sau bước lọc `done`.
- [ ] **Step 2: Cập nhật bảng `GET /tasks` trong `docs/api.md`**
  Ghi thêm mô tả `?sort=due_date|-due_date|title|-title`.

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200, trả về 6 việc theo thứ tự `#2`, `#1`, `#4`, `#3`, `#5`, `#6`.

Run: `node scripts/try-request.js GET "/tasks?sort=-title"`
Expected: HTTP 200, trả về 6 việc theo thứ tự `#6`, `#5`, `#3`, `#4`, `#1`, `#2`.

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`
Expected: HTTP 200, trả về 5 việc theo thứ tự `#2`, `#5`, `#3`, `#6`, `#4`.

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, trả về 6 việc theo thứ tự gốc `#1`, `#2`, `#3`, `#4`, `#5`, `#6`.

### Task 4: Viết test tích hợp và chạy kiểm tra hồi quy

**Files:**
- Create: `test/tasks-sort.test.js`

**Interfaces:**
- Consumes: `handleListTasks` hoàn chỉnh từ Task 3; `startApp` từ `test/test-helpers.js`.
- Produces: bộ test tích hợp trong `test/tasks-sort.test.js` kiểm tra tất cả tiêu chí spec `docs/specs/sort-tasks.md`.

- [ ] **Step 1: Tạo `test/tasks-sort.test.js` và chạy `npm run check`**

Run: `npm run check`
Expected: mã thoát 0, `Kiểm tên: 0 lỗi.` và toàn bộ test (cũ và mới) pass.
