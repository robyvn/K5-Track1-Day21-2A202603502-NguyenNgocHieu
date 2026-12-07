# Nhật ký hỗ trợ AI

Bài làm sử dụng mô hình **3 cuộc chat tách biệt** (không dùng chung lịch sử để tránh rò ground truth):
- **Chat Trợ lý (cuộc hội thoại Antigravity hiện tại):** Hỗ trợ định nghĩa task, sinh nháp dataset, soạn rubric/prompt Judge, chạy script chấm tự động và tổng hợp phân tích.
- **Chat App v1 & v2 (`Gemini 4 neon low`, 2 cuộc chat mới độc lập):** Chỉ nhận prompt hệ thống + từng lô tin nhắn `id | input`, tuyệt đối không tiếp xúc ground truth hay workspace files.
- **Chat Giám khảo (cuộc chat mới độc lập):** Chỉ nhận `prompts/judge.md` và `input + actual reply` để chấm điểm `0/1/2`.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| **§1 Task** ([1-task.md](1-task.md)) | Chuyển hóa đặc tả Bài A thành bảng Input/Output, ràng buộc và gợi ý 5 ca biên. | Chọn Bài A, chốt phạm vi ngày mốc `2026-12-07` và rà từng điều kiện để trống. | Đối chiếu lại từng dòng với [docs/02-example.md](../docs/02-example.md), đảm bảo không có mục tiêu mơ hồ kiểu "trả lời hay". |
| **§2 Dataset** ([2-dataset.csv](2-dataset.csv), [2-dataset-review.md](2-dataset-review.md)) | Sinh 18 ca mới ghép cùng 6 ca mẫu thành 24 ca thuộc 6 nhóm. | Tự giải từng ca trước khi chốt đáp án, trực tiếp chạy và gửi các lô input cho Chat App. | Sửa tay 5 ca sai ground truth (`A16, A17, A18, A20, A22`), sửa lỗi thiếu 1 dấu phẩy ở `A21` khi chạy script phát hiện lệch cột, và đối chiếu soát chéo 5 ca. |
| **§3 Rubric & Judge** ([3-rubric.md](3-rubric.md), [prompts/judge.md](prompts/judge.md)) | Đề xuất tiêu chí 0–2 có ví dụ, ngưỡng Quality bar, luật Ship/Iterate/Revert và prompt Judge. | Chốt ngưỡng (85% pass, 0 critical), kiểm tra không còn chữ mơ hồ, và commit `3-rubric.md` trước khi tạo `v1.csv`. | Tự chấm tay 8 reply v1 trước khi xem điểm Giám khảo, xác nhận khớp **8/8 (100%)** và phân bố điểm hợp lý (`19/4/1`). |
| **§4 Chạy v1 & Phân tích** ([ket-qua/v1.csv](../ket-qua/v1.csv), [4-analysis.md](4-analysis.md)) | Chạy `cham_ket_qua.py`, tổng hợp bảng điểm theo tiêu chí/nhóm và gom 4 nhóm lỗi. | Tự vận hành Chat App v1 (`Gemini 4 neon low`) và Chat Giám khảo trên toàn bộ 24 ca, dán kết quả về. | Kiểm tay 5 dòng công thức (`A01, A04, A05, A21, A22`), xác nhận 2 ca critical (`A04, A18` trích giờ ngoài lịch). |
| **§5 Sửa v2 & Quyết định** ([prompts/app-v2.md](prompts/app-v2.md), [ket-qua/v2.csv](../ket-qua/v2.csv), [5-decision.md](5-decision.md)) | Viết prompt v2 nhắm đúng 4 nhóm lỗi v1, tổng hợp bảng so v1–v2 và thêm 2 ca v1.1 (`A25, A26`). | Mở chat App v2 mới (cùng model `Gemini 4 neon low`), chạy lại toàn bộ 24 ca và chạy lại Chat Giám khảo. | Kiểm tay 2 ca bị regex gắn cờ (`A22, A24`), xác nhận là câu phủ định hợp lệ (`critical = 0`), chốt quyết định **Ship** đúng luật Bước 3. |
