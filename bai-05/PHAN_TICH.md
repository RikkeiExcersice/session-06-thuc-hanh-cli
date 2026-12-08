# Phân tích và thiết kế: sao kê MB Bank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem sao kê gần nhất** (`latest_first`) | Lựa chọn `"1"`; số giao dịch `k` (`str` chuyển thành `int > 0`) | In `k` giao dịch mới nhất trước, mỗi dòng `<mã> \| <nội dung> \| <+/-tiền>` (ví dụ `MB005 \| Tiền nhà \| -4.500.000đ`). Không làm đổi list lịch sử. | **Bẫy 1 (k ở biên):** `k > len(txs)` in toàn bộ lịch sử; lịch sử rỗng không in dòng nào.<br>**Bẫy 4 (300.000 giao dịch):** Hoàn thành trong < 1 giây.<br>**Bẫy 5 (k sai):** `k <= 0` hoặc không phải số nguyên → `Lỗi: Số giao dịch phải là số nguyên dương` |
| **2. Ghi giao dịch** (`add_tx`) | Lựa chọn `"2"`; nội dung (`str`, không rỗng sau `strip()`); số tiền (`str` biểu diễn số nguyên khác `0`, có thể có dấu `+` hoặc `-`) | Tự sinh mã `MB` + số thứ tự ít nhất 3 chữ số, thêm vào cuối lịch sử; in `Đã ghi <mã>: <+/-tiền>.` | **Bẫy 2 (dữ liệu sai, lịch sử giữ nguyên):**<br>- Nội dung trống/chỉ có khoảng trắng: `Lỗi: Nội dung không được để trống`<br>- Số tiền là `0`, `-0`, `1.5`, chữ, rỗng, chỉ có dấu `-`: `Lỗi: Số tiền phải là số nguyên khác 0 (âm là tiền ra)` |
| **3. Quan sát dung lượng list** (`capacity_steps`) | Lựa chọn `"3"`; số phần tử `n` (`str` chuyển thành `int` trong đoạn `1..100`) | In bảng `số phần tử \| getsizeof (byte)` và các mốc khi dung lượng đổi | **Bẫy 3:** Số đo lấy trực tiếp từ `sys.getsizeof` trên máy đang chạy.<br>**Bẫy 5 (n sai):** `n < 1`, `n > 100` hoặc không phải số nguyên → `Lỗi: Số phần tử phải là số nguyên từ 1 đến 100` |
| **4. Đo bản cũ và bản mới** (`benchmark`) | Lựa chọn `"4"` (`str`) | In bảng `n \| insert(0) (ms) \| đọc từ cuối (ms)` cho `n = 20000, 40000, 80000` | Không cần nhập thêm dữ liệu; đo trực tiếp trên `make_big_txs(n)`. |
| **5. Thoát** | Lựa chọn `"5"` (`str`) | In `Cảm ơn quý khách đã sử dụng MB Bank!` và kết thúc chương trình | — |
| **Menu chính sai** | Chuỗi khác `1..5` (`str`) | — | **Bẫy 5:** In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và lặp lại menu. |

## 2. Luồng chương trình

### Luồng chính (`main.py`)

```text
Khởi tạo txs = make_txs()
Lặp vô hạn:
    In menu chính (1..5)
    Đọc choice = input("Chọn chức năng (1-5): ").strip()
    Nếu choice == "1":
        Đọc k_text, kiểm tra số nguyên dương; sai thì in lỗi và lặp tiếp
        Gọi latest_first(txs, k) và in từng giao dịch theo định dạng
    Ngược lại nếu choice == "2":
        Đọc content và amount_text
        Thử gọi add_tx(txs, content, amount_text) -> in "Đã ghi <mã>: <tiền>."
        Nếu ValueError as e -> in "Lỗi: " + e
    Ngược lại nếu choice == "3":
        Đọc n_text, kiểm tra số nguyên từ 1 đến 100; sai thì in lỗi và lặp tiếp
        In tiêu đề bảng và các mốc từ capacity_steps(n)
    Ngược lại nếu choice == "4":
        In tiêu đề bảng và kết quả đo từ benchmark(SIZES)
    Ngược lại nếu choice == "5":
        In "Cảm ơn quý khách đã sử dụng MB Bank!" và thoát vòng lặp
    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

### Luồng các hàm nghiệp vụ (`sao_ke.py`)

- **`add_tx(txs, content, amount_text)`**: Chuẩn hóa `content.strip()`; nếu rỗng báo lỗi. Chuyển `amount_text.strip()` sang `int`; nếu lỗi hoặc bằng `0` báo lỗi. Tạo mã `f"MB{len(txs) + 1:03d}"`, nối `[mã, nội dung, số tiền]` vào cuối `txs` và trả về giao dịch vừa thêm.
- **`latest_first(txs, k)`**: Nếu `k <= 0` hoặc `txs` rỗng trả về `[]`. Tính `take_count = min(k, len(txs))`. Duyệt chỉ số ngược từ `len(txs) - 1` giảm dần về `len(txs) - take_count`, mỗi bước `result.append(txs[idx])`. Trả về `result`.
- **`capacity_steps(n)`**: Khởi tạo `data = []`, ghi mốc đầu `(0, sys.getsizeof(data))`. Lặp `n` lần: `data.append(0)`, nếu `sys.getsizeof(data)` thay đổi so với mốc gần nhất thì thêm `(len(data), sys.getsizeof(data))` vào kết quả.
- **`benchmark(sizes, number=3)`**: Với mỗi `n` trong `sizes`, sinh `txs = make_big_txs(n)`, dùng `timeit.timeit` đo thời gian trung bình (đổi sang mili-giây) của `statement_slow(txs)` và `latest_first(txs, n)`, trả về danh sách `(n, slow_ms, fast_ms)`.

## 3. insert(0) và đọc từ cuối

### Phân tích độ phức tạp

- **`statement_slow` dùng `insert(0, tx)`**: Khi chèn phần tử thứ $i$ (với $i = 0, 1, \dots, n - 1$) vào đầu danh sách đang có $i$ phần tử, Python phải dịch toàn bộ $i$ phần tử sang phải 1 vị trí.
  - Tổng số phần tử bị dịch:
    $$0 + 1 + 2 + \dots + (n - 1) = \frac{n(n - 1)}{2}$$
  - Độ phức tạp thời gian: **$O(n^2)$** (khi $n$ tăng gấp 2 lần, thời gian tăng xấp xỉ $2^2 = 4$ lần).
- **`latest_first` đọc theo chỉ số từ cuối và `append`**: Truy cập `txs[idx]` tốn $O(1)$, thêm vào cuối bằng `append` tốn $O(1)$ tính trung bình (amortized). Không phải dịch phần tử nào.
  - Độ phức tạp thời gian cho $k$ giao dịch (tối đa $n$): **$O(k)$**, khi lấy toàn bộ là **$O(n)$** (khi $n$ tăng gấp 2 lần, thời gian tăng xấp xỉ 2 lần).

### Số đo thực tế trên máy

Phiên bản Python, máy đo: **Python 3.11.3, Windows 10 AMD64 (64-bit, AMD64 Family 25), đo trung bình `number = 3`**.

| n | insert(0) (ms) | Đọc từ cuối (ms) |
|---|---|---|
| 20.000 | 95.3 | 1.71 |
| 40.000 | 400.3 | 3.60 |
| 80.000 | 1740.6 | 5.32 |

**Nhận xét khi `n` gấp đôi:**
- Với `insert(0)`: từ `20.000` → `40.000` tăng **4,20 lần** (`95.3 → 400.3 ms`); từ `40.000` → `80.000` tăng **4,35 lần** (`400.3 → 1740.6 ms`), khớp với hành vi bậc hai $O(n^2)$.
- Với đọc từ cuối + `append`: từ `20.000` → `40.000` tăng **2,11 lần** (`1.71 → 3.60 ms`); từ `40.000` → `80.000` tăng **1,48 lần** (`3.60 → 5.32 ms`), khớp với hành vi tuyến tính $O(n)$ và nhanh hơn bản cũ hơn **320 lần** tại `n = 80.000`.

## 4. Mốc dung lượng list (n = 40)

Số đo trên **Python 3.11.3 (64-bit, mỗi con trỏ phần tử chiếm 8 byte)**:

| Số phần tử | getsizeof (byte) | Tăng thêm |
|---|---|---|
| 0 | 56 | — (list rỗng) |
| 1 | 88 | +32 byte (+4 ô nhớ) |
| 5 | 120 | +32 byte (+4 ô nhớ) |
| 9 | 184 | +64 byte (+8 ô nhớ) |
| 17 | 248 | +64 byte (+8 ô nhớ) |
| 25 | 312 | +64 byte (+8 ô nhớ) |
| 33 | 376 | +64 byte (+8 ô nhớ) |

Các mốc cấp phát lại xảy ra ở các phần tử thứ **1, 5, 9, 17, 25, 33** (tương ứng sức chứa mảng tăng theo dãy `0 → 4 → 8 → 16 → 24 → 32 → 40` ô nhớ; hai lần đầu tăng 32 byte = 4 ô, các lần sau tăng 64 byte = 8 ô).

**Vì sao `append` tính trung bình vẫn nhanh:**
- Khi list hết chỗ, CPython không cấp phát thêm đúng 1 ô mà **cấp phát dư theo tỉ lệ** (khoảng thêm $\sim \frac{1}{8}$ kích thước hiện tại, tức cấp số nhân với list lớn).
- Nhờ cấp phát dư như vậy, sau một lần sao chép $m$ phần tử sang vùng nhớ mới, list sẽ có thêm hàng loạt ô trống liên tiếp để thực hiện nhiều phép `append` tiếp theo với chi phí $O(1)$ mà không cần cấp phát lại.
- Nếu chia tổng số lần sao chép cho tổng số phép `append` đã thực hiện (phân tích chi phí trung bình — *amortized analysis*), mỗi phần tử chỉ chịu một hằng số phép sao chép. Do đó chi phí trung bình của `append` là **$O(1)$**, giúp dựng danh sách $n$ phần tử chỉ tốn tổng cộng **$O(n)$**.
