# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ            | Thông báo trong các bẫy                                                        |
| --------- | ------------------- | ----------------------------------- | ------------------------------------------------------------------------------ |
| 1         | Không có            | Hiển thị danh sách và tổng tiền thu | Nếu danh sách rỗng, thông báo danh sách trống                                  |
| 2         | String              | Hiển thị đơn vừa điền               | Thông báo lỗi nếu mã trống, mã trùng, tên trống, quận trống, tiền không hợp lệ |
| 3         | String              | Hiển thị đơn vừa tra cứu            | Thông báo không tìm thấy đơn nếu không tìm thấy                                |
| 4         | String              | Hiển thị tên quận có bao nhiêu đơn  | Thông báo không có tên quận nếu tên quận sai                                   |
| Menu      | int                 | Hiển thị menu các chức năng         | Không có                                                                       |

## 2. Luồng chương trình

Bước 1: Khởi tạo danh sách đơn hàng

Bước 2: Hiển thị menu chức năng

Bước 3: Nhập lựa chọn từ bàn phím

Bước 4: Kiểm tra lựa chọn:

-Chọn 1: Hiển thị danh sách đơn và tổng tiền thu hộ

-Chọn 2: Nhập thông tin và thêm đơn mới

-Chọn 3: Nhập mã đơn và tìm kiếm

-Chọn 4: Nhập tên quận và đếm số đơn

-Chọn 5: Thoát chương trình

Bước 5: Nếu nhập sai thông báo lỗi và hiển thị lại menu

Bước 6: Tiếp tục lặp lại cho đến khi người dùng chọn thoát

## 3. Số lần so sánh của tra cứu

| Trường hợp  | 5 đơn mẫu | n đơn |
| ----------- | --------- | ----- |
| Mã ở đầu    | 1 lần     | 1 lần |
| Mã ở cuối   | 5 lần     | n lần |
| Mã không có | 5 lần     | n lần |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do                                                    |
| --------- | --------------- | -------------------------------------------------------- |
| 1         | O(n)            | Duyệt qua danh sách để hiện thị và tính tổng tiền        |
| 2         | O(n)            | Kiểm tra mã đơn có bị trùng hay không trước khi thêm     |
| 3         | O(n)            | Kiểm tra tất cả đơn hàng mới tìm được kết quả            |
| 4         | O(n)            | Duyệt toàn bộ danh sách để đếm số đơn thuộc quận cần tìm |
