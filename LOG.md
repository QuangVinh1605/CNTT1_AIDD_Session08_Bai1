# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Nam
- Lớp: AIDD-S08
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 2026-12-16

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Ô tìm kiếm cần tìm trong những trường nào (chỉ `title` hay cả tên người phụ trách), và cần hỗ trợ gõ không dấu, chữ hoa/thường, khoảng trắng thừa không? | Câu mở | Hà: "Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu (\"dang nhap\"), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ." Chị Linh: "Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau." | Lời Hà, Lời chị Linh |
| 2 | Cần lọc theo những tiêu chí nào, và khi bật nhiều bộ lọc cùng lúc thì kết hợp theo AND hay OR? | Câu mở | Hà: "Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn \"từ ngày ... đến ngày ...\". Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật." | Lời Hà |
| 3 | Với bộ lọc theo hạn, việc chưa có `due_date` (`null`) xử lý thế nào, và khoảng ngày có tính cả hai đầu mút không? | Lựa chọn | Chị Linh: "Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. Việc chưa đặt hạn thì không tính là việc có hạn trong tuần." Khoảng ngày tính cả hai đầu mút (`due_from <= due_date <= due_to`). | Lời chị Linh, Mình quyết (bao gồm hai đầu mút để lọc đúng cả tuần từ thứ Hai đến Chủ nhật) |
| 4 | Tên các tham số query nên đặt là gì? Đề xuất: `q` (tìm tên), `assignee_id` (người phụ trách), `done` (giữ nguyên), `due_from` và `due_to` (khoảng hạn `YYYY-MM-DD`). | Lựa chọn | Hà: "App sắp có màn hình \"Việc của nhóm\" với một ô tìm việc và mấy nút lọc. Mình chỉ gọi API theo bảng trong `docs/api.md`, tên tham số các bạn đặt, nhớ ghi vào bảng đó." Đồng ý dùng `q`, `assignee_id`, `done`, `due_from`, `due_to`. | Đồng ý đề xuất (khớp snake_case của `docs/api.md`) |
| 5 | Khi người dùng gửi tham số rỗng (như `q=`), không có kết quả, hoặc gửi tham số sai/tham số lạ thì API trả về gì? | Lựa chọn | Hà: "Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm." Hà: "Không tìm thấy gì thì trả mảng rỗng, app tự hiện chữ \"Không tìm thấy việc nào\"." Hà: "App rẽ nhánh theo mã lỗi như bây giờ (`done=maybe` đang trả 400 `INVALID_QUERY`). Hôm trước mình gõ nhầm tên tham số, server lờ đi, trả đủ cả danh sách, mình tưởng đã lọc. Gửi tham số mà server không hiểu thì báo lỗi giúp mình." | Lời Hà |
| 6 | Định dạng phản hồi và thứ tự sắp xếp khi tìm/lọc có giữ nguyên như `GET /tasks` hiện tại không, và khi `due_from > due_to` hay `assignee_id` không phải số dương thì trả mã lỗi nào? | Cách làm | Hà: "Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay (mảng việc, mỗi việc đủ các trường), app đang đọc đúng dạng đó." Chị Linh: "Lần này chưa cần sắp xếp hay chia trang. Thứ tự cứ như danh sách hiện nay." Với đầu vào sai (`assignee_id` không phải số nguyên dương, `due_from`/`due_to` sai ngày, `due_from > due_to`) trả 400 `INVALID_QUERY`. | Lời Hà, Lời chị Linh, Mình quyết (thống nhất dùng 400 `INVALID_QUERY` cho mọi query sai) |
| 7 | Trình bày lại thiết kế tổng thể cho `GET /tasks`: hỗ trợ 5 tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` kết hợp AND; tham số rỗng bỏ qua; tham số lạ hoặc sai định dạng trả 400 `INVALID_QUERY`. Điều gì sai hoặc còn thiếu? | Trình bày lại | Không có gì sai hoặc thiếu, đồng ý ghi spec vào `docs/specs/task-search-filter.md`. | Đồng ý đề xuất |
| 8 | Đã ghi spec vào `docs/specs/task-search-filter.md` và dừng lại chờ duyệt. | Khác | Đã nhận tệp spec để tự kiểm tra và duyệt. | Mình quyết (dừng ở chặng spec để duyệt trước khi lập plan) |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Tên tham số query cho `GET /tasks`: `q` (tìm theo tên việc), `done` (giữ nguyên `true`/`false`), `assignee_id` (số nguyên dương), `due_from` và `due_to` (ngày `YYYY-MM-DD`). (Đề xuất của agent mình đồng ý, khớp snake_case trong `docs/api.md`)
- Tìm kiếm `q` chỉ tìm trong `title` (không tìm theo tên người phụ trách), khớp một phần chuỗi sau khi bỏ dấu tiếng Việt (gồm `đ`/`Đ` thành `d`), đưa về chữ thường, cắt khoảng trắng đầu/cuối và gộp nhiều khoảng trắng thành một. (Lời chị Linh, Lời Hà)
- Các bộ lọc `q`, `done`, `assignee_id`, `due_from`, `due_to` kết hợp theo điều kiện AND (kết quả phải thỏa tất cả tham số đang bật). (Lời Hà)
- Lọc theo hạn tính cả hai đầu mút (`due_from <= due_date <= due_to`); việc có `due_date: null` bị loại khi có `due_from` hoặc `due_to`. (Lời chị Linh, Mình quyết)
- Tham số có giá trị rỗng (ví dụ `q=` hoặc chỉ toàn khoảng trắng) được bỏ qua như chưa truyền; không tìm thấy việc nào thì trả HTTP 200 cùng mảng rỗng `[]`. (Lời Hà)
- Mọi tham số lạ không nằm trong `{q, done, assignee_id, due_from, due_to}` hoặc giá trị sai (`done` khác `true`/`false`, `assignee_id` không phải số nguyên dương, `due_from`/`due_to` không phải ngày hợp lệ `YYYY-MM-DD`, hoặc `due_from > due_to`) đều trả HTTP 400 với mã lỗi `INVALID_QUERY`. (Lời Hà, Mình quyết)
- Phản hồi giữ nguyên dạng mảng object như `GET /tasks` hiện tại, giữ nguyên thứ tự gốc, chưa sắp xếp và chưa phân trang. (Lời Hà, Lời chị Linh)

## 3. Duyệt spec

- Tên tệp spec: docs/specs/task-search-filter.md
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): 7/7 mục đạt (17 tiêu chí chấp nhận, đủ 7/7 loại trường hợp biên)
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Không cần sửa; đã đối chiếu khớp từng ID việc (#1–#6) với `data/tasks.json`, kiểm tra đủ 7 trường hợp biên, đầu vào sai 400 `INVALID_QUERY` và `npm run check`.
- `node check.mjs spec <tệp spec>` sau khi sửa: 7/7 mục đạt

## 4. Lập plan

- Tên tệp plan: docs/plans/task-search-filter.md
- `node check.mjs plan <tệp plan>`: 7/7 mục đạt (4 task, phủ 16/16 tiêu chí query của spec)
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Đã tách thành 4 task nhỏ độc lập (hàm tiện ích, lọc q/done/assignee_id, lọc khoảng hạn + docs/api.md, test tích hợp + hồi quy), mỗi task đều có Run và Expected cụ thể, không có task nào ôm trọn cả tính năng.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 8 | 0 | Không |
| Plan | 1 | 0 | Không |
