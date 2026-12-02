# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả khi hợp lệ | Trường hợp đặc biệt / thông báo lỗi |
|---|---|---|---|
| 1. Xem bảng | Chọn `1` theo thứ tự bảng hoặc `2` xếp hạng | In từng nhân viên kèm số thứ tự; lựa chọn 2 in doanh số giảm dần, người bằng doanh số giữ thứ tự ban đầu | Bảng rỗng: `Chưa có nhân viên nào.`; lựa chọn menu phụ khác 1/2: `Lựa chọn không hợp lệ.` và hỏi lại. Bảng gốc không bị thay đổi khi xếp hạng. |
| 2. Cập nhật – cộng doanh số | Chọn thao tác 1, nhập mã nhân viên và doanh số đơn mới | Cộng số nguyên dương vào doanh số hiện tại; in `Đã cập nhật: <mã> | <tên> | <doanh số> triệu` | Không có mã: `Lỗi: Không có nhân viên <MÃ>`; doanh số không phải số nguyên dương (0, số âm, số thập phân, chữ hoặc để trống): `Lỗi: Doanh số phải là số nguyên dương`. Bảng giữ nguyên khi lỗi. |
| 2. Cập nhật – xóa nhân viên | Chọn thao tác 2, nhập mã nhân viên | Xóa nhân viên và in `Đã xóa <mã> - <tên>. Còn <n> nhân viên.` | Không có mã: `Lỗi: Không có nhân viên <MÃ>`. Mã được bỏ khoảng trắng hai đầu và đổi sang chữ hoa trước khi tìm. |
| 3. Cao nhất và thấp nhất | Không có dữ liệu nhập | In hai dòng `Cao nhất: ...` và `Thấp nhất: ...`; nếu bằng doanh số thì giữ người xuất hiện trước | Bảng rỗng: `Chưa có nhân viên nào.` |
| 4. Thống kê – KPI | Chọn 1, nhập ngưỡng KPI | Đếm nhân viên có doanh số lớn hơn hoặc bằng ngưỡng; in `Đạt KPI <ngưỡng> triệu: <số đạt>/<tổng> nhân viên.` | Ngưỡng không phải số nguyên dương: `Lỗi: Ngưỡng KPI phải là số nguyên dương`. Bảng rỗng: `Chưa có nhân viên nào.` |
| 4. Thống kê – trung bình | Chọn 2 | Tính trung bình và in một chữ số thập phân, dùng dấu phẩy, ví dụ `Doanh số trung bình: 104,0 triệu.` | Bảng rỗng: `Chưa có nhân viên nào.`, không thực hiện phép chia cho 0. |
| Menu | Chọn chức năng chính 1–5 hoặc lựa chọn menu phụ | Gọi đúng chức năng; chọn 5 in `Đã chốt bảng doanh số. Tạm biệt!` và kết thúc | Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`; menu phụ sai: `Lựa chọn không hợp lệ.`. Chương trình hỏi lại. |

## 2. Luồng chương trình

1. Gọi `make_staff()` để tạo bảng làm việc là bản sao của dữ liệu mẫu.
2. Lặp menu chính cho đến khi người dùng chọn 5.
3. Nếu chọn xem bảng: nếu bảng rỗng thì thông báo; nếu không, hỏi cách xem. Cách 1 in trực tiếp bảng. Cách 2 gọi `ranking()` để nhận danh sách mới đã xếp hạng rồi in danh sách đó.
4. Nếu chọn cập nhật: hỏi thao tác. Cộng doanh số thì tìm nhân viên, kiểm tra số tiền trước, sau đó mới cộng. Xóa thì tìm nhân viên rồi xóa khỏi bảng. Bắt `ValueError` và in `Lỗi: ...`; không kết thúc chương trình.
5. Nếu chọn cao nhất/thấp nhất: gọi `best_and_worst()`. Hàm khởi tạo hai kết quả bằng phần tử đầu tiên, duyệt các phần tử còn lại đúng một lần và chỉ cập nhật khi gặp doanh số lớn hơn/nhỏ hơn nghiêm ngặt.
6. Nếu chọn thống kê: bảng rỗng thì thông báo. Nếu chọn KPI, kiểm tra ngưỡng rồi đếm nhân viên có doanh số `>=` ngưỡng. Nếu chọn trung bình, cộng doanh số và chia cho số nhân viên.
7. Mọi lựa chọn menu sai đều in thông báo tương ứng và tiếp tục vòng lặp. Chọn 5 thì in lời chào kết thúc.

Mã giả phần tìm đồng thời cao nhất và thấp nhất:

```text
nếu bảng rỗng:
    trả về (None, None)

cao_nhat = nhân viên đầu tiên
thap_nhat = nhân viên đầu tiên
với từng nhân viên còn lại trong bảng:
    nếu doanh số lớn hơn cao_nhat:
        cập nhật cao_nhat
    nếu doanh số nhỏ hơn thap_nhat:
        cập nhật thap_nhat
trả về (cao_nhat, thap_nhat)
```

## 3. Xếp hạng: `sort()` hay `sorted()`

- `list.sort()` sắp xếp trực tiếp list đang có và trả về `None`. Vì vậy, gọi `staff.sort(...)` sẽ làm thay đổi thứ tự bảng gốc. Điều này không phù hợp vì thứ tự bảng gốc được dùng để theo dõi/chấm công.
- `sorted(staff, ...)` tạo và trả về một list mới, không thay đổi thứ tự của `staff`. Cách này cần thêm bộ nhớ phụ O(n) cho danh sách kết quả.
- Bài làm chọn `sorted(staff, key=..., reverse=True)`: thời gian O(n log n), bộ nhớ phụ O(n), đồng thời giữ nguyên thứ tự bảng gốc. Tính ổn định của sắp xếp bảo đảm nhân viên có doanh số bằng nhau giữ thứ tự tương đối ban đầu (NV02 đứng trước NV04).

Có thể dùng `staff.copy()` rồi gọi `sort()` trên bản sao, nhưng vẫn phải tạo bản sao O(n); `sorted()` ngắn gọn và thể hiện rõ ý định tạo danh sách xếp hạng mới.

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ | Nhận xét |
|---|---|---|---|
| Một lượt duyệt | O(n) | O(1) | Chỉ giữ hai biến tham chiếu `best`, `worst`; mỗi nhân viên được xét một lần. Cập nhật bằng so sánh nghiêm ngặt nên khi bằng nhau, người đứng trước được giữ lại. |
| Sắp xếp rồi lấy đầu, cuối | O(n log n) | O(n) khi tạo danh sách mới bằng `sorted()` | Phải sắp xếp toàn bộ bảng dù chỉ cần hai kết quả; dùng thêm danh sách xếp hạng và tốn thời gian hơn. |

## 5. Độ phức tạp thời gian các chức năng

Gọi `n` là số nhân viên trong bảng.

| Chức năng / thao tác | Big-O thời gian | Lý do |
|---|---|---|
| Xem theo thứ tự bảng | O(n) | In lần lượt n nhân viên. |
| Xem xếp hạng | O(n log n) | Tạo danh sách xếp hạng bằng `sorted()`, sau đó in n dòng. |
| Tìm nhân viên theo mã | O(n) | Tìm tuần tự, trường hợp xấu nhất phải duyệt hết bảng. |
| Cộng doanh số | O(n) | Tìm mã O(n), phép cộng sau khi tìm thấy O(1). |
| Xóa nhân viên | O(n) | Tìm nhân viên và dịch các phần tử phía sau khi xóa trong list. |
| Cao nhất và thấp nhất | O(n) | Một vòng lặp qua bảng. |
| Đếm nhân viên đạt KPI | O(n) | Kiểm tra doanh số của từng nhân viên. |
| Tính doanh số trung bình | O(n) | Cộng doanh số của n nhân viên một lần rồi chia. |
