# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

Với 7 đơn và 3 đơn mỗi trang (`size = 3`), phép chia lấy phần nguyên `7 // 3` bằng **2** (bỏ mất phần dư là 1 đơn lẻ ở trang cuối, nên thiếu mất trang 3).

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên chỉ dùng phép tính số nguyên (với `n_orders >= 0`, `size > 0`):

```python
(n_orders + size - 1) // size
```

Kiểm tra công thức với `size = 3`:

- **6 đơn**: `(6 + 3 - 1) // 3 = 8 // 3 = 2` (đúng).
- **7 đơn**: `(7 + 3 - 1) // 3 = 9 // 3 = 3` (đúng).
- **0 đơn**: `(0 + 3 - 1) // 3 = 2 // 3 = 0` (đúng).

## 2. start của trang 1 và công thức đúng

- Với trang 1 (`page = 1`, `size = 3`), mã hiện tại tính `start = page * size = 1 * 3 = 3`.
- Trong `newest_first` (`["DH8007", "DH8006", "DH8005", "DH8004", "DH8003", "DH8002", "DH8001"]`), đơn mới nhất (`DH8007`) nằm ở vị trí (chỉ số) **0**. Vì `start = 3`, trang 1 bị bỏ qua 3 đơn mới nhất và bắt đầu từ `DH8004`.
- Sửa công thức: do trang `page` đánh số từ 1, trước trang `page` có `page - 1` trang đã đi qua nên công thức đúng trên danh sách xếp mới nhất trước phải là:

```python
start = (page - 1) * size
```

Khi `page = 1`: `start = (1 - 1) * 3 = 0`, đúng vị trí của đơn mới nhất `DH8007`.

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

- **Nguyên nhân**: Mã hiện tại không kiểm tra `page` có hợp lệ hay không và dùng công thức sai `start = page * size`. Khi `page = 0`, `start = 0 * 3 = 0`, nên lát cắt `newest_first[0:3]` trả về 3 đơn mới nhất `['DH8007', 'DH8006', 'DH8005']` thay vì trả về list rỗng `[]`.
- **Điều kiện cần kiểm tra trước khi lấy đơn**:
  - `size > 0`
  - `1 <= page <= total_pages(len(orders), size)`
  - Nếu `size <= 0` hoặc `page < 1` hoặc `page > total_pages(len(orders), size)` (bao gồm trường hợp danh sách `orders` rỗng vì `total_pages(0, size) == 0`), hàm trả về `[]` ngay lập tức.

## 4. Bộ nhớ phụ của orders[::-1]

- Lát cắt `orders[::-1]` tạo ra một list mới chứa toàn bộ các phần tử của `orders` theo thứ tự đảo ngược. Với khách có 50.000 đơn, `orders[::-1]` tạo thêm **50.000 phần tử** mỗi lần gọi `get_page` (chưa tính thêm tối đa `size` phần tử cho lát cắt trang kết quả).
- Bộ nhớ phụ của `get_page` hiện tại là **O(n)** (với `n = len(orders)`), tăng tuyến tính theo tổng số đơn của khách.

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

- Danh sách `orders` được lưu từ cũ đến mới nên đơn mới nhất nằm ở cuối danh sách tại chỉ số `len(orders) - 1`.
- Trước trang `page` đã có `(page - 1) * size` đơn mới hơn ở các trang trước, do đó đơn mới nhất của trang `page` nằm trong `orders` tại chỉ số:

```python
start = len(orders) - 1 - (page - 1) * size
```

- Từ `start`, duyệt lùi từng bước `-1` để lấy tối đa `size` phần tử và dừng trước khi chỉ số nhỏ hơn 0 (`stop = max(-1, start - size)`, duyệt `i` từ `start` xuống `stop + 1`), mỗi lượt thêm `orders[i]` vào list kết quả. Cách này chỉ tạo list chứa tối đa `size` phần tử và không sửa `orders`.

**Chạy tay với trang 2** (`orders = ["DH8001", "DH8002", "DH8003", "DH8004", "DH8005", "DH8006", "DH8007"]`, `n = 7`, `page = 2`, `size = 3`):

- Tổng số trang: `total_pages(7, 3) = (7 + 3 - 1) // 3 = 3`. Trang `2` thỏa `1 <= 2 <= 3`.
- `start = 7 - 1 - (2 - 1) * 3 = 3`
- `stop = max(-1, 3 - 3) = 0`
- Vòng lặp `for i in range(3, 0, -1)` chạy qua các chỉ số `i = 3, 2, 1`:

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | `DH8004` |
| 2 | 2 | `DH8003` |
| 3 | 1 | `DH8002` |

Kết quả trả về: `['DH8004', 'DH8003', 'DH8002']`.

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |

**Giải thích:**

- **Trước khi sửa**: `orders[::-1]` phải duyệt và sao chép toàn bộ `n` phần tử tốn O(n) thời gian và O(n) bộ nhớ phụ; lát cắt trang kết quả lấy tối đa `min(size, n) <= n` phần tử nên tổng thể cả thời gian và bộ nhớ phụ đều là **O(n)**.
- **Sau khi sửa**: Việc kiểm tra điều kiện trang và tính `start`, `stop` tốn O(1); vòng lặp chỉ truy cập và thêm tối đa `size` phần tử của trang hiện tại vào list kết quả (không tạo bản sao cả danh sách), nên thời gian là **O(size)** và bộ nhớ phụ là **O(size)**, không phụ thuộc vào tổng số đơn `n`.
