# Phân tích và thiết kế: cước theo vùng và khối lượng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `table_error` | `limits: list[int]` (ngưỡng gam tăng dần), `fees: list[int]` (mức cước, dài hơn limits một phần tử) | `None` khi bảng hợp lệ (ngưỡng dương, tăng ngặt; `len(fees) == len(limits) + 1`) | Kiểm tra theo thứ tự: thiếu/thừa mức cước → `"số mức cước phải nhiều hơn số ngưỡng một"`; ngưỡng `<= 0` hoặc không tăng ngặt (trùng) → `"ngưỡng phải dương và tăng dần"` |
| `quote` | `zone: str` (tên vùng chưa chuẩn hóa), `weight: int` (gam), `tables: dict[str, (list[int], list[int])]` | `int` — cước của kiện | B1 sai vùng (sau `normalize`) → `"Vùng không hợp lệ: <vùng>"` (bẫy "hải đảo"); B2 `weight <= 0` → `"Khối lượng không hợp lệ: <weight>"` (bẫy 4); B3 bảng lỗi → `"Bảng cước lỗi (<vùng>): <lý do>"` và **không bao giờ trả số** (bẫy 3) |
| `quote_many` | `orders: list[(str, str, int)]` — (mã đơn, vùng, gam) | list chuỗi: mỗi đơn `"<mã> \| <vùng chuẩn hóa> \| <gam> g \| <cước>"`, dòng cuối `"Tổng cước: <tổng>"` (bẫy 1: đúng ngưỡng tính mức của ngưỡng đó) | Đơn lỗi in `"<mã> \| lỗi: <thông báo của quote>"`, **không cộng** vào tổng; list rỗng → chỉ `["Tổng cước: 0"]`; không sửa `tables` (bẫy 4) |

## 2. Chọn bisect_left hay bisect_right

Quy tắc công bố: chữ "đến" **gồm cả ngưỡng** — kiện đúng 500 g tính mức của ngưỡng 500 g. Vậy ngưỡng `L` phải rơi vào mức có chỉ số `i` với `limits[i] == L`. `bisect_left` trả chỉ số **đầu tiên `>= L`** → kiện đúng ngưỡng chọn chính mức của ngưỡng đó. `bisect_right` trả chỉ số **đầu tiên `> L`** → đẩy kiện đúng ngưỡng lên mức trên, sai theo công bố.

| Gam (liên tỉnh) | bisect_left | bisect_right | Cước đúng |
|---|---|---|---|
| 500 | chỉ số 0 → 32000 ✓ | chỉ số 1 → 37000 ✗ | 32000 (đúng ngưỡng 500) |
| 501 | chỉ số 1 → 37000 ✓ | chỉ số 1 → 37000 ✓ | 37000 (500 + 1 g) |
| 3000 | chỉ số 3 → 52000 ✓ | chỉ số 4 → 68000 ✗ | 52000 (đúng ngưỡng 3000) |
| 3001 | chỉ số 4 → 68000 ✓ | chỉ số 4 → 68000 ✓ | 68000 (3000 + 1 g) |

→ `bisect_left` khớp cả hai mốc gãy của Bẫy 1 ở mọi vùng.

## 3. Bảng lỗi [500, 500, 2000]

`limits = [500, 500, 2000]`, `fees = [22000, 27000, 33000, 45000]` (4 mức = 3 ngưỡng + 1 → phần kiểm tra số mức đạt; lỗi nằm ở ngưỡng trùng).

**700 g:** bisect_left trên `[500, 500, 2000]`:
- `lo=0, hi=3, mid=1`: `limits[1]=500 < 700` → `lo=2`
- `lo=2, hi=3, mid=2`: `limits[2]=2000 >= 700` → `hi=2` → trả **2**.

→ `fees[2] = 33000`. Tra **ra số bình thường** nhưng sai ý nghĩa: 700 g phải thuộc mức "trên 500 đến 1000 g" = 27000; ngưỡng 500 bị lặp hai lần khiến mức 27000 bị "chiếm chỗ" và mọi mức sau dịch chỉ số.

**500 g:**
- `lo=0, hi=3, mid=1`: `limits[1]=500 >= 500` → `hi=1`
- `lo=0, hi=1, mid=0`: `limits[0]=500 >= 500` → `hi=0` → trả **0** → `fees[0] = 22000`.

Vẫn ra số, nhưng bisect **im lặng chọn một trong hai ngưỡng trùng** mà không báo lỗi. **Kết luận:** bisect chỉ đoán trước `limits` tăng ngặt; vi phạm tiền đề thì nó vẫn trả chỉ số hợp lệ nhưng sai ý nghĩa nghiệp vụ. Vì vậy `quote` phải gọi `table_error` **trước khi tra** — đây là vụ hàng nghìn đơn tính sai trong đề.

## 4. Thiết kế quote và lưu đồ

- **B1** — chuẩn hóa vùng: `zone = normalize(zone)`.
- **B2** — vùng không có trong `tables` → `"Vùng không hợp lệ: <zone>"`.
- **B3** — `weight <= 0` → `"Khối lượng không hợp lệ: <weight>"`.
- **B4** — `table_error(limits, fees)` khác `None` → `"Bảng cước lỗi (<zone>): <lý do>"` (không trả số từ bảng lỗi).
- **B5** — `index = bisect_left(limits, weight)` → trả `fees[index]`.

```
            ┌─────────────────────────────┐
            │   quote(zone, weight, tables)   │
            └──────────────┬──────────────┘
                           ▼
                zone = normalize(zone)                 (B1)
                           ▼
              zone có trong tables? ── Không ──► "Vùng không hợp lệ: zone"   (B2)
                           │ Có
                           ▼
                   weight > 0 ? ── Không ──► "Khối lượng không hợp lệ: weight"  (B3)
                           │ Có
                           ▼
        table_error(limits, fees) == None? ── Không ──► "Bảng cước lỗi (zone): lý do"  (B4)
                           │ Có
                           ▼
             i = bisect_left(limits, weight)                              (B5)
                           ▼
                     trả về fees[i]
```

Thứ tự B2 → B3 → B4 đúng yêu cầu: sai vùng, sai khối lượng được báo **trước** lỗi bảng, nên `quote("hải đảo", 800, TABLES)` báo vùng chứ không báo bảng.

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `quote("nội thành", 500, TABLES)` (bẫy 1: đúng ngưỡng) | `22000` | `22000` ✓ |
| `quote("liên tỉnh", 3001, TABLES)` (bẫy 1: ngưỡng + 1 g) | `68000` | `68000` ✓ |
| `quote(" LIÊN TỈNH ", 120, TABLES)` (bẫy 2: chuẩn hóa vùng) | `32000` | `32000` ✓ |
| `quote("hải đảo", 800, TABLES)` (bẫy 2: vùng lạ) | `"Vùng không hợp lệ: hải đảo"` | `"Vùng không hợp lệ: hải đảo"` ✓ |
| `quote("nội thành", 700, {"nội thành": ([500, 500, 2000], [22000, 27000, 33000, 45000])})` (bẫy 3: ngưỡng trùng) | `"Bảng cước lỗi (nội thành): ngưỡng phải dương và tăng dần"` | như mong đợi ✓ |
| `quote("nội thành", 700, {"nội thành": ([500, 1000], [22000, 27000])})` (bẫy 3: thiếu mức cước) | `"Bảng cước lỗi (nội thành): số mức cước phải nhiều hơn số ngưỡng một"` | như mong đợi ✓ |
| `quote("ngoại thành", 0, TABLES)` (bẫy 4: khối lượng 0) | `"Khối lượng không hợp lệ: 0"` | `"Khối lượng không hợp lệ: 0"` ✓ |
| `quote("ngoại thành", -5, TABLES)` (bẫy 4: khối lượng âm) | `"Khối lượng không hợp lệ: -5"` | `"Khối lượng không hợp lệ: -5"` ✓ |
| `quote_many([], TABLES)` (bẫy 4: list rỗng) | `["Tổng cước: 0"]` | `["Tổng cước: 0"]` ✓ |
| 100.000 đơn, 3 vùng, gam 1–8000 (bẫy 5) | tổng khớp công thức tham chiếu, < 2 giây | ✓ (~0,2 s, `pytest -q` 5 passed) |

Cột "Kết quả chạy thật" đối chiếu qua 5 test có sẵn trong `test_bang_cuoc_vung.py`.

## 6. Độ phức tạp và kiểm tra bảng một lần

- `table_error`: **O(k)** với k ngưỡng.
- `quote`: **O(k)** — tốn nhất là kiểm tra bảng; riêng tra `bisect_left` chỉ O(log k).
- `quote_many`: m đơn → **O(m·(log k + k))**; bảng hiện tại k ≤ 5 nên thực tế ~O(m·log k). Với m = 100.000: chạy ~0,2 giây, xa ngưỡng 2 giây.

**Kiểm tra bảng trong mỗi lần `quote` có làm chậm không?** Về lý thuyết O(k) mỗi đơn, nhưng k rất nhỏ (≤ 5) nên chi phí này không đáng kể so với việc tạo chuỗi kết quả — nghiệm chứng là test 100.000 đơn vẫn xa giới hạn. Nếu một ngày bảng dài (hàng chục ngưỡng) hoặc gọi `quote` lẻ tẻ nhiều lần, đề xuất **kiểm tra mỗi bảng một lần** bằng cache theo `id(tables)`:

```python
_checked = {}  # id(tables) -> {tên vùng: lý do lỗi hoặc None}, tính một lần cho cả batch

def tables_error_cached(tables):
    key = id(tables)
    if key not in _checked:
        _checked[key] = {z: table_error(l, f) for z, (l, f) in tables.items()}
    return _checked[key]
```

Cách này chuyển chi phí kiểm tra từ O(k) mỗi đơn xuống O(k) **một lần cho cả batch** — tương đương kiểm tra một lần trong `quote_many` trước vòng lặp rồi truyền kết quả xuống. Lưu ý khi cache theo `id`: phải gỡ mục khi bảng bị thay đổi/garbage-collect; phương án an toàn nhất vẫn là kiểm tra trong `quote_many` một lần đầu batch và giữ kiểm tra trong `quote` cho lời gọi lẻ — thiết kế hiện tại chọn phương án này.
