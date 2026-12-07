# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

|                    Hàm                     | Đầu vào (kiểu dữ liệu)         | Trả về khi hợp lệ | Trả về / báo lỗi trong các bẫy          |
|--------------------------------------------|--------------------------------|-------------------|-----------------------------------------|
| `discounted_price(price, percent)`         | price: int, percent: int       | int: giá sau giảm | Percent ngoài 1–90: ValueError.Giá sau  |
|                                            |                                |                   | giảm dưới 1.000đ: trả về 1.000đ         |
| `apply_discount_in_place(prices, percent)` | prices: list[int], percent: int| None              | Percent sai: ValueError, list không bị  |
|                                            |                                |                   | thay đổi. List rỗng: trả về None        |
| `discounted_copy(prices, percent)`         | prices: list[int], percent: int| list[int] mới     | Percent sai: ValueError. List rỗng: trả |
|                                            |                                |                   | về []. List gốc không thay đổi          |
| `total_after_discount(prices, percent)`    | prices: list[int], percent: int| int: tổng tiền    | Percent sai: ValueError. List rỗng: trả |
|                                            |                                |                   | về 0                                    |

## 2. Công thức làm tròn xuống đến nghìn đồng

| Giá gốc | Giảm 15% | Sau làm tròn |
|---------|----------|--------------|
| 259.000 | 220.150  | 220.000      |
| 99.000  | 84.150   | 84.000       |
| 1.500   | 1.275    | 1.000        |

## 3. Hình các list trong bộ nhớ sau mỗi hàm
- apply_discount_in_place:
prices -> List A [220000, 84000, 1266000, 1000]
Danh sách ban đầu bị thay đổi trực tiếp.

- discounted_copy:
prices -> List A [259000, 99000, 1490000, 1500]
new_prices -> List B [220000, 84000, 1266000, 1000]
Danh sách ban đầu được giữ nguyên, tạo thêm danh sách mới.

- total_after_discount:
prices -> List A [259000, 99000, 1490000, 1500]
total = 1571000
Không tạo danh sách mới.
## 4. Độ phức tạp

|           Hàm             | Thời gian | Bộ nhớ phụ |
|---------------------------|-----------|------------|
| `discounted_price`        | O(1)      | O(1)       |
| `apply_discount_in_place` | O(n)      | O(1)       |
| `discounted_copy`         | O(n)      | O(n)       |
| `total_after_discount`    | O(n)      | O(1)       |

Vì sao màn hình "Áp dụng" không dùng discounted_copy rồi gán đè:

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không
- Với 200.000 sản phẩm, discounted_copy gọi discounted_price 200.000 lần, vì vậy, phép kiểm tra percent bên trong discounted_price 
cũng chạy 200.000 lần

=> Việc này không làm thay đổi Big-O vì mỗi lần kiểm tra chỉ có độ phức tạp O(1) nên tổng thời gian vẫn là O(n)

Nếu phần trăm không hợp lệ, hàm áp dụng tại chỗ có thể làm thay đổi một phần list nếu chỉ kiểm tra lỗi trong lúc duyệt và sửa từng 
phần tử