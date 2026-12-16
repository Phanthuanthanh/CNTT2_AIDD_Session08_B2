# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: đã soát và sửa theo nhật ký brainstorm và dữ liệu thật
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn in danh sách người chưa nộp đủ quỹ của một tháng, kèm số còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu là `data/ledger.json` và `data/members.json` hiện có. Mỗi tiêu chí: lệnh → kết quả in ra đúng từng chữ → mã thoát.

1. Tháng có người còn thiếu (`2026-11`, cộng dồn `"bình "` và `"Bình"` thành 100.000 đ, bỏ qua khoản chi của Linh và bỏ qua An đã rời nhóm `active: false`): `node src/app.js unpaid 2026-11` → in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Tháng mọi người đã nộp đủ (`2026-10`, bỏ qua khoản chi của Linh và An `active: false`): `node src/app.js unpaid 2026-10` → in `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. Tháng chưa có khoản nộp nào trong sổ (`2026-12`): `node src/app.js unpaid 2026-12` → in `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. Tháng gõ sai dạng: `node src/app.js unpaid 2026-13` → in lỗi (qua console.error): `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
5. Thiếu tháng (không gõ tháng): `node src/app.js unpaid` → in lỗi (qua console.error): `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
6. Không ảnh hưởng phần cũ: `node src/app.js total 2026-11` → in `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`; `npm test` → qua hết (6/6 pass) → mã thoát 0.
7. Không sửa sổ quỹ: `git status --short data/` → không in gì → mã thoát 0.

## Ngoài phạm vi
- Gửi tin nhắn nhắc.
- Ghi hay sửa sổ quỹ (`data/ledger.json`, `data/members.json`).
- Chuyển tiền nộp dư sang tháng sau (ví dụ phần dư 50.000 đ của Linh ở tháng 11).
- Tính theo ngày vào hoặc ngày rời nhóm (chỉ xét `active` lúc chạy lệnh).
- Giao diện web.

## Ràng buộc (từ AGENTS.md)
CommonJS; lệnh mới tính trong tệp riêng ở `src/`, `src/app.js` chỉ nối lệnh; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn; lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm; agent không tự commit.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `unpaid <YYYY-MM>` in ra màn hình. Nhỏ nhất, đúng việc nhắn nhắc.
- Bỏ: thêm vào lệnh `total`. Báo cáo thu chi dài thêm mà vẫn phải chọn tháng.
- Bỏ: tự gửi tin nhắn nhắc. Cần tài khoản nhắn tin, chị Linh không cần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/`.
