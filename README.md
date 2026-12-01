# AI Pose Coach

So sánh tư thế tập luyện với tư thế mẫu theo thời gian thực bằng camera (MediaPipe Pose, chạy hoàn toàn trên trình duyệt).

**Dùng thử:** mở link GitHub Pages của repo này trên điện thoại hoặc máy tính, bấm "Bật camera".

## Hướng dẫn cho tester
1. Đặt điện thoại cách ~2 m, quay **nghiêng** toàn thân vào camera.
2. Chọn mẫu (Plank, Wall sit…) rồi vào tư thế. Bảng chỉ số và gợi ý cập nhật liên tục.
3. Tạo mẫu mới: **+ Từ ảnh** (ảnh chụp nghiêng toàn thân) hoặc **+ Từ khung hình** (khi camera đang chạy).
4. Mẫu tự tạo chỉ lưu trên máy bạn → bấm **Xuất JSON** và gửi file cho nhóm phát triển.
5. Khi báo lỗi, ghi kèm số phiên bản (góc phải, ví dụ `v0.2.0`), tên máy và trình duyệt.

## Thư viện mẫu
- Mẫu có sẵn: trong `index.html` (`BUILTIN`).
- Mẫu dùng chung: thêm vào `templates.json` (mảng các mẫu đã xuất).
