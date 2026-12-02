# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | Lựa chọn `1` hoặc `2` (`str`) | Danh sách đánh số `1..n` theo bảng gốc (`1`) hoặc doanh số giảm dần (`2`) | Bảng rỗng: `Chưa có nhân viên nào.`<br>Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 2 (2 thao tác) | Thao tác `1`/`2`, mã NV (`str`), doanh số (`str`) | Cộng doanh số: `Đã cập nhật: <mã> \| <tên> \| <ds> triệu`<br>Xóa NV: `Đã xóa <mã> - <tên>. Còn <k> nhân viên.` | Mã sai: `Lỗi: Không có nhân viên <MÃ>`<br>Doanh số sai: `Lỗi: Doanh số phải là số nguyên dương`<br>Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 3 | Không nhập thêm | `Cao nhất: ...`<br>`Thấp nhất: ...` (bằng nhau lấy người trước) | Bảng rỗng: `Chưa có nhân viên nào.` |
| 4 (2 thống kê) | Thống kê `1`/`2`, ngưỡng KPI (`str`) | KPI: `Đạt KPI <ngưỡng> triệu: <đạt>/<tổng> nhân viên.`<br>Trung bình: `Doanh số trung bình: <x,y> triệu.` | Ngưỡng sai: `Lỗi: Ngưỡng KPI phải là số nguyên dương`<br>Trung bình khi bảng rỗng: `Chưa có nhân viên nào.`<br>Menu phụ sai: `Lựa chọn không hợp lệ.` |
| Menu chính, menu phụ | Lựa chọn `1-5` ở menu chính; `1-2` ở menu phụ | Mở chức năng tương ứng; chọn `5` in `Đã chốt bảng doanh số. Tạm biệt!` và thoát | Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`<br>Menu phụ sai: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Khởi tạo `staff = make_staff()`, lặp `show_menu()` và đọc lựa chọn `1-5`.
2. Chọn `1`: nếu `staff` rỗng in `Chưa có nhân viên nào.`; nếu `1` in `staff`, nếu `2` in `ranking(staff)`, khác in `Lựa chọn không hợp lệ.`.
3. Chọn `2`: nếu `1` tìm mã và cộng số dương (bắt `ValueError` in `Lỗi: ...`, giữ nguyên bảng); nếu `2` tìm và xóa nhân viên (bắt `ValueError` in `Lỗi: ...`); khác in `Lựa chọn không hợp lệ.`.
4. Chọn `3`: nếu `staff` rỗng in `Chưa có nhân viên nào.`; ngược lại gọi `best_and_worst(staff)` và in hai dòng cao nhất/thấp nhất.
5. Chọn `4`: nếu `1` kiểm tra ngưỡng dương và đếm `>= ngưỡng` (bắt `ValueError` in `Lỗi: ...`); nếu `2` tính trung bình (nếu rỗng in `Chưa có nhân viên nào.`, tránh chia `0`, định dạng 1 chữ số thập phân dùng dấu phẩy); khác in `Lựa chọn không hợp lệ.`.
6. Chọn `5`: in `Đã chốt bảng doanh số. Tạm biệt!` và kết thúc vòng lặp; lựa chọn khác ở menu chính in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Xếp hạng: sort() hay sorted()

- `list.sort()` sắp xếp **tại chỗ (in-place)**, làm thay đổi trực tiếp thứ tự của `staff` ban đầu, trả về `None`.
- `sorted()` trả về **list mới**, giữ nguyên thứ tự của `staff` gốc, dùng thuật toán Timsort ổn định nên các phần tử bằng nhau giữ nguyên thứ tự xuất hiện.
- **Chọn `sorted()`**: bảng gốc dùng để chấm công không được đổi thứ tự khi xem xếp hạng, và cần giữ thứ tự gốc khi doanh số bằng nhau (`NV02` trước `NV04`).

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | $O(n)$ | $O(1)$ |
| Sắp xếp rồi lấy đầu, cuối | $O(n \log n)$ | $O(n)$ |

Tìm trong một lượt duyệt nhanh hơn ($O(n)$ so với $O(n \log n)$ trên tập dữ liệu hàng trăm nghìn nhân viên), tốn bộ nhớ phụ hằng số $O(1)$ và dễ kiểm soát điều kiện lấy người đứng trước khi bằng nhau (`>` và `<` nghiêm ngặt).