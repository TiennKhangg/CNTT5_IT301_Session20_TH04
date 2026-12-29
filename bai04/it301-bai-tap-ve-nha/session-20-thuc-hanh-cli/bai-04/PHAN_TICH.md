# Phân tích và thiết kế: cước taxi Vinasun

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bảng cước | Không có (chọn `1`) | Danh sách 4 bậc cước theo loại xe đang chọn (`Bậc 1 (đến 1.0 km): ...`) | Không có |
| 2. Chọn loại xe | Chuỗi loại xe (`"4"` hoặc `"7"`) | `Đang tính cho xe 4 chỗ` hoặc `Đang tính cho xe 7 chỗ` | `Lỗi: Loại xe phải là 4 hoặc 7` |
| 3. Tính cước một chuyến | Chuỗi quãng đường (`"12.5"`, `"10"`, ...) | `<quãng đường> \| bậc <1-4> \| <cước>` (vd: `12.5 km \| bậc 3 \| 188.200đ`) | `Lỗi: Quãng đường phải từ 0.1 đến 999.9 km, tối đa một chữ số thập phân` |
| 4. Tính cước nhiều chuyến | Chuỗi các chuyến cách nhau bởi `;` (`"12.5; 0.8; 31"`) | Từng dòng `<quãng đường> \| bậc <1-4> \| <cước>` và `Tổng <n> chuyến: <tổng cước>` | `Lỗi: Chưa nhập chuyến nào` hoặc `Lỗi: Chuyến thứ <k>: <lỗi>` |
| 5. Thoát | Chọn `5` | `Tạm biệt!` và kết thúc chương trình | Lựa chọn ngoài `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ

- Chương trình khởi tạo mặc định loại xe là `"4"` (`xe 4 chỗ`).
- Vòng lặp `while True` hiển thị menu kèm tên loại xe hiện tại ở tiêu đề, đọc lựa chọn `1..5`:
  - `1`: Gọi `show_table(car)` in bảng giá 4 bậc.
  - `2`: Đọc input, gọi `check_car()` để kiểm tra và cập nhật biến `car`.
  - `3`: Đọc input, gọi `parse_km()` $\to$ `tier_of()` $\to$ `fare()`, in kết quả.
  - `4`: Đọc input, gọi `many_trips(car, text)` để tách và tính toàn bộ danh sách chuyến (nếu có 1 chuyến sai sẽ dừng và báo lỗi kèm số thứ tự chuyến), sau đó in từng chuyến và tổng tiền.
  - `5`: In `Tạm biệt!` và `break` khỏi vòng lặp.
- Mọi lỗi `ValueError` từ các hàm nghiệp vụ đều được bắt tại `main()` và in theo định dạng `Lỗi: <thông báo>`.

## 3. `bisect_left` hay `bisect_right`: bảng bậc

Ta lưu ngưỡng các bậc theo đơn vị `0,1 km` là `LIMITS = [10, 100, 300]` (tương ứng `1.0 km`, `10.0 km`, `30.0 km`). Quy ước của đề bài: **ngưỡng thuộc bậc dưới** ("đến 10 km" bao gồm cả `10.0 km`).

- Dùng `bisect_left(LIMITS, tenths)`: trả về chỉ số đầu tiên sao cho các phần tử bên trái đều `< tenths`.
  - Với `tenths = 10`: `bisect_left([10, 100, 300], 10)` $\to$ `0` (Bậc 1).
  - Với `tenths = 11`: `bisect_left([10, 100, 300], 11)` $\to$ `1` (Bậc 2).
  - Với `tenths = 100`: `bisect_left([10, 100, 300], 100)` $\to$ `1` (Bậc 2).
  - Với `tenths = 101`: `bisect_left([10, 100, 300], 101)` $\to$ `2` (Bậc 3).
  - Với `tenths = 300`: `bisect_left([10, 100, 300], 300)` $\to$ `2` (Bậc 3).
  - Với `tenths = 301`: `bisect_left([10, 100, 300], 301)` $\to$ `3` (Bậc 4).
- Nếu dùng `bisect_right`, tại `tenths = 10` sẽ trả về `1` (nhảy sang Bậc 2), sai quy ước "đến 1.0 km". Do đó **bắt buộc dùng `bisect_left`**.

## 4. Cước lũy tiến: giải thuật, chạy tay 12.5 km

**Giải thuật:**
- Biểu diễn quãng đường bằng số nguyên `tenths` (đơn vị `0,1 km`) để tránh sai số dấu phẩy động.
- Duyệt qua từng bậc $k$ với ngưỡng trên `limit` trong `LIMITS` (và phần dư trên `30.0 km` ở bậc cuối):
  - Nếu `tenths <= low`: dừng sớm.
  - Phần quãng đường nằm trong bậc $k$: `d = min(tenths, limit) - low`.
  - Tiền bậc $k$: `d * rates[k] // 10` (vì `rates[k]` là đồng/km, còn `d` tính theo `0,1 km`).
  - Cập nhật `low = limit`.

**Chạy tay với `12.5 km` (`tenths = 125`), xe 4 chỗ (`RATES["4"] = [12000, 15800, 13600, 11000]`):**
1. Bậc 1 (`0` đến `10`, giá `12.000đ/km`):
   `d = min(125, 10) - 0 = 10` (1.0 km) $\to$ `10 * 12000 // 10 = 12.000đ`. `low = 10`.
2. Bậc 2 (`10` đến `100`, giá `15.800đ/km`):
   `d = min(125, 100) - 10 = 90` (9.0 km) $\to$ `90 * 15800 // 10 = 142.200đ`. `low = 100`.
3. Bậc 3 (`100` đến `300`, giá `13.600đ/km`):
   `d = min(125, 300) - 100 = 25` (2.5 km) $\to$ `25 * 13600 // 10 = 34.000đ`. `low = 300`.
4. `tenths = 125 <= low (300)` $\to$ không có phần vượt bậc 4.
5. **Tổng cước:** `12.000 + 142.200 + 34.000 = 188.200đ`.

## 5. Thêm bậc mới; Big-O

- **Thêm bậc mới:** Chỉ cần thêm ngưỡng mới vào `LIMITS` (giữ thứ tự tăng dần) và thêm đơn giá tương ứng vào `RATES["4"]`, `RATES["7"]`. Các hàm `tier_of` và `fare` tự động hoạt động theo dữ liệu mới mà không cần sửa logic.
- **Độ phức tạp (Big-O):** Với $B$ là số bậc ($B = 4$):
  - `tier_of(tenths)`: dùng `bisect_left` nên có độ phức tạp $O(\log B)$ (với $B$ cố định là $O(1)$).
  - `fare(car, tenths)`: duyệt tối đa $B$ bậc nên có độ phức tạp $O(B)$ (cố định là $O(1)$).
  - `many_trips(car, text)` với $n$ chuyến: mỗi chuyến xử lý trong $O(1)$, tổng độ phức tạp là $O(n)$ thời gian và $O(n)$ bộ nhớ (đáp ứng tốt 100.000 chuyến dưới 2 giây).
