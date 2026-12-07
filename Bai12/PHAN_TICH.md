# Phân tích dọn danh sách đơn tại chỗ

## 1. Đầu vào và đầu ra

`orders` là list các bộ `(mã, trạng thái)` gồm hai chuỗi, xếp từ cũ đến mới. `k` là số nguyên.

| Hàm | Đầu vào | Kết quả |
|---|---|---|
| `is_cancelled` | `status: str` | Trả `True` nếu trạng thái sau khi chuẩn hóa là `CANCELLED`, kể cả `" cancelled "` và `"Cancelled"`. |
| `remove_cancelled` | `orders` | Xóa đơn hủy, kể cả các đơn liền nhau. Trả số đơn đã xóa. List rỗng hoặc không có đơn hủy trả 0. Nếu tất cả đều hủy, trả độ dài ban đầu. |
| `keep_last` | `orders`, `k` | Giữ `k` đơn cuối và trả số đơn đã bỏ. Với `k >= len(orders)`, trả 0. Với `k <= 0`, xóa hết và trả số đơn trước khi xóa. |
| `cleanup_message` | `orders`, `k` | Chạy hai bước trên và trả chuỗi dạng `Đã xóa 3 đơn hủy, bỏ 1 đơn cũ, còn 3 đơn.` |

Hai bước dọn đều sửa cùng đối tượng list và giữ thứ tự đơn còn lại.

Trong thông báo, số đơn cũ được tính sau khi lọc đơn hủy. Nếu tất cả đơn đều hủy, số đơn cũ và số đơn còn lại đều bằng 0. Với `k <= 0`, mọi đơn còn sau bước lọc được tính là đơn cũ.

## 2. Chạy tay bản cũ

Vòng lặp xóa GF2 ở chỉ số 1, làm 5 tham chiếu dịch trái. GF3 chuyển vào chỉ số 1 nhưng lượt sau đã đọc chỉ số 2 (GF4), nên GF3 bị bỏ sót. Sau GF5, vòng lặp xóa GF6, làm GF7 dịch trái một vị trí. Tổng cộng xóa 2 đơn và dịch **6 tham chiếu**.

## 3. Dọn tại chỗ

`read_index` đọc lần lượt từng đơn. `write_index` bắt đầu từ 0, chỉ tăng sau khi gặp đơn hợp lệ. Vì vị trí ghi luôn ở trước hoặc trùng vị trí đọc nên các đơn chưa đọc được giữ nguyên.

| Đơn đọc | GF1 | GF2 | GF3 | GF4 | GF5 | GF6 | GF7 |
|---|---:|---:|---:|---:|---:|---:|---:|
| `write_index` sau lượt đọc | 1 | 1 | 1 | 2 | 3 | 3 | 4 |

Bốn vị trí đầu chứa GF1, GF4, GF5, GF7. Lệnh `del orders[write_index:]` bỏ 3 tham chiếu ở đuôi. Với `r` tham chiếu cần bỏ, cắt đuôi xử lý O(r) phần tử. Vì `r <= n`, tổng thời gian vẫn là O(n).

Với `0 < k < n`, `keep_last` duyệt đích `i` từ 0 đến `k - 1` và lấy đơn ở vị trí `n - k + i`. Nguồn luôn ở bên phải đích, nên phép gán không ghi đè đơn chưa đọc. Trong ví dụ, sau khi lọc còn 4 đơn. Với `k = 3`, hàm dời GF4, GF5, GF7 từ các vị trí 1–3 về 0–2 rồi bỏ 1 ô cuối.

## Bộ dữ liệu thử

D là DONE, C là CANCELLED. Kết quả ghi lần lượt số đơn hủy, số đơn cũ bị bỏ và các mã còn lại. Biểu thức `alias is orders` cho `True` ở cả 8 ca.

| Đầu vào | Tính tay | Chạy thật |
|---|---|---|
| GF1–GF7 theo đề, k = 3 | 3, 1, [GF4, GF5, GF7] | 3, 1, [GF4, GF5, GF7] |
| A/D, k = 2 | 0, 0, [A] | 0, 0, [A] |
| A/C, B/cancelled, k = 1 | 2, 0, [] | 2, 0, [] |
| A/D, B/D, k = 2 | 0, 0, [A, B] | 0, 0, [A, B] |
| A/D, B/C, k = 0 | 1, 1, [] | 1, 1, [] |
| A/D, B/D, k = −4 | 0, 2, [] | 0, 2, [] |
| List rỗng, k = 3 | 0, 0, [] | 0, 0, [] |
| 200.000 đơn theo đề, k = 1000 | 66667, 132333, 1000 đơn từ GF198500 đến GF199999 | 66667, 132333, 1000 đơn từ GF198500 đến GF199999. Mất 0,0698 giây kể cả tạo dữ liệu. |

Tính tay ca lớn có `199999 // 3 + 1 = 66667` đơn hủy, tính cả GF0. Còn 133333 đơn hợp lệ, nên bước giữ 1000 đơn cuối bỏ 132333 đơn. Đoạn GF198500–GF199999 có 1500 đơn, trong đó 500 đơn hủy.

## Độ phức tạp

`n` là số đơn khi vào hàm, `r` là số đơn hủy.

| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Bản cũ dùng `remove` trong vòng lặp | O(n²) do tìm và dịch phần tử nhiều lần | O(1) |
| `remove_cancelled` | O(n) | O(1) cho chỉ số. CPython có thể dùng O(r) tham chiếu tạm khi cắt đuôi. |
| `keep_last` | O(1) nếu `k >= n`. O(n) nếu xóa hết, hoặc dời `k` đơn rồi cắt `n - k` đơn. | O(1) cho chỉ số. CPython có thể dùng O(n − k) tham chiếu tạm khi cắt đuôi với `0 < k < n`. |
