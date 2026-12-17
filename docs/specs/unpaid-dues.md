# Lệnh unpaid cho sổ quỹ nhóm

## User story

Là người giữ quỹ nhóm, tôi muốn xem ai chưa nộp đủ quỹ tháng và còn thiếu bao nhiêu để tự nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận

Chạy trong thư mục group-fund với sổ và danh sách thành viên hiện có. Lệnh riêng `node src/app.js unpaid <YYYY-MM>` chỉ in ra màn hình. Mỗi đoạn kết quả trong dấu nháy ngược là một dòng, theo đúng thứ tự, không có dòng khác.

1. In tên và thứ tự theo members.json, tiền theo vnd và tháng theo monthLabel → `node src/app.js unpaid 2026-11` → stdout in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Nam chưa nộp nên thiếu toàn bộ mức MONTHLY_DUES là 100.000 đ → `node src/app.js unpaid 2026-11` → stdout in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
3. Hà nộp một phần nên chỉ thiếu 50.000 đ → `node src/app.js unpaid 2026-11` → stdout in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
4. Dùng samePerson để nhận ra “bình ” và “Bình”, cộng hai lần nộp 50.000 đ nên Bình đã đủ → `node src/app.js unpaid 2026-11` → stdout in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
5. Chỉ cộng khoản dương trong tháng, Linh nộp 150.000 đ nên khoản chi 120.000 đ không làm Linh thiếu quỹ → `node src/app.js unpaid 2026-11` → stdout in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
6. Chỉ xét active bằng true lúc chạy nên loại An → `node src/app.js unpaid 2026-11` → stdout in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
7. Mọi người đã nộp đủ → `node src/app.js unpaid 2026-10` → stdout in `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
8. Tháng chưa có khoản nộp dương, không liệt kê thành viên → `node src/app.js unpaid 2026-12` → stdout in `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
9. Thiếu tháng → `node src/app.js unpaid` → stderr in `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
10. Tháng ngoài khoảng 01–12 → `node src/app.js unpaid 2026-13` → stderr in `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
11. Tháng sai định dạng → `node src/app.js unpaid 2026-1` → stderr in `Tháng không hợp lệ: 2026-1 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
12. Phần cũ không đổi → `node src/app.js total 2026-11` in `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0. `npm test` qua hết, kể cả 6 test cũ → mã thoát 0. Sau các lệnh trên, `git status --short --untracked-files=all -- data/` không in gì vì data/ không đổi → mã thoát 0.

## Ngoài phạm vi

- Tự gửi tin nhắn nhắc nộp quỹ.
- Ghi hoặc sửa sổ quỹ hay danh sách thành viên trong `data/`.
- Chuyển tiền nộp dư sang tháng sau.
- Tính nghĩa vụ theo ngày vào hoặc rời nhóm.
- Làm giao diện web.
