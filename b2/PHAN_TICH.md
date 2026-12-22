
# Phân tích lỗi: dải Giá tốt

## 1. Chạy tay k = 3

Danh sách ban đầu:

`[259, 99, 149, 389, 129, 99, 459, 75, 199]`

| Lượt | min_index | List sau lượt |
|---|---:|---|
| 1 | 7 | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| 2 | 1 | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| 3 | 5 | [75, 99, 99, 389, 129, 149, 459, 259, 199] |

Sau 3 lượt, ba giá nhỏ nhất đã nằm ở đầu danh sách theo thứ tự tăng dần: `[75, 99, 99]`.

Kết quả trả về đúng nhưng trang shop vẫn bị lỗi vì thuật toán đã thay đổi trực tiếp danh sách gốc, làm mất thứ tự đăng bán ban đầu.

## 2. Lỗi đổi list gốc

Dòng gây lỗi:

`prices[i], prices[min_index] = prices[min_index], prices[i]`

Đây là phép đổi chỗ trực tiếp trên list `prices` được truyền vào hàm.

Cách sửa: Tạo bản sao bằng `a = prices[:]`, sau đó thực hiện Selection sort trên list `a` thay vì `prices`.

Như vậy vẫn sử dụng đúng giải thuật Selection sort nhưng không làm thay đổi dữ liệu ban đầu.

## 3. Lỗi với k âm

Với `k = -2`, vòng lặp `for i in range(k)` chạy 0 lượt vì `range(-2)` là rỗng.

Tuy nhiên, câu lệnh `prices[:k]` trở thành `prices[:-2]`, nghĩa là lấy danh sách từ đầu đến trước hai phần tử cuối.

Vì vậy, nó trả về 7 phần tử thay vì list rỗng.

Trong khi đó, `k = 0` tình cờ đúng vì `prices[:0]` trả về list rỗng.

Cách sửa: Kiểm tra `if k <= 0: return []` trước khi thực hiện thuật toán.

## 4. Lỗi khi k lớn hơn số món

Danh sách có 4 phần tử nhưng cấu hình yêu cầu `k = 10`.

Vòng lặp vẫn chạy đủ 10 lượt.

- Lượt 1 đến lượt 4: Thực hiện bình thường.
- Lượt 5: `i = 4`, `min_index = 4`.
- Vòng lặp trong không chạy vì không còn phần tử để so sánh.
- Khi thực hiện câu lệnh đổi chỗ tại vị trí `a[4]`, chương trình phát sinh lỗi `IndexError`.

Nguyên nhân là chỉ số 4 vượt quá phạm vi của danh sách có 4 phần tử.

Cách sửa: Sử dụng `so_luot = min(k, n)` để giới hạn số lượt không vượt quá số phần tử.

## 5. Số phép so sánh của k lượt

Với n phần tử và chạy k lượt Selection sort:

Số phép so sánh:

(n - 1) + (n - 2) + ... + (n - k)

Công thức:

`k * n - k * (k + 1) // 2`

Với n = 2.000 và k = 5:

`5 * 2000 - 5 * 6 // 2 = 9985`

Nếu xếp toàn bộ danh sách:

`2000 * 1999 // 2 = 1999000`

So sánh:

- Chạy 5 lượt: 9.985 phép so sánh.
- Xếp toàn bộ: 1.999.000 phép so sánh.

Chạy 5 lượt tiết kiệm rất nhiều phép so sánh khi chỉ cần lấy một số ít giá thấp nhất.

## 6. Khi nào chạy k lượt

Nên chạy k lượt Selection sort khi chỉ cần lấy một số ít phần tử nhỏ nhất trong danh sách lớn.

Ví dụ: Shop có 2.000 sản phẩm nhưng dải Giá tốt chỉ cần hiển thị 5 sản phẩm rẻ nhất.

Nếu k gần bằng n thì có thể xếp toàn bộ danh sách rồi lấy k phần tử đầu.

Hai cách có số phép so sánh bằng nhau khi k = n, vì lúc đó cả hai đều thực hiện đầy đủ Selection sort.

## 7. Bộ nhớ phụ

Sau khi sửa, hàm tạo bản sao `a = prices[:]`.

Vì vậy, bộ nhớ phụ là O(n), do cần thêm một danh sách có tối đa n phần tử.

Có thể giữ nguyên list gốc mà không cần sao chép toàn bộ bằng cách lưu vị trí các phần tử đã chọn, sau đó lấy giá trị theo các vị trí đó. Cách này tránh thay đổi trực tiếp danh sách ban đầu.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: `cheapest_k([], 3)` | `[]` | `[]` |
| k = 0: `cheapest_k([3, 1, 2], 0)` | `[]` | `[]` |
| k âm: `cheapest_k([3, 1, 2], -2)` | `[]` | `[]` |
| k lớn hơn số món: `cheapest_k([120, 80, 95, 60], 10)` | `[60, 80, 95, 120]` | `[60, 80, 95, 120]` |
| Giá trùng nhau: `cheapest_k([50, 20, 20, 40], 3)` | `[20, 20, 40]` | `[20, 20, 40]` |

Kết luận:

Sau khi sửa, hàm `cheapest_k` trả về đúng k giá thấp nhất theo thứ tự tăng dần, không làm thay đổi list gốc, xử lý được k âm và k lớn hơn số lượng sản phẩm.

Thuật toán vẫn chỉ chạy tối đa k lượt Selection sort, giúp tiết kiệm phép so sánh khi k nhỏ so với n.
