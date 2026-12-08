# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1\. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| ----- | ----- | ----- | ----- |
| 1 | không |  | không |
| 2 | Interger, string | Thêm đơn thành công | Mã đơn đã tồn tại, tiền không âm, tên không để trống |
| 3 | Interger, string | Đơn tìm thấy | Đơn không tồn tại |
| 4 | string | In tên quận và số lượng đơn thuộc quận đó | `Quận không được để trống`. Không tìm thấy quận thì kết quả bằng 0\. |
| Menu |  |  |  |

## 2\. Luồng chương trình:

Khởi tạo danh sách đơn hàng bằng hàm `make_orders()`.

Hiển thị menu gồm 5 chức năng.

Nhận lựa chọn của người dùng từ bàn phím.

Kiểm tra lựa chọn:

Chọn 1: Gọi `show_orders()` để hiển thị danh sách đơn và tổng tiền thu hộ.

Chọn 2: Gọi `add_menu()` để nhập thông tin, kiểm tra dữ liệu và thêm đơn mới nếu hợp lệ.

Chọn 3: Gọi `find_menu()` để tìm đơn theo mã và đếm số lần so sánh.

Chọn 4: Gọi `district_menu()` để đếm số đơn theo quận.

Chọn 5: In thông báo `Đã lưu ca làm việc. Tạm biệt!` và kết thúc chương trình.

Trường hợp khác: In thông báo lựa chọn không hợp lệ và yêu cầu nhập lại.

Sau khi thực hiện chức năng 1, 2, 3 hoặc 4, quay lại menu chính.

Tiếp tục lặp cho đến khi người dùng chọn chức năng 5\.

## 3\. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
| ----- | ----- | ----- |
| Mã ở đầu | 1 lần | 1lând |
| Mã ở cuối | 5 laanf | N lần |
| Mã không có | 5 lần | N lần |

## 4\. Big-O

| Chức năng | Big-O thời gian | Lý do |
| ----- | ----- | ----- |
| 1.xem danh sách và tổng tiền | 0(n) | Duyệt toàn bộ danh sách để in thông tin từng đơn và tính tổng tiền thu hộ. |
| [2.th](http://2.th)êm đơn | 0(n) | Phải duyệt danh sách để kiểm tra mã đơn có bị trùng hay không trước khi thêm. |
| 3.tra cứu đơn | o(n) | Sử dụng tìm kiếm tuyến tính, trong trường hợp xấu nhất phải so sánh với tất cả n đơn. |
| 4\. Đếm đơn theo quận | o(n) | Phải duyệt toàn bộ danh sách để kiểm tra và đếm các đơn thuộc quận cần tìm. |

