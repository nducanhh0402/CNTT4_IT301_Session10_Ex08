# Phân tích lỗi: băng chuyền đóng gói cài bằng list đổi đầu cuối

## 1. _items sau bốn lần enqueue; peek đọc chỉ số nào

Sau 4 lần enqueue TK201..TK204, _items là ['TK204', 'TK203', 'TK202', 'TK201']. Đơn đứng đầu hàng đợi nằm ở cuối list (chỉ số 3 / -1), nhưng peek lại đọc chỉ số 0 nên trả về đơn mới nhất TK204.

## 2. take_batch khi còn ít đơn

Ở lần gọi take_batch(3) thứ hai chỉ còn 1 đơn TK204, vòng lặp vẫn gọi pop() đủ 3 lần nên đến lượt thứ hai hàng đợi rỗng bị báo IndexError: pop from empty list. Cần giới hạn số lần lặp tối đa bằng min(k, len(self._items)) để lấy hết các đơn còn lại.

## 3. Chi phí enqueue; số đo

Mỗi lần insert(0, order) phải dịch toàn bộ các phần tử hiện có sang phải 1 ô nên thêm 200.000 đơn tốn gần 20 tỷ lượt dịch (O(n^2)).

| Số đơn | Thời gian thêm (giây) |
|---|---|
| 20.000 | 0.058 |
| 40.000 | 0.232 |
| 80.000 | 0.884 |

Phiên bản Python và máy đo: Python 3.14, Windows 10.

## 4. Cách lưu mới; phương thức phải viết lại

Đổi vùng lưu sang collections.deque để thêm cuối bằng append và lấy đầu bằng popleft (đều tốn O(1)). Các phương thức cần sửa: __init__, enqueue, dequeue, take_batch.

## 5. Big-O của take_batch

O(min(k, n)) vì mỗi lần popleft tốn O(1) và vòng lặp chỉ chạy tối đa min(k, n) bước.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Băng chuyền rỗng gọi peek(), dequeue(), take_batch(3) | None, None, [] | Đạt |
| Có 2 đơn A, B gọi take_batch(3) | ['A', 'B'], còn 0 đơn | Đạt |
| Có 2 đơn A, B gọi take_batch(0) | [], còn 2 đơn | Đạt |
| Thêm A, B -> lấy 1 -> thêm C -> lấy hết | Lấy A trước, sau đó lấy B, C đúng thứ tự | Đạt |
