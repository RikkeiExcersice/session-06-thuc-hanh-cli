# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem danh sách đơn** | Lựa chọn menu `"1"` (`str`) | In từng dòng `<i>. <mã> \| <trạng thái> \| <tiền>` (ví dụ `1. PC1001 \| MOI \| 120.000đ`), dòng cuối `Tổng: <n> đơn` | **Bẫy 3 (rỗng):** In `Chưa có đơn nào.` |
| **2. Nhận đơn** | Lựa chọn `"2"`; mã đơn (`str`, dạng `PC` + 4 chữ số, không phân biệt hoa/thường, bỏ khoảng trắng đầu/cuối); số tiền (`str` biểu diễn số nguyên dương) | Thêm `[<MÃ>, "MOI", <tiền>]` vào cuối danh sách; in `Đã nhận đơn <MÃ> (<tiền định dạng>).` | **Bẫy 5 (nhập sai):**<br>- Mã sai dạng: `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`<br>- Số tiền không phải số nguyên dương (`0`, âm, chữ, rỗng): `Lỗi: Số tiền phải là số nguyên dương` |
| **3. Hủy đơn** | Lựa chọn `"3"`; mã đơn (`str`, chuẩn hóa bỏ khoảng trắng và viết hoa) | Đổi trạng thái mọi đơn cùng mã đang `"MOI"` sang `"HUY"`; in `Đã hủy <k> đơn.` | **Bẫy 5 (nhập sai):** Mã không tồn tại hoặc tất cả đơn mã đó đã `"HUY"` → `Lỗi: Không có đơn <MÃ> đang chờ` |
| **4.1. Bỏ đơn hủy** (`drop_cancelled`) | Lựa chọn `"4"` → thao tác `"1"` (`str`) | Dồn đơn `"MOI"` lên đầu tại chỗ và cắt đuôi 1 lần; in `Đã bỏ <k> đơn hủy. Còn <n> đơn.` | **Bẫy 1 (giữ thứ tự):** Đơn `"MOI"` giữ nguyên thứ tự nhận.<br>**Bẫy 3 (rỗng / không có đơn hủy):** Không lỗi, in `Đã bỏ 0 đơn hủy. Còn <n> đơn.`<br>**Bẫy 4 (200.000 đơn):** Bỏ 100.000 đơn hủy trong < 2 giây. |
| **4.2. Gộp đơn trùng liền nhau** (`merge_duplicates`) | Lựa chọn `"4"` → thao tác `"2"` (`str`) | Gộp tại chỗ các đơn cùng mã đứng liền nhau (giữ đơn đầu nhóm); in `Đã gộp <k> đơn trùng. Còn <n> đơn.` | **Bẫy 2 (không liền nhau):** `A, B, A` không gộp (`k = 0`).<br>**Bẫy 3 (rỗng / 1 đơn):** Không lỗi, `k = 0`. |
| **4.3. Đảo thứ tự** (`reverse_in_place`) | Lựa chọn `"4"` → thao tác `"3"` (`str`) | Đảo tại chỗ bằng 2 chỉ số đầu–cuối; in `Đã đảo thứ tự danh sách.` | **Bẫy 3 (rỗng / 1 đơn):** Không lỗi; danh sách giữ nguyên. |
| **Menu phụ sai** | Lựa chọn `"4"` → thao tác khác `1, 2, 3` (`str`) | — | **Bẫy 5:** In `Lựa chọn không hợp lệ.` và quay lại menu chính. |
| **5. Thoát** | Lựa chọn `"5"` (`str`) | In `Đã chốt danh sách đơn. Tạm biệt!` và kết thúc chương trình | — |
| **Menu chính sai** | Chuỗi khác `1..5` (`str`) | — | **Bẫy 5:** In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và lặp lại menu. |

## 2. Luồng chương trình

### Luồng chính (`main.py`)

```text
Khởi tạo orders = make_orders()
Lặp vô hạn:
    In menu chính (1..5)
    Đọc choice = input("Chọn chức năng (1-5): ").strip()
    Nếu choice == "1":
        Gọi show_orders(orders)
    Ngược lại nếu choice == "2":
        Đọc code, amount_text
        Thử gọi add_order(orders, code, amount_text) -> in xác nhận
        Nếu ValueError as e -> in "Lỗi: " + e
    Ngược lại nếu choice == "3":
        Đọc code
        Thử gọi cancel_order(orders, code) -> in "Đã hủy <k> đơn."
        Nếu ValueError as e -> in "Lỗi: " + e
    Ngược lại nếu choice == "4":
        In menu phụ (1, 2, 3) và đọc sub_choice
        Nếu "1": gọi drop_cancelled(orders), in kết quả
        Nếu "2": gọi merge_duplicates(orders), in kết quả
        Nếu "3": gọi reverse_in_place(orders), in kết quả
        Khác: in "Lựa chọn không hợp lệ."
    Ngược lại nếu choice == "5":
        In "Đã chốt danh sách đơn. Tạm biệt!" và thoát vòng lặp
    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

### Luồng các hàm dọn danh sách tại chỗ (`don_thuoc.py`)

- **`compact(orders)`**: Dùng hai chỉ số `read_idx` (duyệt từ `0` đến `len(orders) - 1`) và `write_idx = 0` (vị trí ghi đơn `"MOI"` tiếp theo). Khi `orders[read_idx][1] == "MOI"`, nếu `read_idx != write_idx` thì hoán đổi `orders[write_idx]` và `orders[read_idx]` (cộng `2` vào `assign_count`), sau đó tăng `write_idx += 1`. Trả về `(write_idx, assign_count)`.
- **`drop_cancelled(orders)`**: Gọi `kept_count, _ = compact(orders)`, tính `removed_count = len(orders) - kept_count`, cắt phần đuôi một lần bằng `del orders[kept_count:]`, trả về `removed_count`.
- **`merge_duplicates(orders)`**: Nếu rỗng trả về `0`. Đặt `write_idx = 1`. Duyệt `read_idx` từ `1` đến `len(orders) - 1`: nếu `orders[read_idx][0] != orders[write_idx - 1][0]` thì gán `orders[write_idx] = orders[read_idx]` (khi `read_idx != write_idx`) và tăng `write_idx += 1`. Cuối cùng cắt đuôi một lần bằng `del orders[write_idx:]` và trả về số đơn đã bỏ.
- **`reverse_in_place(orders)`**: Đặt `left_idx = 0`, `right_idx = len(orders) - 1`. Khi `left_idx < right_idx`, hoán đổi `orders[left_idx]` và `orders[right_idx]`, tăng `left_idx += 1`, giảm `right_idx -= 1`.

## 3. Chạy tay compact

Danh sách mẫu ban đầu (9 đơn):
- `0`: `PC1001` (`MOI`)
- `1`: `PC1002` (`HUY`)
- `2`: `PC1003` (`MOI`)
- `3`: `PC1003` (`MOI`)
- `4`: `PC1004` (`HUY`)
- `5`: `PC1005` (`MOI`)
- `6`: `PC1005` (`MOI`)
- `7`: `PC1005` (`MOI`)
- `8`: `PC1006` (`MOI`)

Khởi đầu: `write_idx = 0`, `assign_count = 0`. Mỗi phép hoán đổi `orders[write_idx], orders[read_idx] = orders[read_idx], orders[write_idx]` tính là **2 lần gán** phần tử vào list.

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| (khởi đầu) | 0 | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | 0 |
| 0 (`PC1001`, MOI) | 1 (không đổi vì `0 == 0`) | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | 0 |
| 1 (`PC1002`, HUY) | 1 (bỏ qua) | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | 0 |
| 2 (`PC1003`, MOI) | 2 (đổi vị trí 1 ↔ 2) | `[PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | 2 |
| 3 (`PC1003`, MOI) | 3 (đổi vị trí 2 ↔ 3) | `[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006]` | 4 |
| 4 (`PC1004`, HUY) | 3 (bỏ qua) | `[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006]` | 4 |
| 5 (`PC1005`, MOI) | 4 (đổi vị trí 3 ↔ 5) | `[PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006]` | 6 |
| 6 (`PC1005`, MOI) | 5 (đổi vị trí 4 ↔ 6) | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006]` | 8 |
| 7 (`PC1005`, MOI) | 6 (đổi vị trí 5 ↔ 7) | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006]` | 10 |
| 8 (`PC1006`, MOI) | 7 (đổi vị trí 6 ↔ 8) | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004]` | 12 |

**Kết quả sau khi kết thúc:** `compact` trả về `(7, 12)`. 7 đơn `"MOI"` ở đầu giữ nguyên đúng thứ tự nhận (`PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006`), 2 đơn `"HUY"` (`PC1002, PC1004`) được đẩy về cuối, tổng cộng 12 lần gán.

## 4. remove trong vòng lặp và dồn tại chỗ

Giả sử danh sách có $n$ đơn, trong đó có $k$ đơn hủy (ví dụ trường hợp kiểm thử $n = 200.000$ và $k = 100.000$ xen kẽ).

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| `remove` trong vòng lặp | Mỗi lần `remove` ở vị trí $i$ phải tìm tuyến tính từ đầu danh sách và dịch toàn bộ các phần tử đứng sau sang trái 1 ô. Với $k$ lần xóa, tổng số phần tử bị dịch cỡ $\sum_{j=1}^{k} (n - j) \approx k \cdot n - \frac{k^2}{2}$ (với $n = 200.000, k = 100.000$ là khoảng $1,5 \times 10^{10}$ lượt dịch). | $O(n \cdot k)$, trường hợp xấu nhất ($k \approx n/2$) là **$O(n^2)$** |
| Dồn tại chỗ (`compact` + `del orders[k:]`) | Duyệt đúng 1 lượt qua $n$ phần tử; mỗi đơn `"MOI"` đứng sau đơn `"HUY"` chỉ hoán đổi tối đa 1 lần (tối đa $2n$ phép gán, không dịch dãy phía sau). Với $n = 200.000$, chỉ khoảng $\le 200.000$ phép gán. | **$O(n)$** thời gian, **$O(1)$** bộ nhớ phụ |

**Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được?**

- Trong Python, `list` là mảng động lưu các con trỏ liên tiếp trong bộ nhớ. Khi xóa một đoạn ở giữa mảng, Python phải dịch toàn bộ các phần tử phía sau lên để lấp chỗ trống.
- Tuy nhiên, sau bước `compact`, toàn bộ các đơn `"HUY"` đã nằm gọn ở **phần đuôi** `orders[k:]`, tức là **không còn phần tử nào đứng sau đoạn bị xóa**.
- Do đó, `del orders[k:]` không cần dịch chuyển bất kỳ phần tử nào; Python chỉ giải phóng tham chiếu của $n - k$ phần tử ở cuối và cập nhật lại kích thước danh sách trong **một lần duy nhất** với chi phí $O(n - k) \le O(n)$. Kết hợp với bước dồn $O(n)$, tổng độ phức tạp của cả hàm `drop_cancelled` vẫn giữ nguyên là **$O(n)$** và chạy rất nhanh ngay cả với 200.000 đơn.
