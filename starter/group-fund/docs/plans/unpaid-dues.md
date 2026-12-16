# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Làm xong từng task thì dừng để Nam đọc diff và tự commit theo `AGENTS.md`, chưa sang task sau.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách người đang hoạt động chưa nộp đủ quỹ trong một tháng để chị Linh nhắn nhắc.

**Architecture:** Tạo `src/dues.js` chứa hàm tính toán `unpaidLines(entries, members, month)` dùng lại các hàm có sẵn (`MONTHLY_DUES`, `entriesOfMonth`, `samePerson`, `monthLabel`, `vnd`); `src/app.js` chỉ đọc đối số, kiểm tra tháng bằng `parseMonth`, in kết quả hoặc lỗi và đặt mã thoát.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm, không sửa `data/`).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS; dùng lại `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `MONTHLY_DUES`, `entriesOfMonth`, không viết hàm trùng.
- Không sửa `data/`, không cài thêm gói npm.
- Lỗi in bằng `console.error`, mã thoát 1; agent không tự commit (Nam đọc diff và tự commit).

---

### Task 1: Tạo `src/dues.js` tính danh sách người chưa nộp đủ

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` (`src/ledger.js`), `samePerson` (`src/people.js`), `monthLabel` (`src/month.js`), `vnd` (`src/format.js`).
- Produces: `unpaidLines(entries, members, month) -> string[]`:
  - Lọc các khoản trong tháng bằng `entriesOfMonth(entries, month)`; chỉ xét các khoản nộp có `amount > 0` (bỏ qua khoản chi `amount <= 0`).
  - Nếu tháng chưa có khoản nộp nào (`amount > 0` rỗng) trả mảng một dòng `Tháng <MM/YYYY> chưa có khoản nộp nào trong sổ quỹ.`.
  - Chỉ xét thành viên có `active === true` theo đúng thứ tự trong `members`; cộng dồn `amount > 0` khớp tên bằng `samePerson`.
  - Nếu mọi thành viên đang hoạt động đều nộp đủ (`>= MONTHLY_DUES`) trả `Tháng <MM/YYYY>: mọi người đã nộp đủ.`.
  - Ngược lại trả dòng đầu `Tháng <MM/YYYY>: <số người> người chưa nộp đủ (mức 100.000 đ)` và từng dòng `- <tên>: còn thiếu <số tiền>` (tên theo `members`, tiền theo `vnd`).

- [ ] **Step 1: Tạo `src/dues.js` cài đặt và xuất `unpaidLines` theo đúng các quy tắc trên**
- [ ] **Step 2: Kiểm tra bộ test hiện có vẫn qua**

Run: `npm test`
Expected (mã thoát 0): `# fail 0`

- [ ] **Step 3: Dừng để Nam đọc diff** (không tự commit theo `AGENTS.md`)

---

### Task 2: Nối lệnh `unpaid` vào `src/app.js` cho các trường hợp hợp lệ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines` (`src/dues.js`, Task 1), `loadEntries`, `loadMembers` (`src/ledger.js`), `parseMonth` (`src/month.js`).
- Produces: nhánh `command === 'unpaid'` trong `main(args)` in từng dòng của `unpaidLines(loadEntries(), loadMembers(), month)` ra `console.log` và trả mã thoát 0.

- [ ] **Step 1: Nhập `loadMembers` và `unpaidLines` vào `src/app.js`, thêm nhánh `if (command === 'unpaid')` xử lý tháng hợp lệ và cập nhật danh sách lệnh hỗ trợ ở thông báo `Lệnh không có`**
- [ ] **Step 2: Kiểm tra trên tháng còn người thiếu (`2026-11`), tháng đủ (`2026-10`) và tháng chưa có khoản nộp (`2026-12`)**

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0):
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```

Run: `node src/app.js unpaid 2026-10`
Expected (mã thoát 0): `Tháng 10/2026: mọi người đã nộp đủ.`

Run: `node src/app.js unpaid 2026-12`
Expected (mã thoát 0): `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`

- [ ] **Step 3: Dừng để Nam đọc diff** (không tự commit theo `AGENTS.md`)

---

### Task 3: Xử lý và kiểm tra lỗi đầu vào lệnh `unpaid` cùng phần cũ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`) và nhánh `unpaid` trong `src/app.js` (Task 2).
- Produces: khi thiếu đối số tháng in `Cách dùng: node src/app.js unpaid <YYYY-MM>` qua `console.error` (mã thoát 1); khi `parseMonth(monthText)` trả `null` in `Tháng không hợp lệ: <monthText> (cần dạng YYYY-MM, ví dụ 2026-11)` qua `console.error` (mã thoát 1); giữ nguyên `total` và `data/`.

- [ ] **Step 1: Hoàn thiện kiểm tra `monthText === undefined` và `!month` trong nhánh `unpaid` của `src/app.js` đúng mẫu thông báo của lệnh `total`**
- [ ] **Step 2: Kiểm tra các trường hợp báo lỗi và phần cũ không đổi**

Run: `node src/app.js unpaid`
Expected (mã thoát 1): `Cách dùng: node src/app.js unpaid <YYYY-MM>`

Run: `node src/app.js unpaid 2026-13`
Expected (mã thoát 1): `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`

Run: `node src/app.js total 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`

Run: `git status --short data/`
Expected (mã thoát 0): không in gì (sổ quỹ giữ nguyên).

- [ ] **Step 3: Dừng để Nam đọc diff** (không tự commit theo `AGENTS.md`)

---

### Task 4: Thêm test tự động cho lệnh `unpaid`

**Files:**
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `unpaidLines` (`src/dues.js`, Task 1), `loadEntries`, `loadMembers` (`src/ledger.js`), `parseMonth` (`src/month.js`).
- Produces: bộ test `node --test` kiểm tra `2026-11` (cộng dồn `"bình "` + `"Bình"`, bỏ qua khoản chi, bỏ qua An `active: false`), `2026-10` (đủ) và `2026-12` (chưa có khoản nộp).

- [ ] **Step 1: Tạo `test/dues.test.js` dùng `node:test` và `node:assert/strict` (không sửa test có sẵn hay `data/`)**
- [ ] **Step 2: Chạy toàn bộ bộ test**

Run: `npm test`
Expected (mã thoát 0): `# fail 0`

- [ ] **Step 3: Dừng để Nam đọc diff** (không tự commit theo `AGENTS.md`)
