# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Nam
- Lớp: Nhóm chị Linh
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy (phần Lập plan ở Bài tập 4 thực hành bằng Codex CLI 0.177.4 qua lệnh `codex exec` 1 lượt trong hội thoại mới với sandbox `workspace-write`; thu minh chứng bằng luồng sự kiện `--json`, tệp tin nhắn cuối `-o` ngoài repo và `git status --short`)
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 16/12/2026

## 1. Nhật ký brainstorm

Phần này Nam đã ghi trong lúc hỏi đáp với agent (bản minh họa do người soạn viết, không phải phiên Antigravity ghi lại).

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đọc `AGENTS.md`, `src/routes/tasks.js`, `src/utils/`, `data/tasks.json`, `docs/api.md`; nêu `GET /tasks` đã lọc `done`, trả 400 `INVALID_QUERY`. Hỏi: "Hà và chị Linh cần tìm và lọc để làm gì trên app?" | Câu mở | "Hà: App sắp có màn hình Việc của nhóm với một ô tìm việc và mấy nút lọc." | Lời Hà |
| 2 | Đề xuất ô tìm chỉ trong tên việc, lọc theo người phụ trách, `done`, khoảng hạn, bật nhiều thì thỏa hết. Hỏi: "Khi so tên việc, 'dang nhap' có nên khớp 'đăng nhập' không? Mình đề xuất bỏ dấu, không phân biệt hoa thường." | Lựa chọn | "Hà: Người dùng gõ trên điện thoại nên hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ." | Lời Hà |
| 3 | Hỏi: "Ô tìm rỗng thì trả gì, và app gửi tham số server không biết thì sao? Mình đề xuất rỗng là không tìm, tham số lạ bỏ qua như hiện nay." | Lựa chọn | "Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm. Gửi tham số mà server không hiểu thì báo lỗi giúp mình." | Lời Hà |
| 4 | Ba cách làm: thêm tham số vào `GET /tasks` (đề xuất), endpoint mới `/tasks/search`, app tự lọc. Hỏi: "Bạn chọn cách nào?" | Cách làm | "Cách 1." | Đồng ý đề xuất |
| 5 | Trình bày phần 1: năm tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`, quy tắc tìm, phác kết quả `q=dang nhap` ra #1, #5. "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "Đúng rồi." | Đồng ý đề xuất |
| 6 | Trình bày phần 2: lỗi 400 khi giá trị sai, `assignee_id=9` trả `[]`, `due_from` sau `due_to` lỗi 400, lọc theo hạn vẫn giữ việc chưa có hạn. "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "Chị Linh: Việc chưa đặt hạn thì không tính là việc có hạn trong tuần. Thêm: assignee_id rỗng thì báo lỗi như done= hiện nay." | Lời chị Linh |
| 7 | Báo đã ghi `docs/specs/task-search-filter.md`, mời đọc và duyệt. | Khác | Chưa trả lời: đang duyệt spec (mục 3). | Mình quyết (duyệt trước khi trả lời) |

## 2. Quyết định đã chốt

- Ô tìm chỉ tìm trong tên việc, gõ một phần tên là ra (lời Hà, lời chị Linh).
- So tên không phân biệt hoa thường, dấu, khoảng trắng thừa ở đầu, cuối, giữa; đ gõ thành d vẫn khớp (lời Hà; "đ thành d" là đề xuất của agent mình đồng ý).
- Bộ lọc: người phụ trách, xong hay chưa (`done` có sẵn), khoảng hạn tính cả hai đầu; bật nhiều thì thỏa hết (lời Hà).
- Lọc theo hạn bỏ việc chưa đặt hạn (lời chị Linh).
- Ô tìm rỗng là không tìm; tham số lạ trả 400 `INVALID_QUERY` (lời Hà); tham số lọc khác mà rỗng trả 400 (mình quyết, như `done=` hiện nay).
- `assignee_id` không có trong nhóm trả `[]`; `due_from` sau `due_to` trả 400 (đề xuất của agent mình đồng ý).
- Thêm tham số vào `GET /tasks`, không thêm endpoint, phản hồi giữ dạng mảng việc (cách 1, đề xuất của agent; lời Hà về dạng phản hồi).
- Ngoài phạm vi: sắp xếp, chia trang, tìm theo tên người (lời chị Linh).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): Kết quả: 6/7 mục đạt (tiêu chí 7 không có các việc; đang có 6 loại trường hợp biên, thiếu khoảng trắng thừa)
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): tự sửa tay. Thêm tiêu chí khoảng trắng thừa (lời Hà); tiêu chí người phụ trách ghi đúng #1, #5 (đếm trên data/tasks.json); khoảng hạn bỏ việc #4 chưa có hạn (lời chị Linh); tham số lạ trả 400 INVALID_QUERY (lời Hà); sửa hai dòng tương ứng ở mục Cách tìm và lọc đã chốt
- `node check.mjs spec <tệp spec>` sau khi sửa: Kết quả: 7/7 mục đạt.

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: Lần đầu (bản Codex CLI 0.177.4 tạo sau 1 lượt gửi nguyên văn `starter/prompts/plan.txt`): Kết quả: 7/7 mục đạt (5 task, độ phủ 19/19 tiêu chí); sau khi duyệt và tự sửa tay, chạy lại `node ../check.mjs plan docs/plans/task-search-filter.md docs/specs/task-search-filter.md`: Kết quả: 7/7 mục đạt (6 task, độ phủ 19/19 tiêu chí).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Tự sửa tay 3 điểm máy không bắt hết: (1) Task 3 của agent kiểm `assignee_id` bằng `readMembers()`, thừa so với spec ("đây là lọc, không phải giao việc") và làm sai kết quả việc #6 (`assignee_id: 4`) khi test chạy với `MEMBERS` mặc định 3 người trong `test/test-helpers.js` -> đổi thành lọc trực tiếp `task.assignee_id === assigneeId`; (2) Task 2–4 dồn hết đọc/kiểm tham số và lọc vào `src/routes/tasks.js` (Task 4 ôm cả lọc khoảng hạn lẫn chặn tham số lạ) và đẻ 3 tệp test HTTP lẻ -> tách nhỏ thành Task 2 (`parseTaskQuery` trong `src/utils/task-filter.js`), Task 3 (`filterTasks`), Task 4 (nối vào `handleListTasks`), Task 5 (gom 1 tệp test tích hợp `test/tasks-search-filter.test.js`); (3) Dòng `Run:` ở Task 1–5 của agent chỉ chạy `node --test` hoặc thiếu kiểm `docs/api.md` và `scripts/try-request.js` nên `Expected:` khó so khớp trực tiếp trên stdout -> bổ sung lệnh `node -e` và `try-request.js` thực chạy đủ TC 1–19 in mảng JSON cụ thể để đối chiếu ngay, kèm bước cuối "Dừng để Nam đọc diff (không commit)" ở cuối mỗi task (Task 1–6) đúng `AGENTS.md`.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 7 | 0 | Không |
| Plan | 1 | 0 | Không |
