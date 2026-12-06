# Phân tích lỗi: bộ đệm điểm GPS

## 1. _size và _capacity sau 6 lần append (mã hiện tại)

Khởi tạo: `_size = 0`, `_capacity = 1`, `copies = 0`. Với mã cũ dùng `self._resize(self._capacity + 2)`:

| Lần append | _size | _capacity | Số tham chiếu chép thêm |
|---|---|---|---|
| 1 (`GPS1`) | 1 | 1 | 0 |
| 2 (`GPS2`) | 2 | 3 | 1 |
| 3 (`GPS3`) | 3 | 3 | 0 |
| 4 (`GPS4`) | 4 | 5 | 3 |
| 5 (`GPS5`) | 5 | 5 | 0 |
| 6 (`GPS6`) | 6 | 7 | 5 |

**Vì sao `len` ra 7:**
- Sau 6 lần `append`, mảng thực chất chỉ lưu **6 phần tử thật** (`_size = 6`) trong vùng nhớ có sức chứa **7 ô** (`_capacity = 7`, gồm 1 ô dự phòng mang giá trị `None` ở cuối).
- Tuy nhiên hàm `__len__(self)` trong mã cũ lại viết sai là `return self._capacity` thay vì `return self._size`, nên đã đếm cả ô dự phòng thành phần tử và trả về **`7`**.

## 2. Chỉ số _normalize_index cho qua; chỉ số trỏ vào ô dự phòng

Với 6 điểm (`_size = 6`, `_capacity = 7`), mã hiện tại kiểm tra `if not 0 <= index < self._capacity:` (tức kiểm tra `< 7` thay vì `< 6`):
- **Các chỉ số âm `_normalize_index` cho qua:** `-6, -5, -4, -3, -2, -1` (sau khi `+ 6` cho `0..5`).
- **Các chỉ số không âm `_normalize_index` cho qua:** `0, 1, 2, 3, 4, 5, 6`.
- **Chỉ số trỏ vào ô dự phòng:** Chỉ số **`6`** trỏ thẳng vào `_data[6]` (ô dự phòng đang chứa `None`), nên `points[6]` không báo `IndexError` mà trả nhầm về `None` khiến bản đồ vẽ sai đoạn thẳng về gốc tọa độ.

## 3. Tổng số lần chép khi mở rộng thêm 2 ô; Big-O

Khi bắt đầu với `_capacity = 1` và mỗi lần đầy tăng thêm **2 ô** (`1 -> 3 -> 5 -> 7 -> ...`):
- Các lần đầy xảy ra tại `_size = 1, 3, 5, 7, ..., (2m - 1)` (các số lẻ).
- Với $n$ lần `append`, có $m = \lfloor n / 2 \rfloor$ lần mở rộng; tổng số tham chiếu phải chép là tổng của $m$ số lẻ đầu tiên:
  $$\text{copies} = 1 + 3 + 5 + \dots + (2m - 1) = m^2 = \left\lfloor \frac{n}{2} \right\rfloor^2 \approx \frac{n^2}{4}$$
- **Kiểm tra với `n = 10.000`:** $m = 10.000 / 2 = 5.000 \implies \text{copies} = 5.000^2 = \mathbf{25.000.000}$ tham chiếu (khớp chính xác kết quả console `25000000`).
- **Độ phức tạp Big-O của một lần `append` trung bình:** Tổng công việc cho $n$ lần `append` là $O(n^2)$, nên chi phí trung bình cho 1 lần `append` là $\frac{O(n^2)}{n} =$ **$O(n)$** (rất chậm khi $n$ lớn).

## 4. Các lần mở rộng khi gấp đôi; vì sao 16.383

Sau khi sửa `append` dùng `self._resize(2 * self._capacity)` (với `_capacity` ban đầu `1`):
- **Liệt kê các lần mở rộng khi ghi `10` điểm:**
  1. Lượt `append` thứ **2** (`_size = 1`): mở rộng `1 -> 2`, chép **1** tham chiếu (tổng: `1`).
  2. Lượt `append` thứ **3** (`_size = 2`): mở rộng `2 -> 4`, chép **2** tham chiếu (tổng: `3`).
  3. Lượt `append` thứ **5** (`_size = 4`): mở rộng `4 -> 8`, chép **4** tham chiếu (tổng: `7`).
  4. Lượt `append` thứ **9** (`_size = 8`): mở rộng `8 -> 16`, chép **8** tham chiếu (tổng: `15`).
  - **Tổng số tham chiếu đã chép khi ghi 10 điểm:** `1 + 2 + 4 + 8 = 15` (sức chứa cuối là `16`).
- **Vì sao `10.000` điểm chép `16.383` tham chiếu:**
  - Vì $2^{13} = 8.192 < 10.000 \le 16.384 = 2^{14}$, quá trình ghi 10.000 điểm mở rộng qua các mốc lũy thừa của 2 từ $2^0$ đến $2^{13}$ (`1, 2, 4, ..., 8192`).
  - Tổng số tham chiếu phải chép là tổng cấp số nhân:
    $$1 + 2 + 4 + \dots + 8192 = \sum_{k=0}^{13} 2^k = 2^{14} - 1 = 16.384 - 1 = \mathbf{16.383}$$
  - Tổng số lần chép luôn nhỏ hơn $2n$, nên chi phí trung bình của `append` đạt **$O(1)$ khấu hao (amortized)**.

## 5. Bộ nhớ dự phòng lớn nhất; đánh đổi

- **Số ô dự phòng lớn nhất:** Xảy ra ngay sau thời điểm vừa nhân đôi sức chứa từ $k$ lên $2k$ (khi thêm phần tử thứ $k + 1$, tức `_size = k + 1`, `_capacity = 2k`): số ô dự phòng khi đó là $2k - (k + 1) = k - 1$ ô — tức **nhỏ hơn số phần tử thực (`_size`), tối đa gần bằng số phần tử hiện có (xấp xỉ 50% tổng `_capacity` là ô trống)**.
- **Sự đánh đổi:** Để đạt được tốc độ ghi trung bình **$O(1)$ khấu hao** cho `append`, mảng động chấp nhận đánh đổi **tốn thêm tối đa khoảng 2 lần dung lượng bộ nhớ** ở trạng thái trống nhất ngay sau khi mở rộng (vẫn là độ phức tạp không gian $O(n)$ theo hệ số hằng số).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Mảng rỗng (`a = DynamicArray()`) | `len(a) == 0`, `a[0]` báo `IndexError("Chỉ số ngoài phạm vi phần tử")` | `len(a) == 0`, `a[0]` báo `IndexError("Chỉ số ngoài phạm vi phần tử")` |
| Đọc chỉ số `size` (`a = fill(6)`, `a[6]`) | Báo `IndexError("Chỉ số ngoài phạm vi phần tử")` | Báo `IndexError("Chỉ số ngoài phạm vi phần tử")` |
| Đọc chỉ số `-size` (`a = fill(6)`, `a[-6]`) | Trả về `"GPS1"` | Trả về `"GPS1"` |
| `8` lần `append` đúng lúc đầy (`a = fill(8)`) | `len(a) == 8`, `_capacity == 8`, `a.copies == 7` (`1 + 2 + 4`) | `len(a) == 8`, `_capacity == 8`, `a.copies == 7` |
