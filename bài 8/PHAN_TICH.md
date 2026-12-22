# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

| k | Cặp | Kết quả so sánh |
|---|---|---|
| 0 | `(75, 99)` | `75 >= 99` -> `False` |
| 1 | `(99, 99)` | `99 >= 99` -> `True` (sai do `>=`) |
| 2 | `(99, 129)` | `99 >= 129` -> `False` |
| 3 | `(129, 149)` | `129 >= 149` -> `False` |
| 4 | `(149, prices[5])` | `IndexError: list index out of range` |

Lỗi `IndexError` xảy ra ở `k = 4` (tức `len(prices) - 1`) vì vòng lặp chạy hết `range(len(prices))` thay vì `range(len(prices) - 1)`.

## 2. Lỗi với giá bằng nhau

Nếu chỉ sửa phạm vi vòng lặp thành `range(len(prices) - 1)`, `[75, 99, 99, 129, 149]` vẫn bị đếm `1` cặp lệch (tại cặp `(99, 99)`), nên bị gợi ý sai thành `"Gần xếp xong: Insertion sort"`. Nguyên nhân là điều kiện `prices[k] >= prices[k + 1]` trong `count_out_of_order`.

## 3. Lỗi với list một phần tử

Với `[120]`: `bad = 0`, còn `len(prices) - 1 = 0`. Vì nhánh `if bad == len(prices) - 1:` đứng trước `if bad == 0:`, hàm trả về `"Xếp ngược: đảo list"`. Để sửa mà không cần thêm nhánh riêng cho list 1 phần tử: kiểm tra `bad == 0` trước, hoặc chỉ xét `"Xếp ngược: đảo list"` khi `len(prices) > 1 and bad == len(prices) - 1` kết hợp kiểm tra `bad == 0` trước.

## 4. Danh sách lỗi và dữ liệu làm lộ

| Lỗi | Dữ liệu làm lộ |
|---|---|
| Vòng lặp vượt biên (`range(len(prices))`) | `[]` hoặc `[120]` gây `IndexError` |
| Đếm nhầm giá bằng nhau (`>=` thay vì `>`) | `[5, 5]` (hoặc `[75, 99, 99, 129, 149]`) |
| Thứ tự nhánh `if` làm list 1 phần tử thành đảo list | `[120]` |

## 5. List xếp ngược

List xếp ngược có $n$ phần tử có $n - 1$ cặp lệch với $n \ge 1$. Chỉ cần đảo list tốn $O(n)$ khoảng $n/2$ lần hoán đổi, trong khi Bubble sort tốn $\frac{n(n-1)}{2}$ phép so sánh; với $n = 1.000$ là $499.500$ phép so sánh.

## 6. Chi phí đo trước

`count_out_of_order` tốn $n - 1$ phép so sánh ($O(n)$). Trên list gần xếp xong, Insertion sort tốn cỡ $O(n)$ phép so sánh nên việc đo trước vẫn tuyến tính, nhưng với trang đã xếp sẵn hoặc xếp ngược thì giúp tránh xếp lại thừa hoặc tránh Bubble sort $O(n^2)$.

## 7. Một cặp lệch mà vẫn tốn nhiều

Ví dụ: `[100, 110, 120, 130, 140, 50]` chỉ có 1 cặp lệch `(140, 50)` ở cuối, $n = 6$. Khi chèn `50` vào đầu bằng Insertion sort, nó phải dịch/so sánh qua tất cả các phần tử đứng trước: tổng số phép so sánh/dịch chuyển ở lượt chèn cuối là $5$ cộng các lượt trước là $1 + 1 + 1 + 1 + 5 = 9$ phép so sánh.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` |
| `[120]` | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` |
| `[20, 20]` | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` |
| `[20, 10]` | `1 \| Xếp ngược: đảo list` | `1 \| Xếp ngược: đảo list` |
| `[75, 99, 99, 129, 149]` | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` |
| `[259, 99, 389, 149, 459, 129]` | `3 \| Xáo trộn: sorted()` | `3 \| Xáo trộn: sorted()` |
