# Phân tích lỗi: máy gom đơn đứng yên khi tra mã tuyến

## 1. Chạy tay find_route(routes, "TD-11"), giới hạn 5 vòng

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | "Q1-07" | "Q1-07" < "TD-11" -> lo = 2 | 4 |
| 2 | 2 | 5 | 3 | "Q3-02" | "Q3-02" < "TD-11" -> lo = 3 | 3 |
| 3 | 3 | 5 | 4 | "TD-05" | "TD-05" < "TD-11" -> lo = 4 | 2 |
| 4 | 4 | 5 | 4 | "TD-05" | "TD-05" < "TD-11" -> lo = 4 | 2 |
| 5 | 4 | 5 | 4 | "TD-05" | "TD-05" < "TD-11" -> lo = 4 | 2 |

## 2. Câu hỏi soát lỗi trả lời "không"

- Câu hỏi: đoạn có ngắn đi ít nhất một phần tử sau mỗi vòng không?
- Trả lời "không" từ vòng 4 (đoạn còn 2 phần tử `lo = 4, hi = 5`, `mid = 4`).
- Dòng gây ra: `lo = mid`.

## 3. Lỗi thứ hai (tra AA-00)

- Nếu chỉ sửa `lo = mid + 1` mà giữ `hi = mid`, tra `"AA-00"` sẽ kẹt ở `lo = 0, hi = 0, mid = 0` (`hi = mid` không đổi).
- Dòng lỗi thứ hai: `hi = mid` -> sửa thành `hi = mid - 1`.

## 4. Vì sao Q1-07, BT-02, Q1-01 không bị treo

- `"Q1-07"` trúng ngay vòng 1 (`mid = 2`).
- `"BT-02"` và `"Q1-01"` trúng trước khi rơi vào đoạn 2 phần tử kẹt biên.

## 5. Vì sao hàm sau khi sửa luôn dừng

- Sau khi sửa thành `lo = mid + 1` và `hi = mid - 1`, mọi vòng chưa trúng đều loại bỏ ít nhất `mid`, nên `hi - lo + 1` giảm chặt ít nhất 1 cho tới khi trúng hoặc `lo > hi`.

## 6. Số vòng nhiều nhất với 500 tuyến

- Tối đa 9 vòng ($\lfloor \log_2 500 \rfloor + 1 = 9$, vì $2^8 = 256 \le 500 < 512 = 2^9$).

## 7. Độ phức tạp

- Thời gian: $O(\log n)$, bộ nhớ phụ: $O(1)$.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `find_route([], "Q1-01")` | `None` | `None` |
| `find_route(["Q1-01"], "AA-00")` | `None` | `None` |
| `find_route(["Q1-01"], "ZZ-99")` | `None` | `None` |
| `find_route(["Q1-01", "Q1-07"], "Q1-01")` | `0` | `0` |
| `find_route(["Q1-01", "Q1-07"], "Q1-07")` | `1` | `1` |
| `find_route(ROUTES, "BT-02")` | `0` | `0` |
| `find_route(ROUTES, "TD-11")` | `5` | `5` |
| `find_route(ROUTES, "Q2-04")` | `None` | `None` |