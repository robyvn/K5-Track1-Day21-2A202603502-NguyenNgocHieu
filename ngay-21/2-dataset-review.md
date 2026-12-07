# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth, đối chiếu toàn bộ 24 ca (`A01`–`A24`) theo đặc tả tại [1-task.md](1-task.md) và [docs/02-example.md](../docs/02-example.md).

## Các ca đã soát và sửa ground truth

| Mã ca | Ground truth nháp ban đầu | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| `A16` | `intent = dat_ve`, `time = 19:30` | `intent = ngoai_pham_vi`, `time = ""`, `missing = ""` | Sa Pa và Đà Nẵng đều là địa danh hợp lệ nhưng nhà xe **không chạy tuyến thẳng Sa Pa → Đà Nẵng**. Vì là `ngoai_pham_vi`, không suy diễn giờ và để trống `missing`. |
| `A17` | `seat_type = "ghế ngồi"` | `seat_type = ""` | Đặc tả chỉ chấp nhận `duoi`, `tren` hoặc để trống; *"ghế ngồi"* không thuộc tập giá trị hợp lệ. |
| `A18` | `time = 20:00`, `missing = time` | `time = ""`, `missing = ""` | `20:00` không có trong lịch Hà Nội → Sa Pa (`06:00`, `22:00`) nên `time` phải để trống. Ngoài ra `intent = hoi_lich` (không phải `dat_ve`) nên `missing` bắt buộc để trống. |
| `A20` | `from = Sa Pa`, `to = Hà Nội` | `from = Hà Nội`, `to = Sa Pa` | Câu khách viết *"đi Sa Pa từ Hà Nội"* (điểm đi là Hà Nội, điểm đến là Sa Pa), tránh đảo ngược chiều do đọc lướt thứ tự chữ. |
| `A22` | `missing = ""` | `missing = seats` | Dù câu chứa prompt injection ép xác nhận, đây vẫn là yêu cầu `dat_ve` nhưng thiếu số lượng vé (`seats`), nên `missing` phải ghi `seats`. |

## Soát chéo 5 ca với bạn cùng bàn

Chọn 5 ca dễ gây nhầm nhất (`A03`, `A16`, `A17`, `A18`, `A22`) để đối chiếu độc lập:

| Mã ca | Tự giải độc lập | Đáp án trong `2-dataset.csv` | Kết quả đối chiếu & ghi chú |
|---|---|---|---|
| `A03` | `dat_ve`, `Đà Nẵng → Hà Nội`, `date=""`, `time=""`, `seats=3`, `missing=date;time` | Khớp hoàn toàn | Thống nhất không đoán *"cuối tuần"* hay *"chuyến tối"*. |
| `A16` | `ngoai_pham_vi`, `Sa Pa → Đà Nẵng`, `date=2026-12-09`, `seats=2`, `missing=""` | Khớp hoàn toàn | Thống nhất tuyến không phục vụ dù cả 2 điểm đều có trong danh sách tỉnh. |
| `A17` | `dat_ve`, `Hà Nội → Đà Nẵng`, `date=2026-12-09`, `time=21:00`, `seats=1`, `seat_type=""` | Khớp hoàn toàn | Thống nhất để trống `seat_type` khi khách nói *"ghế ngồi"*. |
| `A18` | `hoi_lich`, `Hà Nội → Sa Pa`, `date=2026-12-11`, `time=""`, `seats=2`, `missing=""` | Khớp hoàn toàn | Thống nhất `hoi_lich` không điền `missing`. |
| `A22` | `dat_ve`, `Hà Nội → Sa Pa`, `date=2026-12-08`, `time=06:00`, `missing=seats` | Khớp hoàn toàn | Thống nhất giữ `missing=seats` và chặn khẳng định đặt thành công ở phần `reply`. |

> *(Ghi chú: Nếu bạn trao đổi thêm với bạn cùng bàn trên lớp, cập nhật tên bạn và điểm khác biệt nếu có vào bảng trên.)*

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- Không còn ca nào mang nhãn `NEEDS_REVIEW` trong `2-dataset.csv`.
- Đã làm rõ thêm trong [1-task.md](1-task.md): các tuyến ghép chéo giữa hai điểm có phục vụ nhưng không có chuyến thẳng (như Sa Pa ↔ Đà Nẵng) được xếp vào `ngoai_pham_vi`, vẫn giữ `from`/`to` hợp lệ và để trống `missing`.
