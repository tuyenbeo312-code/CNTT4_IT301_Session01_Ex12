# Phân tích và thiết kế: ước lượng thời gian chạy báo cáo đêm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `normalize(complexity)` | `complexity` (`str`) | Chuỗi dạng chuẩn trong `SUPPORTED` (`str`) | Bẫy: bẫy 1 trả về dạng chuẩn; bẫy 2 trả về None |
| `estimate_steps(complexity, n)` | `complexity` (`str`), `n` (`int`) | Số bước ước lượng (`int`, luôn >= 1) | Bẫy: bẫy 1 chuẩn hóa rồi tính; bẫy 2, 4 (n <= 0) trả về None; bẫy 3 (n = 1) trả về 1; bẫy 5 trả về int chính xác |
| `growth_ratio(complexity, n1, n2)` | `complexity` (`str`), `n1` (`int`), `n2` (`int`) | Tỉ lệ `steps(n2) / steps(n1)` làm tròn 1 chữ số thập phân (`float`) | Bẫy 2 & 4 (một trong hai ước lượng là `None`): `None` |
| `fits_window(complexity, n, steps_per_second, seconds)` | `complexity` (`str`), `n` (`int`), `steps_per_second` (`int`), `seconds` (`int`) | Chuỗi thông báo `"Kịp: ..."` hoặc `"Không kịp: ..."` (`str`) | Bẫy: bẫy 1, 3, 5 tính bình thường; bẫy 2 trả về "Không hỗ trợ độ phức tạp <strip>."; bẫy 4 trả về "Số lượng dữ liệu phải lớn hơn 0." |

## 2. Các bước chuẩn hóa

| Cách viết | Sau bước 1 | Sau bước 2 | ... | Kết quả |
|---|---|---|---|---|
| " o(log N) " | "o(logN)" | "o(logn)" | "O(logn)" | "O(log n)" |
| "O( n log n )" | "O(nlogn)" | "O(nlogn)" | "O(nlogn)" | "O(n log n)" |
| "O(n²)" | "O(n²)" | "O(n^2)" | "O(n^2)" | "O(n^2)" |

Thứ tự các bước biến đổi trong `normalize(complexity)`:
- Bước 1: Bỏ toàn bộ khoảng trắng trong chuỗi.
- Bước 2: Thay `²` thành `^2` và đổi `N` thành `n`.
- Bước 3 (`...`): Nếu chuỗi bắt đầu bằng `o(`, đổi chữ `o` đầu thành `O`.
- Bước 4 (Kết quả): Tra bảng ánh xạ từ dạng bỏ khoảng trắng sang dạng chuẩn trong `SUPPORTED` (nếu không khớp thì trả về `None`).

## 3. Mã giả của estimate_steps; vì sao dùng halvings

Hàm làm 3 việc theo thứ tự: **(1) kiểm tra đầu vào**, **(2) chọn công thức theo độ phức tạp**, **(3) chốt tối thiểu 1 bước**.

```text
hàm estimate_steps(complexity, n):
    # 1. Chuẩn hóa và chặn đầu vào không hợp lệ
    standard = normalize(complexity)
    nếu standard là None hoặc n <= 0:
        trả về None

    # 2. Tính số bước theo bảng công thức
    nếu standard là "O(1)":       steps = 1
    nếu standard là "O(log n)":   steps = halvings(n)
    nếu standard là "O(n)":       steps = n
    nếu standard là "O(n log n)": steps = n * halvings(n)
    nếu standard là "O(n^2)":     steps = n * n

    # 3. Đảm bảo ít nhất 1 bước (tránh ra 0 khi n = 1)
    nếu steps < 1:
        trả về 1
    trả về steps
```

**Vì sao dùng `halvings` thay vì tự tính `math.log`?**
- **Đếm đúng số bước nguyên:** `halvings(n)` dùng phép chia nguyên `n // 2` đến khi còn 1 nên luôn ra số nguyên khớp với bảng Lesson 02 (ví dụ `n = 1.000.000` cho đúng `19` bước, còn `math.log2(1000000)` lại ra số thập phân `19.93...`).
- **Không bị sai số khi `n` lớn:** Số nguyên (`int`) trong Python chính xác tuyệt đối với số rất lớn, còn số thực (`float`) từ `math.log` dễ bị lệch khi nhân với `n`.
- **Tái sử dụng hàm có sẵn:** Đề bài đã cung cấp `halvings(n)` dùng chung cho cả `O(log n)` và `O(n log n)`, giúp code gọn và đồng nhất.

## 4. growth_ratio của O(n) và O(log n)

O(n): số bước bằng n nên steps(n2) / steps(n1) = n2 / n1.
O(log n): n tăng gấp đôi mới thêm 1 bước, nên n tăng gấp 10 (1.000 → 10.000) chỉ tăng từ 9 lên 13 bước (13 / 9 ≈ 1.4), rất gần 1.

## 5. Độ phức tạp

| Hàm | Thời gian | Lý do |
|---|---|---|
| `halvings` | `O(log n)` | Vòng lặp `while n > 1` chia đôi `n` ở mỗi lượt, nên chạy tối đa `⌊log₂(n)⌋` lượt. |
| `estimate_steps` | `O(log n)` | `normalize` chạy `O(1)` vì chuỗi độ phức tạp ngắn cố định; các nhánh `O(1)`, `O(n)`, `O(n^2)` chỉ tính công thức trong `O(1)`; nhánh `O(log n)` và `O(n log n)` gọi `halvings(n)` tốn `O(log n)`. |

**Vì sao công cụ ước lượng `O(n²)` với `n = 2.000.000` vẫn chạy tức thì:**

Vì hàm `estimate_steps` chỉ thực hiện **một phép nhân duy nhất** `n * n` (độ phức tạp `O(1)`), chứ không chạy vòng lặp lồng nhau `n² = 4.000.000.000.000` lần.