docs/specs/task-search-filter.md

# Kế hoạch triển khai: tìm kiếm và lọc danh sách việc (`GET /tasks`)

**Spec:** `docs/specs/task-search-filter.md`

**Ràng buộc triển khai (theo `AGENTS.md`):**
- Chạy các lệnh kiểm từ thư mục gốc repo trong Git Bash.
- Chỉ tạo hoặc sửa đúng các tệp nêu ở mục **Files:** của từng task; tên tệp mới trong `src/` viết thường, nối bằng gạch ngang (`kebab-case`) để đạt `scripts/check-names.js`.
- Tận dụng các hàm đã có trong `src/utils/` (`cleanTitle`, `parseId`, `parseFlag`, `isValidDate`, `sendJson`, `sendError`); lỗi truy vấn trả HTTP 400 với mã có sẵn `INVALID_QUERY`.
- Không sửa `data/`, `scripts/`, `tools/task-board/`, `package.json`, hay các tệp test có sẵn (`test/tasks.test.js`, `test/reports.test.js`); không cài gói npm; không chạy `npm start`; không tự lưu lịch sử git.

---

### Task 1: Chuẩn hóa chuỗi tiếng Việt để so khớp tên việc

**Files:**
- Create: `src/utils/task-search.js`
- Create: `test/task-search.test.js`

**Interfaces:**
- Consumes: `cleanTitle` có sẵn trong `src/utils/input.js` (không phụ thuộc task nào đứng trước).
- Produces: `normalizeSearchText(text) -> string` cắt và gộp khoảng trắng thừa, đổi về chữ thường, bỏ dấu tiếng Việt, đổi `đ`/`Đ` thành `d`; đầu vào rỗng, toàn khoảng trắng hoặc không phải chuỗi trả `""`.

- [ ] **Step 1: Viết `normalizeSearchText(text)` trong `src/utils/task-search.js`**
  Gọi `cleanTitle(text)` từ `src/utils/input.js`; nếu trả về `null` thì trả `""`. Với chuỗi hợp lệ, gọi `.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g, '').replace(/đ/g, 'd')`. Xuất `{ normalizeSearchText }`.
- [ ] **Step 2: Viết unit test trong `test/task-search.test.js`**
  Dùng `node:test` và `node:assert/strict` kiểm tra chữ hoa/thường, dấu tiếng Việt ở cả dạng dựng sẵn (NFC) và tổ hợp (NFD), chữ `Đ`/`đ`, khoảng trắng thừa ở đầu/cuối/giữa, chuỗi rỗng và giá trị không phải chuỗi (`null`, `undefined`, số).
- [ ] **Step 3: Kiểm tra bằng lệnh**

Run: `node --test test/task-search.test.js && node -e "const { normalizeSearchText } = require('./src/utils/task-search'); console.log(JSON.stringify([normalizeSearchText('  ĐĂNG   Nhập '), normalizeSearchText('Đặt phòng họp'), normalizeSearchText('   '), normalizeSearchText(null)]))"`
Expected: `test/task-search.test.js` qua hết (`# fail 0`) và dòng cuối in đúng `["dang nhap","dat phong hop","",""]`.

- [ ] **Step 4: Dừng để Nam đọc diff (không commit)**
  Xem `git status --short` xác nhận chỉ tạo đúng hai tệp ở mục **Files:**, không chạm tệp khác, rồi dừng lại để Nam đọc diff (không commit).

---

### Task 2: Đọc và kiểm hợp lệ tham số truy vấn của GET /tasks

**Files:**
- Create: `src/utils/task-filter.js`
- Create: `test/task-filter.test.js`

**Interfaces:**
- Consumes: `normalizeSearchText` từ Task 1; `parseId`, `parseFlag` từ `src/utils/input.js`; `isValidDate` từ `src/utils/date.js`.
- Produces: `parseTaskQuery(query: URLSearchParams) -> { filter: { q: string, done?: boolean, assigneeId?: number, dueFrom?: string, dueTo?: string } } | { error: string }`.

- [ ] **Step 1: Viết `parseTaskQuery(query)` trong `src/utils/task-filter.js`**
  - Duyệt `query.keys()`; chỉ chấp nhận 5 tên tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`. Gặp tham số lạ (như `assignee=3`, TC 18) trả ngay `{ error: 'Tham số truy vấn không được hỗ trợ.' }`.
  - Với `q`: nếu có mặt thì chuẩn hóa bằng `normalizeSearchText(query.get('q'))` (`q=` hoặc toàn khoảng trắng cho `q: ''`, coi như không lọc tên — TC 6); nếu vắng mặt cũng đặt `q: ''`.
  - Với `done` (khi `query.has('done')`): dùng `parseFlag(query.get('done'))`; nếu `undefined` (như `done=` hoặc `done=maybe`, TC 19) trả `{ error: 'Tham số done chỉ nhận true hoặc false.' }`.
  - Với `assignee_id` (khi `query.has('assignee_id')`): dùng `parseId(query.get('assignee_id'))`; nếu `null` (như `assignee_id=`, `assignee_id=0`, `assignee_id=abc` — TC 14, TC 17) trả `{ error: 'Tham số assignee_id phải là số nguyên dương.' }`.
  - Với `due_from` và `due_to` (khi có mặt): kiểm từng mốc bằng `isValidDate(...)`; nếu rỗng hoặc ngày không có thật (`due_from=2026-02-30` — TC 15) trả `{ error: 'Tham số hạn phải là ngày có thật, dạng YYYY-MM-DD.' }`. Nếu cả hai mốc cùng có và `dueFrom > dueTo` (`due_from=2026-12-14&due_to=2026-12-10` — TC 16) trả `{ error: 'Tham số due_from không được sau due_to.' }`.
- [ ] **Step 2: Viết unit test kiểm tham số trong `test/task-filter.test.js`**
  Kiểm đủ trường hợp hợp lệ (không tham số, `q` rỗng, đủ 5 tham số, hai mốc ngày bằng nhau) và toàn bộ trường hợp lỗi (TC 14, 15, 16, 17, 18, `done=`, `done=maybe`, `due_to=`).
- [ ] **Step 3: Kiểm tra bằng lệnh**

Run: `node --test test/task-filter.test.js && node -e "const { parseTaskQuery } = require('./src/utils/task-filter'); const cases = ['q=  ĐĂNG   Nhập &done=false', 'q=', 'assignee_id=abc', 'due_from=2026-02-30', 'due_from=2026-12-14&due_to=2026-12-10', 'assignee_id=', 'assignee=3', 'done=maybe']; console.log(JSON.stringify(cases.map(s => Boolean(parseTaskQuery(new URLSearchParams(s)).error))))"`
Expected: `test/task-filter.test.js` qua hết (`# fail 0`) và dòng cuối in đúng `[false,false,true,true,true,true,true,true]`.

- [ ] **Step 4: Dừng để Nam đọc diff (không commit)**
  Xem `git status --short` xác nhận chỉ tạo đúng hai tệp ở mục **Files:**, không chạm tệp khác, rồi dừng lại để Nam đọc diff (không commit).

---

### Task 3: Lọc mảng việc theo từ khóa, người phụ trách, trạng thái và khoảng hạn

**Files:**
- Modify: `src/utils/task-filter.js`
- Modify: `test/task-filter.test.js`

**Interfaces:**
- Consumes: `normalizeSearchText` từ Task 1 và đối tượng `filter` do `parseTaskQuery` ở Task 2 tạo ra.
- Produces: `filterTasks(tasks, filter) -> Array<object>` lọc danh sách việc theo kết hợp AND, giữ nguyên thứ tự gốc và các trường của từng việc.

- [ ] **Step 1: Bổ sung `filterTasks(tasks, filter)` vào `src/utils/task-filter.js`**
  - Nếu `filter.q !== ''`: chỉ giữ việc mà `normalizeSearchText(task.title).includes(filter.q)` (chỉ tìm trong `title`, không tìm theo tên người phụ trách).
  - Nếu `filter.done !== undefined`: chỉ giữ việc có `task.done === filter.done`.
  - Nếu `filter.assigneeId !== undefined`: chỉ giữ việc có `task.assignee_id === filter.assigneeId` (không đọc `members.json`; thành viên không có việc hoặc không tồn tại như `assignee_id=9` tự trả `[]` đúng spec và không bị lệch với `MEMBERS` mặc định trong `test/test-helpers.js`).
  - Nếu `filter.dueFrom !== undefined` hoặc `filter.dueTo !== undefined`: loại bỏ việc chưa đặt hạn (`task.due_date === null`), rồi giữ việc thỏa `task.due_date >= filter.dueFrom` (nếu có `dueFrom`) và `task.due_date <= filter.dueTo` (nếu có `dueTo`), tính cả hai đầu khoảng.
- [ ] **Step 2: Bổ sung unit test cho `filterTasks` trong `test/task-filter.test.js`**
  Kiểm tra tìm chuỗi con tiếng Việt không dấu/hoa thường/khoảng trắng thừa, kết hợp AND nhiều bộ lọc, khoảng hạn một đầu và hai đầu bỏ việc `due_date: null`, `assignee_id` không khớp trả `[]`, và giữ thứ tự ID gốc.
- [ ] **Step 3: Kiểm tra bằng lệnh**

Run: `node --test test/task-filter.test.js && node -e "const tasks = require('./data/tasks.json'); const { parseTaskQuery, filterTasks } = require('./src/utils/task-filter'); const run = q => filterTasks(tasks, parseTaskQuery(new URLSearchParams(q)).filter).map(t => t.id); console.log(JSON.stringify([run('q=dang nhap'), run('q=dat phong'), run('assignee_id=3&done=false'), run('due_from=2026-12-10&due_to=2026-12-14'), run('due_to=2026-12-31'), run('assignee_id=9')]))"`
Expected: `test/task-filter.test.js` qua hết (`# fail 0`) và dòng cuối in đúng `[[1,5],[4],[5],[2,3,5],[1,2,3,5,6],[]]`.

- [ ] **Step 4: Dừng để Nam đọc diff (không commit)**
  Xem `git status --short` xác nhận chỉ sửa đúng hai tệp ở mục **Files:** và `data/` không đổi, rồi dừng lại để Nam đọc diff (không commit).

---

### Task 4: Nối bộ lọc vào handleListTasks và kiểm 19 tiêu chí trên GET /tasks

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `parseTaskQuery` và `filterTasks` từ `src/utils/task-filter.js` (Task 2 và Task 3); `sendJson`, `sendError` từ `src/utils/http.js`; `readTasks` từ `src/store.js`.
- Produces: `handleListTasks(req, res, params, query)` trên `GET /tasks` xử lý đủ 5 tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`, trả HTTP 200 kèm mảng việc hoặc HTTP 400 `INVALID_QUERY`.

- [ ] **Step 1: Cập nhật `handleListTasks` trong `src/routes/tasks.js`**
  Nhập `{ parseTaskQuery, filterTasks }` từ `../utils/task-filter`. Trong `handleListTasks`, gọi `const parsed = parseTaskQuery(query);`; nếu `parsed.error` có giá trị thì `return sendError(res, 400, 'INVALID_QUERY', parsed.error);`; ngược lại gọi `sendJson(res, 200, filterTasks(readTasks(), parsed.filter));`. Giữ nguyên `module.exports` chỉ xuất 4 hàm `handle...` để đạt `scripts/check-names.js`.
- [ ] **Step 2: Chạy kiểm đối chiếu toàn bộ truy vấn của TC 1–19 qua `scripts/try-request.js` (trên bản sao dữ liệu)**
  - TC 1: `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, `[1,5]`
  - TC 2: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"` → HTTP 200, `[1,5]`
  - TC 3: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, `[1,5]`
  - TC 4: `node scripts/try-request.js GET "/tasks?q=dat phong"` → HTTP 200, `[4]`
  - TC 5: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập "` → HTTP 200, `[1,5]`
  - TC 6: `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, `[1,2,3,4,5,6]`
  - TC 7: `node scripts/try-request.js GET "/tasks?q=thanh toán"` → HTTP 200, `[]`
  - TC 8: `node scripts/try-request.js GET "/tasks?assignee_id=3"` → HTTP 200, `[1,5]`
  - TC 9: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"` → HTTP 200, `[5]`
  - TC 10: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"` → HTTP 200, `[3]`
  - TC 11: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, `[2,3,5]`
  - TC 12: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"` → HTTP 200, `[1,2,3,5,6]`
  - TC 13: `node scripts/try-request.js GET "/tasks?assignee_id=9"` → HTTP 200, `[]`
  - TC 14: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, `INVALID_QUERY`
  - TC 15: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, `INVALID_QUERY`
  - TC 16: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"` → HTTP 400, `INVALID_QUERY`
  - TC 17: `node scripts/try-request.js GET "/tasks?assignee_id="` → HTTP 400, `INVALID_QUERY`
  - TC 18: `node scripts/try-request.js GET "/tasks?assignee=3"` → HTTP 400, `INVALID_QUERY`
  - TC 19 (API cũ): `node scripts/try-request.js GET /tasks` → HTTP 200, `[1,2,3,4,5,6]`; `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, `INVALID_QUERY`

Run: `node -e "const { execFileSync } = require('node:child_process'); const cases = ['/tasks?q=đăng nhập', '/tasks?q=ĐĂNG Nhập', '/tasks?q=dang nhap', '/tasks?q=dat phong', '/tasks?q=  đăng   nhập ', '/tasks?q=', '/tasks?q=thanh toán', '/tasks?assignee_id=3', '/tasks?assignee_id=3&done=false', '/tasks?q=bao cao&assignee_id=2&done=false', '/tasks?due_from=2026-12-10&due_to=2026-12-14', '/tasks?due_to=2026-12-31', '/tasks?assignee_id=9', '/tasks?assignee_id=abc', '/tasks?due_from=2026-02-30', '/tasks?due_from=2026-12-14&due_to=2026-12-10', '/tasks?assignee_id=', '/tasks?assignee=3', '/tasks', '/tasks?done=maybe']; const out = cases.map(p => { const lines = execFileSync(process.execPath, ['scripts/try-request.js', 'GET', p], { encoding: 'utf8' }).trim().split(/\r?\n/); const body = JSON.parse(lines.slice(2).join('\n')); return lines[1] + ':' + (Array.isArray(body) ? body.map(t => t.id).join(',') : body.error.code); }); console.log(JSON.stringify(out))"`
Expected: In đúng mảng 20 kết quả `["HTTP 200:1,5","HTTP 200:1,5","HTTP 200:1,5","HTTP 200:4","HTTP 200:1,5","HTTP 200:1,2,3,4,5,6","HTTP 200:","HTTP 200:1,5","HTTP 200:5","HTTP 200:3","HTTP 200:2,3,5","HTTP 200:1,2,3,5,6","HTTP 200:","HTTP 400:INVALID_QUERY","HTTP 400:INVALID_QUERY","HTTP 400:INVALID_QUERY","HTTP 400:INVALID_QUERY","HTTP 400:INVALID_QUERY","HTTP 200:1,2,3,4,5,6","HTTP 400:INVALID_QUERY"]`.

- [ ] **Step 3: Dừng để Nam đọc diff (không commit)**
  Xem `git status --short` xác nhận chỉ sửa `src/routes/tasks.js` và `data/` nguyên vẹn, rồi dừng lại để Nam đọc diff (không commit).

---

### Task 5: Viết test tích hợp HTTP cho tìm kiếm và lọc GET /tasks

**Files:**
- Create: `test/tasks-search-filter.test.js`

**Interfaces:**
- Consumes: `GET /tasks` đã nối bộ lọc từ Task 4; `startApp` có sẵn trong `test/test-helpers.js` (không sửa `test/tasks.test.js` và `test/reports.test.js`).
- Produces: Bộ test tích hợp HTTP tự động `test/tasks-search-filter.test.js` chạy trên dữ liệu riêng qua `npm test`.

- [ ] **Step 1: Tạo `test/tasks-search-filter.test.js` với dữ liệu cô lập**
  Khởi tạo `startApp({ tasks, members })` gồm 6 việc và 4 thành viên tương ứng kịch bản spec (không đụng `data/`), đóng server bằng `await app.close()` trong khối `finally`.
- [ ] **Step 2: Bao phủ đầy đủ các nhánh tìm kiếm, lọc và lỗi HTTP 400**
  Kiểm tra: tìm một phần tên theo `q` (có dấu, hoa thường, không dấu, `đ`→`d`, khoảng trắng thừa, `q=` và `q` toàn khoảng trắng, không có kết quả, tìm tên thành viên trả `[]`, giữ nguyên `title` gốc trong JSON trả về); lọc `assignee_id` đơn lẻ, kết hợp `done` và `q`, thành viên không có việc (`assignee_id=9` trả `[]`); lọc `due_from` và `due_to` (cả hai đầu, từng đầu riêng lẻ, loại việc có `due_date: null`); các lỗi HTTP 400 `INVALID_QUERY` (`assignee_id=abc`, `assignee_id=`, `assignee_id=0`, `due_from=2026-02-30`, khoảng hạn ngược, tham số lạ `assignee=3`, `done=maybe`, `done=`).
- [ ] **Step 3: Chạy bộ test của dự án**

Run: `npm test`
Expected: Tất cả tệp test cũ và mới (`test/reports.test.js`, `test/tasks.test.js`, `test/task-search.test.js`, `test/task-filter.test.js`, `test/tasks-search-filter.test.js`) đều pass (`# fail 0`), mã thoát 0.

- [ ] **Step 4: Dừng để Nam đọc diff (không commit)**
  Xem `git status --short` xác nhận chỉ tạo thêm `test/tasks-search-filter.test.js` và không sửa hai tệp test cũ, rồi dừng lại để Nam đọc diff (không commit).

---

### Task 6: Cập nhật hợp đồng docs/api.md, kiểm hồi quy và dừng để đọc diff

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: Hợp đồng `GET /tasks` từ Task 4 và bộ test đã qua từ Task 5.
- Produces: Dòng `GET /tasks` trong bảng `docs/api.md` mô tả đủ 5 tham số cùng mã lỗi `INVALID_QUERY`; dự án đạt toàn bộ tiêu chí kiểm tên, test và toàn vẹn dữ liệu của TC 19.

- [ ] **Step 1: Cập nhật dòng `GET /tasks` trong bảng của `docs/api.md`**
  Ghi rõ 5 tham số truy vấn tùy chọn `q` (tìm một phần tên việc, không phân biệt hoa thường/dấu/đ-d/khoảng trắng thừa; `q=` coi như không tìm), `done` (`true`/`false`), `assignee_id` (số nguyên dương; không có việc khớp trả `[]`), `due_from` và `due_to` (`YYYY-MM-DD`, tính cả hai đầu, bỏ việc chưa đặt hạn), kết hợp nhiều điều kiện theo AND; trả 400 `INVALID_QUERY` khi gặp tham số lạ, giá trị sai hoặc rỗng (trừ `q=`), hoặc `due_from` sau `due_to`.
- [ ] **Step 2: Kiểm tra hồi quy theo TC 19 (`npm run check`, hợp đồng `docs/api.md` và `data/` nguyên vẹn)**

Run: `npm run check && node -e "const fs = require('node:fs'); const line = fs.readFileSync('docs/api.md', 'utf8').split(/\r?\n/).find(l => l.includes('| GET |') && l.includes('/tasks') && !l.includes(':id')); console.log(['q', 'done', 'assignee_id', 'due_from', 'due_to', 'INVALID_QUERY'].every(k => Boolean(line && line.includes(k))))" && git status --short data/`
Expected: In `Kiểm tên: 0 lỗi.`, mọi bài test đều pass (`# fail 0`), in `true` xác nhận dòng `GET /tasks` trong `docs/api.md` đủ 5 tham số và `INVALID_QUERY`, `git status --short data/` không in gì (mã thoát 0).

- [ ] **Step 3: Dừng để Nam đọc diff (không commit)**
  Kiểm tra `git status --short` để chắc chắn không chạm vào `data/`, `scripts/`, `tools/task-board/`, `package.json` hay test cũ, rồi dừng lại chờ người giao việc đọc diff.
