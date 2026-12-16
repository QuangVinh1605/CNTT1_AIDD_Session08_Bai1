# So sánh plan tự viết và plan của agent

Mức AI: AI-0 (tự viết, không nhờ AI). Phần Nâng cao.

Lấy số bằng lệnh `node check.mjs compare-plans <repo>` (đứng ở thư mục chứa `check.mjs`), chép đúng số vào bảng.

## 1. Bảng số liệu

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 3 | 4 |
| Task có lệnh kiểm và kết quả mong đợi | 3 | 4 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 13/16 | 16/16 |
| Số dòng của plan | 76 | 107 |

## 2. Từng điểm khác nhau

Mỗi điểm khác một dòng (ít nhất 2 dòng): plan nào tốt hơn ở điểm đó, dẫn tên task cụ thể.

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Chia nhỏ phạm vi cài đặt `handleListTasks` (1 task gộp vs 2 task tách riêng) | Task 2 (tự viết) vs Task 2 & Task 3 (agent) | Plan của agent tốt hơn vì tách phần `q`/`done`/`assignee_id` (Task 2) khỏi phần `due_from`/`due_to` và `docs/api.md` (Task 3), giúp đọc diff và kiểm chứng từng phần gọn hơn. |
| Độ phủ tiêu chí spec bằng lệnh kiểm (13/16 vs 16/16) | Task 2 (tự viết) vs Task 2 & Task 3 (agent) | Plan của agent phủ đủ 16/16 tiêu chí query (thêm các lệnh kiểm `q=dat phong`, `assignee_id=2` đơn lẻ, `due_from`, `due_to` riêng lẻ), trong khi plan tự viết bỏ sót 3 tiêu chí đơn lẻ đó. |
| Độ dài và tính súc tích (76 dòng vs 107 dòng) | Task 1–3 (tự viết) vs Task 1–4 (agent) | Plan tự viết ngắn gọn hơn (76 dòng), đủ 3/3 task có lệnh kiểm cụ thể và 0 câu mơ hồ, phù hợp để đọc nhanh tổng quan trước khi code. |

## 3. Kết luận

- Plan tự viết gồm 3 task với 76 dòng, trong khi plan của agent chia thành 4 task với 107 dòng.
- Cả hai plan đều đạt 0 task kiểm mơ hồ và 0 tham chiếu sai thứ tự (3/3 task tự viết và 4/4 task của agent đều có `Run:` và `Expected:` cụ thể).
- Plan của agent có độ phủ tiêu chí tốt hơn (16/16 tiêu chí của spec) so với plan tự viết (13/16 tiêu chí).
- Lần sau tự viết plan, mình sẽ đối chiếu từng tiêu chí một trong spec để đảm bảo phủ đủ 16/16 tiêu chí và tách phần lọc khoảng ngày thành task riêng thay vì gộp chung một task.
