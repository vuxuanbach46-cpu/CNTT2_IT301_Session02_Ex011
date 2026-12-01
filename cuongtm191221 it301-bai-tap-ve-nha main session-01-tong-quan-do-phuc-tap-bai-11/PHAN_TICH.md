# Phân tích và thiết kế: giảm giá hàng loạt

# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

## 2. Công thức làm tròn xuống đến nghìn đồng

Dùng phép chia nguyên `//` của Python để tránh sai số số thực dấu phẩy động và giữ hoàn toàn trên số nguyên:

1. Tính giá thô sau giảm (làm tròn xuống theo phép chia nguyên): `raw = (price * (100 - percent)) // 100`
2. Làm tròn xuống đến hàng nghìn: `rounded = (raw // 1000) * 1000`
3. Áp sàn tối thiểu `1000`: `max(1000, rounded)`

| Giá gốc | Giảm 15%                      | Sau làm tròn                                  |
| ------- | ----------------------------- | --------------------------------------------- |
| 259.000 | `259000 * 85 // 100 = 220150` | `220150 // 1000 * 1000 = 220000`              |
| 99.000  | `99000 * 85 // 100 = 84150`   | `84150 // 1000 * 1000 = 84000`                |
| 1.500   | `1500 * 85 // 100 = 1275`     | `1275 // 1000 * 1000 = 1000` (đạt sàn `1000`) |

## 3. Hình các list trong bộ nhớ sau mỗi hàm

Giả sử ban đầu có biến `prices` trỏ tới **List A** `[259000, 99000, 1490000, 1500]`:

- **Sau `apply_discount_in_place(prices, 15)`** — **1 list** trong bộ nhớ (List A bị ghi đè tại chỗ):
  ```text
  prices ──► [ List A: 220000, 84000, 1266000, 1000 ]
  ```

## 4. Độ phức tạp

| Hàm                       | Thời gian | Bộ nhớ phụ |
| ------------------------- | --------- | ---------- |
| `discounted_price`        | $O(1)$    | $O(1)$     |
| `apply_discount_in_place` | $O(n)$    | $O(1)$     |
| `discounted_copy`         | $O(n)$    | $O(n)$     |
| `total_after_discount`    | $O(n)$    | $O(1)$     |

- **Hàm tạo thêm 200.000 phần tử (với $n = 200.000$):** `discounted_copy`.
- **Vì sao "Áp dụng" không dùng `discounted_copy` rồi gán đè:** Sẽ tạo thêm một list mới 200.000 phần tử (tốn bộ nhớ phụ $O(n)$) trong lúc chạy, thay vì sửa tại chỗ với bộ nhớ phụ $O(1)$.

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không

Số lần kiểm tra `percent` trong `discounted_copy` (200.000 sản phẩm):** 200.000 lần nếu gọi `discounted_price` ở mỗi phần tử.
Có đổi Big-O không:** Không — mỗi lần kiểm tra là $O(1)$, tổng vẫn là $O(n)$ thời gian và $O(1)$ bộ nhớ phụ.
List có bị giảm giá dở dang nếu `percent` sai:\*\* Không, nếu kiểm tra `percent` ngay đầu `apply_discount_in_place` trước vòng lặp thì sẽ ném `ValueError` luôn và chưa sửa phần tử nào.
