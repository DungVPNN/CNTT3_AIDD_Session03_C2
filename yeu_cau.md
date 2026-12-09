# Yêu cầu gửi agent: dòng Tỷ lệ xong

## Mục tiêu

Thêm một dòng `Tỷ lệ xong: NN%` vào báo cáo tuần của nhóm để chị Linh báo cáo trưởng phòng tỷ lệ việc đã xong vào mỗi thứ Sáu.

## Bối cảnh

- Báo cáo tuần do hàm `weeklyReport` trong `src/report.js` tạo ra; lệnh `node src/app.js 2026-12-11` in báo cáo chung của nhóm.
- Chị Linh dán báo cáo vào bảng tính; bảng tính đọc số ở các dòng "Tổng số việc", "Đã xong", "Quá hạn" nên ba dòng này và thứ tự của chúng phải giữ nguyên.
- Cách tính: lấy số việc đã xong chia cho tổng số việc, nhân 100, làm tròn tới số nguyên gần nhất, rồi thêm dấu %.
- Với dữ liệu hiện tại (1 việc xong trên 7 việc) tỷ lệ là 14%, nên dòng mới phải là "Tỷ lệ xong: 14%".
- Dòng mới nằm ngay dưới dòng "Quá hạn".

## Ràng buộc

- Chỉ sửa `src/report.js`, cụ thể là hàm `weeklyReport`.
- Không sửa `test/` (gồm `test/report.test.js` và `test/filters.test.js`): các test cũ phải giữ nguyên.
- Không sửa `src/app.js`, `src/tasks.js`, `src/filters.js`, `src/team.js`.
- Không đổi nội dung và thứ tự các dòng "Tổng số việc", "Đã xong", "Quá hạn"; chỉ thêm một dòng mới.
- Dòng mới đúng định dạng "Tỷ lệ xong: <số nguyên>%", không thêm chữ khác trên dòng đó.

## Tiêu chí hoàn thành

- `npm test`: `# pass 4`, `# fail 0`.
- `node src/app.js 2026-12-11`: in ra dòng `Tỷ lệ xong: 14%` ngay dưới dòng `Quá hạn: 4`.
- `git status --short test/`: không in gì, nghĩa là các tệp test không bị đổi.
