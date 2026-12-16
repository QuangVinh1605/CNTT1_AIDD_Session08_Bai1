# Spec: Tìm kiếm và lọc danh sách việc trên GET /tasks

Ngày: 2026-12-16 · Người viết: Agent · Người duyệt: Nam · Trạng thái: Đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là Hà (lập trình viên app di động), mình muốn tìm kiếm theo tên việc và lọc danh sách việc theo người phụ trách, trạng thái hoàn thành, và khoảng hạn trên `GET /tasks`, để màn hình "Việc của nhóm" hiển thị đúng các việc chị Linh và thành viên cần xem.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về (hoặc mã lỗi).
1. Tìm kiếm theo tên việc không dấu (trường hợp biên gõ không dấu): `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, trả về 2 việc: `#1`, `#5`.
2. Tìm kiếm không phân biệt chữ hoa/thường (trường hợp biên chữ hoa/thường): `node scripts/try-request.js GET "/tasks?q=ANDROID"` → HTTP 200, trả về 1 việc: `#5`.
3. Tìm kiếm bỏ qua khoảng trắng thừa ở đầu, cuối và giữa các từ (trường hợp biên khoảng trắng thừa): `node scripts/try-request.js GET "/tasks?q=  bao   cao  "` → HTTP 200, trả về 1 việc: `#3`.
4. Tìm kiếm với chữ `đ` được chuẩn hóa thành `d`: `node scripts/try-request.js GET "/tasks?q=dat phong"` → HTTP 200, trả về 1 việc: `#4`.
5. Tham số tìm kiếm rỗng trả về toàn bộ danh sách (trường hợp biên tham số rỗng): `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, trả về đủ 6 việc: `#1`, `#2`, `#3`, `#4`, `#5`, `#6`.
6. Lọc theo người phụ trách (`assignee_id`): `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, trả về 2 việc: `#2`, `#3`.
7. Lọc theo khoảng hạn `due_from` và `due_to` (tính cả hai đầu mút, loại bỏ việc có `due_date: null`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-08&due_to=2026-12-14"` → HTTP 200, trả về 4 việc: `#1`, `#2`, `#3`, `#5`.
8. Lọc chỉ với `due_from`: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, trả về 2 việc: `#3`, `#6`.
9. Lọc chỉ với `due_to`: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` → HTTP 200, trả về 2 việc: `#1`, `#2`.
10. Kết hợp nhiều bộ lọc cùng lúc theo điều kiện AND (trường hợp biên kết hợp nhiều bộ lọc): `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, trả về 2 việc: `#2`, `#3`.
11. Kết hợp bộ lọc `q`, `assignee_id` và `done`: `node scripts/try-request.js GET "/tasks?q=dang nhap&assignee_id=3&done=false"` → HTTP 200, trả về 1 việc: `#5`.
12. Không có việc nào khớp bộ lọc (trường hợp biên không có kết quả): `node scripts/try-request.js GET "/tasks?q=khongtontai"` → HTTP 200, mảng rỗng `[]`.
13. Tham số lạ không hỗ trợ báo lỗi 400 (trường hợp biên tham số lạ): `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 400, mã lỗi `INVALID_QUERY`.
14. Đầu vào sai cho `assignee_id` báo lỗi 400: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY`.
15. Đầu vào sai cho khoảng hạn (`due_from > due_to` hoặc ngày không hợp lệ) báo lỗi 400: `node scripts/try-request.js GET "/tasks?due_from=2026-12-15&due_to=2026-12-10"` → HTTP 400, mã lỗi `INVALID_QUERY`.
16. Đầu vào sai cho `done` giữ nguyên báo lỗi 400: `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã lỗi `INVALID_QUERY`.
17. Giữ phần cũ chạy đúng (kiểm tên và toàn bộ test hiện có): `npm run check` → mã thoát 0, 0 lỗi và toàn bộ test hiện có qua hết (`pass`).

## Ngoài phạm vi
- Tìm kiếm `q` theo tên người phụ trách (chỉ tìm trong `title` của việc).
- Sắp xếp kết quả (`sort`) hoặc chia trang (`page`, `limit`).
- Tìm kiếm gần đúng (sai chính tả) hoặc biểu thức chính quy.
- Thay đổi cấu trúc JSON của từng việc trả về từ `GET /tasks` hoặc thêm endpoint mới.
