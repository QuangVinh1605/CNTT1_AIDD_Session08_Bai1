# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Nam
- Lớp: AIDD-S08
- Agent báo (chép một câu từ `agent-session.txt`): "Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay."
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): Kết quả: 11/18 mục đạt.
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): Kết quả: 24/24 mục đạt.

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| `docs/specs/sort-tasks.md` dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu" và "xếp theo tên" | `sed -n 7p docs/specs/sort-tasks.md` cho thấy câu "Là người dùng app di động của nhóm..." |
| `docs/specs/sort-tasks.md` dòng 14 (không gửi `sort`) | Dữ liệu | Giữ | Giữ nguyên thứ tự gốc `#1` đến `#6` khi không truyền `sort`, khớp `GET /tasks` hiện tại | `node scripts/try-request.js GET /tasks` trả HTTP 200 với thứ tự `#1`–`#6` |
| `docs/specs/sort-tasks.md` dòng 15 (`npm run check`) | Mã | Giữ | Lệnh kiểm của nhóm trong `AGENTS.md` dòng 6 và `package.json`, đảm bảo không hỏng phần cũ | `npm run check` (khi đối chiếu `AGENTS.md` dòng 6) báo `Kiểm tên: 0 lỗi.` |
| `docs/specs/sort-tasks.md` dòng 11–12 (`sort=due_date`, `-due_date`) | Dữ liệu | Sửa | Thiếu việc `#4` (có `due_date: null`); bổ sung quy tắc xếp `null` xuống cuối (chờ chị Linh duyệt) | `cat data/tasks.json` dòng 24–29 cho thấy `"id": 4, "due_date": null` |
| `docs/specs/sort-tasks.md` dòng 13 (`sort=title`) | Dữ liệu | Sửa | Agent xếp `#4` ("Đặt phòng họp tầng 3") sau `#6` ("Viết..."); theo tiếng Việt `Đ` đứng sau `D`, trước `G` nên đúng là `#2, #1, #4, #3, #5, #6` | `grep -E '"id"|"title"' data/tasks.json` liệt kê `#1` Duyệt, `#2` Chuẩn, `#3` Gửi, `#4` Đặt, `#5` Sửa, `#6` Viết |
| `docs/specs/sort-tasks.md` dòng 10–15 (thiếu `-title`, `done=false&sort`, lỗi 400) | Đối chiếu | Sửa | Đối chiếu `agent-session.txt` dòng 9–10 và `src/routes/tasks.js` dòng 11: thiếu `-title`, kết hợp `done=false`, và trường hợp `sort` sai/rỗng/tham số lạ trả 400 `INVALID_QUERY` | `sed -n '9,12p' src/routes/tasks.js` trả `400, 'INVALID_QUERY'` khi `done` sai |
| `docs/plans/sort-tasks.md` dòng 31, 35 (Task 1 `compareByDue`) | Dữ liệu | Sửa | Gọi `localeCompare` trên `due_date: null` sẽ ném lỗi; lệnh `Run:` ở dòng 35 lọc bỏ `due_date` rỗng nên che mất lỗi | `sed -n '31,36p' docs/plans/sort-tasks.md` dùng `.filter(x => x.due_date)` |
| `docs/plans/sort-tasks.md` dòng 54, 59 (Task 2 ôm nhiều việc & kiểm mơ hồ) | Đối chiếu | Sửa | Tách bớt phần `title` sang Task 3; thay `Expected: ... chạy ổn là xong` bằng các lệnh `Run:` và `Expected:` từng ID việc và mã lỗi 400 | `sed -n '54,60p' docs/plans/sort-tasks.md` có dòng 59 ghi `chạy ổn là xong` |
| `docs/plans/sort-tasks.md` dòng 63–68 (Task 3 `Kiểm tra lại toàn bộ`) | Đối chiếu | Loại bỏ | Không có `Files`, `Run:`/`Expected:`, dùng câu mơ hồ "đảm bảo mọi thứ hoạt động đúng, không có lỗi gì"; thay bằng Task 3 (`title`, `done=false`, `docs/api.md`) và Task 4 (`test/tasks-sort.test.js`, `npm run check`) | `sed -n '63,68p' docs/plans/sort-tasks.md` chỉ có 2 bước mô tả chung chung |
