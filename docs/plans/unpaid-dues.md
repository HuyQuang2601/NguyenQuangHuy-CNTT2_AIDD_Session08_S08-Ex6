# Kế hoạch thêm lệnh unpaid

**Spec:** `docs/specs/unpaid-dues.md`

Chạy từ group-fund với Node 22 trở lên. Dùng CommonJS (`require`, `module.exports`) và bộ test có sẵn của Node. Không cài thêm gói npm. Chỉ đọc `data/`, kể cả khi thử. Dùng dữ liệu trong bộ nhớ cho ca bổ sung. Sau mỗi task, chạy các lệnh kiểm tra rồi dừng để Nam đọc diff và tự commit. Agent không tự commit.

### Task 1: Tính số tiền còn thiếu

**Files:**
- Create: `src/dues.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `entriesOfMonth`, `MONTHLY_DUES` từ `src/ledger.js`, `samePerson` từ `src/people.js`, tháng hợp lệ do `parseMonth` trả về.
- Produces: `unpaidBalances(entries, members, month)` trả về null nếu tháng không có khoản dương, nếu có thì trả mảng các phần tử `{ name, missing }`, mảng rỗng khi ai cũng đủ.

- [ ] Lọc theo tháng rồi giữ các khoản có amount > 0. Kiểm tra tháng trống trước khi xét thành viên.
- [ ] Duyệt thành viên active bằng true theo thứ tự gốc. Cộng các khoản khớp tên bằng samePerson. Lấy MONTHLY_DUES trừ tổng, giữ số thiếu dương và tên từ danh sách thành viên.
- [ ] Test tháng 11 trả Nam 100000 rồi Hà 50000, tháng 10 trả mảng rỗng, tháng 12 và tháng chỉ có khoản chi trả null. Thử thêm trường hợp nộp dư tháng trước không bù tháng này.

Run: `node --test test/dues.test.js`
Expected: Các phép so sánh số tiền, thứ tự, mảng rỗng và null đều qua, mã thoát 0.

Run: `npm test`
Expected: Tất cả test đều qua, 0 lỗi, 0 test bị bỏ qua, mã thoát 0.

### Task 2: Định dạng báo cáo tháng

**Files:**
- Modify: `src/dues.js`
- Modify: `test/dues.test.js`

**Interfaces:**
- Consumes: `unpaidBalances`, `monthLabel` từ `src/month.js`, `vnd` từ `src/format.js` và `MONTHLY_DUES`.
- Produces: `unpaidLines(entries, members, month) -> string[]`, không tự in.

- [ ] Dùng monthLabel cho tháng và vnd cho mức quỹ cùng từng số tiền thiếu. Với danh sách có người thiếu, in tiêu đề theo độ dài mảng rồi mỗi người một dòng. Với null hoặc mảng rỗng, trả đúng một dòng theo tiêu chí 8 hoặc 7 tương ứng.
- [ ] So sánh nguyên mảng chuỗi với các dòng trong tiêu chí 1, 7 và 8.

Run: `node --test test/dues.test.js`
Expected: Các test tính tiền và định dạng đều qua, tháng 11 có 3 dòng, tháng 10 và 12 mỗi tháng 1 dòng, mã thoát 0.

Run: `npm test`
Expected: Tất cả test đều qua, 0 lỗi, 0 test bị bỏ qua, mã thoát 0.

### Task 3: Nối lệnh và kiểm tra đối số

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth`, `loadEntries`, `loadMembers`, `unpaidLines`.
- Produces: `node src/app.js unpaid <YYYY-MM>` với stdout cho kết quả và stderr cho lỗi.

- [ ] Thêm nhánh unpaid trong main. Nếu thiếu đối số tháng, báo cách dùng. Nếu parseMonth trả null, báo lỗi kèm đối số gốc. Cả hai dùng console.error và trả 1 trước khi đọc sổ.
- [ ] Với tháng hợp lệ, gọi unpaidLines(loadEntries(), loadMembers(), month), in từng dòng bằng console.log và trả 0. Giữ cách gán process.exitCode hiện có và giữ nguyên nhánh total. Không tính tiền trong app.js.

Run: `node src/app.js unpaid`
Expected: stderr in `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.

Run: `node src/app.js unpaid 2026-13`
Expected: stderr in `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.

Run: `node src/app.js unpaid 2026-1`
Expected: stderr in `Tháng không hợp lệ: 2026-1 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.

Run: `node src/app.js unpaid 2026-11`
Expected: stdout in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.

Run: `npm test`
Expected: Tất cả test đều qua, 0 lỗi, 0 test bị bỏ qua, mã thoát 0.

### Task 4: Kiểm tra hai báo cáo một dòng và hồi quy

**Files:**
- Create: `test/unpaid-cli.test.js`

**Interfaces:**
- Consumes: CLI của task 3 và lệnh total hiện có.
- Produces: Test tích hợp so sánh stdout, stderr và mã thoát của tiến trình con.

- [ ] Dùng spawnSync từ node:child_process với process.execPath để chạy từng ca unpaid trong spec. So chính xác từng dòng và thứ tự, kiểm tra kênh còn lại trống. Kiểm tra thêm kết quả total tháng 11.
- [ ] Chạy trực tiếp hai tháng còn lại và kiểm tra sổ sau khi chạy bộ test.

Run: `node src/app.js unpaid 2026-10`
Expected: stdout in `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.

Run: `node src/app.js unpaid 2026-12`
Expected: stdout in `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.

Run: `node src/app.js total 2026-11`
Expected: `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0.

Run: `npm test`
Expected: Tất cả test đều qua, 0 lỗi, 0 test bị bỏ qua, mã thoát 0.

Run: `git status --short --untracked-files=all -- data/`
Expected: Không in dòng nào, mã thoát 0.
