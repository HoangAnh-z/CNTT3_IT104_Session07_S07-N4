**1. khi chưa đặt thứ tự lớp cho `.overlay`, chuột phải vào tên phòng khám ở đầu trang, chọn Kiểm tra, phần tử được chọn là gì và vì sao?**

Phần tử được chọn là `<p class="site-name">`

**Lý do:** `header` đang có thuộc tính `position: sticky` và `z-index: 10`, còn `.overlay` chưa đặt `z-index` lớn hơn 10.  Vì vậy phần đầu trang vẫn nằm đè lên trên lớp phủ.

**2. Điểm tựa của nút "Đóng" là gì nếu bỏ `position` của `.dialog`?**

Điểm tựa là **lớp phủ `.overlay`**.