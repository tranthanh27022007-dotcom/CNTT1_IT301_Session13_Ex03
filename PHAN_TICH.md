# Phân tích lỗi `TripLedger.get` và `fare_message`

## 1. Ô băm sau năm lệnh `put`

Với kịch bản trong `tra_cuu_chuyen.py`, các chỉ số và nội dung ô liên quan là:

| Mã chuyến | Ô |
|---|---:|
| `CX0001` | 6 |
| `CX0002` | 7 |
| `CX0009` | 6 |
| `CX0017` | 3 |
| `CX0028` | 3 |

- Ô 6: `[['CX0001', 125000], ['CX0009', 0]]`
- Ô 3: `[['CX0017', 230000], ['CX0028', 61000]]`

## 2. Vì sao tra cứu va chạm thất bại

Khi gọi `get("CX0028")` với mã cũ, hàm lấy ô 3 rồi chỉ kiểm tra `bucket[0]`, tức cặp `['CX0017', 230000]`. Mã này không bằng `CX0028`; hàm lập tức trả `None` mà không xem cặp thứ hai đang chứa chuyến cần tìm.

Với cách cài đặt cũ, một chuyến ở đầu ô tra được; chuyến ở sau đầu ô không tra được. Do đó thứ tự thêm vào ô quyết định chuyến nào có thể tra được, chứ không phải chuyến nào tồn tại trong bảng.

Dòng `return None` sau kiểm tra đầu ô khiến `get("CX0099", -1)` vẫn trả `None`. Theo đặc tả, `get` phải duyệt tất cả cặp trong ô rồi `return default` nếu không khớp. Mặc định `default=None` vẫn được giữ nguyên.

## 3. Cước 0 đồng

Sau khi `get` duyệt hết ô, `get("CX0009")` trả đúng `0`. Tuy nhiên, điều kiện `if fare:` trong `fare_message` vẫn xem `0` là sai và báo không tìm thấy. Giá trị `None`, chuỗi rỗng `""` và các container rỗng như `[]` cũng là falsy trong Python.

`fare_message` nên kiểm tra rõ `fare is not None`; khi đó cước `0` được định dạng thành `0đ`, còn mã không có vẫn báo không tìm thấy.

Một cách khác là gọi `ledger.get(code, -1)` rồi kiểm tra `fare != -1`. Cách `fare is None` an toàn hơn nếu cước âm có thể biểu diễn khoản hoàn tiền: `-1` khi đó vẫn là một cước hợp lệ và không bị nhầm thành mã không tồn tại. Kiểm tra `None` cũng giữ việc nhận diện “không có” độc lập với miền giá trị cước.

## 4. Bộ dữ liệu thử và kết quả mong đợi

1. **Chuyến đầu ô:** thêm `[("CX0001", 125000)]`; `get("CX0001")` trả `125000`.
2. **Chuyến thứ hai và thứ ba cùng ô:** thêm `[("CX0001", 125000), ("CX0009", 0), ("CX0012", 230000)]`. Cả ba cùng ô 6; lần lượt tra được `125000`, `0`, `230000`.
3. **Chuyến 0 đồng:** thêm `[("CX0009", 0)]`; `get("CX0009")` trả `0` và `fare_message` trả `Chuyến CX0009: 0đ`.
4. **Mã không có, có và không có `default`:** với bảng có `[("CX0001", 125000)]`, `get("CX0099")` trả `None`; `get("CX0099", -1)` trả `-1`.
5. **Bảng rỗng:** `TripLedger().get("CX0001")` trả `None`; `TripLedger().get("CX0001", "trống")` trả `"trống"`.

## 5. Chi phí duyệt chuỗi va chạm

Với băm rải đều và hệ số tải `α = 0,5`, chaining có số phép so sánh kỳ vọng khoảng `1 + α/2 = 1,25` cặp cho một lần tìm thấy (vị trí thành công phân bố đều trong chuỗi), và `α = 0,5` cặp cho một lần không tìm thấy. Đây là số nhỏ; việc duyệt hết ô là cần thiết để kết quả đúng và không làm tra cứu chậm đáng kể ở hệ số tải thấp.
