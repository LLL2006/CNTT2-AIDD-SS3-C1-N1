# Các bước cho việc lớn của chị Linh

Mỗi bước: một thay đổi, một lệnh kiểm tra (đặt trong cặp dấu `), một kết quả mong đợi. Bước giữ nguyên kết quả làm trước. Trong bảng, dấu | của lệnh viết là \|, ví dụ `node src/app.js 2026-12-11 \| diff ban_luu.txt -`.

| Bước | Thay đổi | Lệnh kiểm tra | Kết quả mong đợi |
|---|---|---|---|
| 1 | Đổi tên trường `owner` thành `assignee` trong `src/tasks.js` và `src/report.js` | `npm test` và `node src/app.js 2026-12-11 \| diff ban_luu.txt -` | `npm test` đạt 4/4, báo cáo chung giống `ban_luu.txt`, báo cáo riêng của Nam không đổi |
| 2 | Thêm `'Ánh'` vào danh sách `team` trong `src/team.js` | `npm test` và `node src/app.js 2026-12-11` | `npm test` đạt 4/4, báo cáo chung có thêm `- Ánh: 0` sau `- An: 1`, báo cáo riêng của Nam không đổi |
| 3 | Thêm phần `Việc chưa giao:` ở cuối `weeklyReport` trong `src/report.js` | `npm test` và `node src/app.js 2026-12-11` | `npm test` đạt 4/4, cuối báo cáo chung có `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`, báo cáo riêng của Nam không đổi |
