# Phân tích lỗi: băng chuyền đóng gói cài bằng list đổi đầu cuối

## 1. _items sau bốn lần enqueue; peek đọc chỉ số nào
Sau khi thêm lần lượt TK201, TK202, TK203, TK204 thì _items là: ["TK204", "TK203", "TK202", "TK201"]
Đơn cần đóng gói tiếp theo là TK201 nhưng peek() lại đọc _items[0] nên trả về TK204
Phải đọc ở cuối list nếu vẫn dùng cách lưu hiện tại

## 2. take_batch khi còn ít đơn
Khi hàng đợi chỉ còn 1 đơn mà gọi take_batch(3) chương trình lấy được đơn đầu tiên rồi tiếp tục pop() khi list đã rỗng nên gây lỗi IndexError,cần kiểm tra hàng đợi trước mỗi lần lấy đơn và dừng khi không còn đơn

## 3. Chi phí enqueue; số đo

| Số đơn | Thời gian thêm (giây) |
|---|---|
| 20.000 |0.0972 |
| 40.000 |0.3962 |
| 80.000 |1.5621 |

Phiên bản Python và máy đo: python 3.14.5, macbook M2

## 4. Cách lưu mới; phương thức phải viết lại
Dùng deque trong thư viện collections để lưu hàng đợi, enqueue() dùng append() để thêm cuối hàng, dequeue() và take_batch() dùng popleft() để lấy đầu hàng, peek() đọc _items[0]. Các phương thức cần viết lại là __init__, enqueue, dequeue, peek và take_batch, size() giữ nguyên
## 5. Big-O của take_batch
Gọi n là số đơn hiện có và k là số đơn muốn lấy
take_batch(k) lấy tối đa min(k,n) đơn nên độ phức tạp là O(min(k, n))
## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
|Hàng đợi rỗng |peek() và dequeue() trả None, take_batch(2) trả [] |Đạt |
|Có A, B, C |peek() trả A, lấy ra theo thứ tự A, B, C |Đạt |
|Có A, B; gọi take_batch(3) |Trả [A, B], không báo lỗi |Đạt |
|Có A, B; gọi take_batch(0) |Trả [], số đơn không đổi |Đạt |
|Thêm 200.000 đơn |Đơn tiếp theo là 0, lấy 2 đơn đầu là [0, 1] |Đạt |
