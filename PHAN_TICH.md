# Phân tích lỗi: bảng tài xế tự mở rộng

## 1. Chạy tay kịch bản (mã hiện tại)

| Lệnh put | _size | _capacity | load_factor() | Gọi _resize? |
|---|---|---|---|---|
| TX1001..TX1007 (lần 1..7) | 1..7 | 8 | 0 | Không |
| TX1008 (lần 8) | 8 -> 24 | 8 -> 16 -> 32 | 1 -> 0 | Có (gọi lồng 2 lần) |
| TX1009 (lần 9) | 25 | 32 | 0 | Không |
| TX1010 (lần 10) | 26 | 32 | 0 | Không |
| TX1011 (lần 11) | 27 | 32 | 0 | Không |
| TX1012 (lần 12) | 28 | 32 | 0 | Không |
| TX1013 (lần 13) | 29 | 32 | 0 | Không |

## 2. Phép chia trong load_factor và lần mở rộng đầu

- Vì `load_factor()` dùng phép chia nguyên `self._size // self._capacity`, khi `_size < _capacity` kết quả luôn là `0`, chỉ khi `_size == _capacity` mới ra `1`.
- Với điều kiện `>= 0.75`, bảng 8 ô chỉ đạt ngưỡng khi `8 // 8 = 1 >= 0.75`, nên mở rộng lần đầu ở **tài xế thứ 8** (lẽ ra là thứ 7).

## 3. put bên trong _resize

- Mỗi lần `self.put(...)` trong `_resize` lại cộng `self._size += 1` nên làm `_size` tăng giả.
- Tại tài xế thứ 8, trước khi mở rộng `_size = 8`; sau khi chèn lại 8 cặp vào bảng 16 ô, `_size` thành `16` (`16 // 16 = 1 >= 0.75`), kích hoạt tiếp `_resize` lần 2 ngay bên trong lần 1:
  `put(TX1008) -> _resize(8->16) -> put(cặp thứ 8) -> _resize(16->32)` → kết thúc `_size` nhảy lên **24** và `_capacity` lên **32**.

## 4. Chỉ sửa phép chia thì còn lỗi gì

Nếu chỉ đổi `//` thành `/` mà vẫn giữ `self.put` trong `_resize`:
- Sau 6 tài xế: `32 ô, size 18, hệ số tải 0.5625`
- Sau 7 tài xế: `32 ô, size 19, hệ số tải 0.59375`
- Sau 13 tài xế: `64 ô, size 37, hệ số tải 0.578125`
Lỗi còn lại: `_size` vẫn bị cộng dồn sai và kéo theo mở rộng thừa số ô.

## 5. > 0.75 hay >= 0.75

- Với bảng 8 ô: dùng `>` mở rộng ở tài xế thứ **7** (`7/8 = 0.875 > 0.75`), còn `>=` mở rộng ở tài xế thứ **6** (`6/8 = 0.75 >= 0.75`).
- Khi chạy thử với 1.000 tài xế: cả hai điều kiện đều dừng ở **2.048 ô** (8 lần mở rộng), vì `1000 / 1024 = 0.9765625 > 0.75`.

## 6. Số lần mở rộng và số cặp băm lại với 100 tài xế

Sau khi sửa, bảng mở rộng **5 lần**:
- Tài xế thứ `7` (8 → 16, băm lại `7` cặp)
- Tài xế thứ `13` (16 → 32, băm lại `13` cặp)
- Tài xế thứ `25` (32 → 64, băm lại `25` cặp)
- Tài xế thứ `49` (64 → 128, băm lại `49` cặp)
- Tài xế thứ `97` (128 → 256, băm lại `97` cặp)
Tổng số cặp được băm lại: `7 + 13 + 25 + 49 + 97 = 191` cặp.

## 7. Gấp đôi hay cộng thêm 8 ô

- Nếu cộng thêm cố định 8 ô mỗi lần vượt `0.75` (mỗi lần chỉ chứa thêm được 6 tài xế), với 1.000 tài xế phải mở rộng tới **166 lần** (tốn **O(n²)** lượt băm lại).
- Gấp đôi số ô chỉ cần **8 lần** mở rộng (tổng số lượt băm lại cỡ **O(n)**), nhanh hơn rất nhiều khi dữ liệu lớn.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| 6 tài xế | `8 ô, size 6, load_factor = 0.75` | `8 ô, size 6, 0.75` |
| 7 tài xế | `16 ô, size 7, load_factor = 0.4375` | `16 ô, size 7, 0.4375` |
| Cập nhật tên 20 lần cho `TX1001` (từ 6 tài xế) | `8 ô, size 6`, tên mới | `8 ô, size 6`, đúng tên mới |
| 100 tài xế | `256 ô, size 100`, mọi cặp ở đúng `_index(key)` | `256 ô, size 100`, đúng hết |
| Tra mã không có `get("TX9999")` | `None` (hoặc `default`) | `None` |
