# Phân tích lỗi: danh sách phát Zing MP3

## 1. Danh sách sau từng lệnh add_last (mã hiện tại)

| Sau lệnh | Các node từ head | tail đang trỏ tới |
|---|---|---|
| add_last("ZM001") | ZM001 -> None | ZM001 |
| add_last("ZM002") | ZM001 -> ZM002 -> None | ZM001 |
| add_last("ZM003") | ZM001 -> ZM003 -> None | ZM001 |

Sau lệnh thứ hai add_last("ZM002"), con trỏ tail vẫn đang trỏ tới node ZM001.

## 2. Vì sao ZM002 biến mất?

Vì sau khi thêm ZM002 vào cuối, hàm add_last không cập nhật lại con trỏ self.tail sang node mới nên self.tail vẫn đứng yên tại ZM001. Khi gọi tiếp add_last("ZM003"), lệnh self.tail.next = node gán thẳng liên kết next của ZM001 sang node ZM003, làm đứt mất đường nối tới ZM002. Lúc này không còn node nào trong danh sách trỏ tới ZM002 nữa nên bài hát này bị biến mất.

## 3. Dòng lệnh cần thêm trong add_last, và thêm ở nhánh nào

Cần thêm dòng lệnh self.tail = node vào cuối nhánh else (ngay bên dưới dòng self.tail.next = node) để dời con trỏ tail sang node mới vừa nối vào cuối danh sách.

## 4. head và tail của morning sau add_first("ZM010")

Sau khi gọi morning.add_first("ZM010") trên danh sách rỗng, self.head trỏ tới node ZM010, còn self.tail vẫn mang giá trị None do hàm add_first cũ chưa cập nhật tail khi danh sách ban đầu trống.

## 5. Vì sao self.tail.next = node báo AttributeError?

Vì lúc đó self.tail đang là None (thuộc kiểu NoneType), mà đối tượng None thì không có thuộc tính next nên khi gọi tiếp morning.add_last("ZM011") và chạy tới dòng self.tail.next = node, Python lập tức báo lỗi AttributeError.

## 6. add_first cần làm thêm gì khi danh sách đang rỗng?

Khi danh sách đang rỗng (tức self.tail is None trước khi thêm), node mới chèn vào vừa là node đầu vừa là node cuối nên add_first cần gán thêm self.tail = node.

## 7. Vì sao số bài là 3? Phương thức nào quên tăng size?

Người nghe gọi tổng cộng 4 lệnh thêm bài (3 lần add_last và 1 lần add_first) nhưng số bài chỉ in ra là 3 vì phương thức add_first quên chưa tăng biến đếm self.size += 1.

## 8. Sau khi sửa, hai thao tác còn là O(1) không? Vì sao?

Sau khi sửa, cả hai thao tác add_first và add_last vẫn đạt độ phức tạp thời gian O(1). Lý do là cả hai đều chỉ thao tác trực tiếp thông qua hai con trỏ có sẵn self.head và self.tail với số bước gán cố định, không hề dùng vòng lặp để duyệt danh sách dù danh sách có chứa bao nhiêu bài hát.