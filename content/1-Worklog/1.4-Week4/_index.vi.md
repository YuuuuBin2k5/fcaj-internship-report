---
title: "Worklog Tuần 4"
weight: 4
chapter: false
pre: "<b>1.4. </b>"
---

### Mục tiêu tuần 4

* Tìm hiểu các thành phần cơ bản của Amazon VPC.
* Hiểu luồng kết nối qua subnet, route table, Internet Gateway và Security Group.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 4 | **Tại văn phòng**<br>Đọc sơ đồ mạng trong bài Amazon VPC và đối chiếu dải CIDR của VPC với từng subnet.<br>*Ôn tập* — Vẽ hai subnet trong cùng VPC rồi kiểm tra các dải địa chỉ có giao nhau không. | 21/10/2026 | 21/10/2026 | [Amazon VPC — phần cơ bản](https://000003.awsfcaj.com/)<br>[Chia subnet](https://000003.awsfcaj.com/1-introduce/1.1-subnets/) |
| 4 | Xác định bảng định tuyến liên kết với mỗi subnet trên sơ đồ.<br>*Ôn tập* — Theo dõi hai gói tin cùng xuất phát từ EC2, một gói đến máy trong VPC và một gói đi Internet. Mỗi gói khớp với tuyến nào? | 21/10/2026 | 21/10/2026 | [Bảng định tuyến](https://000003.awsfcaj.com/1-introduce/1.2-routetable/) |
| 4 | Theo dõi các bước tạo VPC, chia subnet, gắn Internet Gateway và liên kết bảng định tuyến với subnet.<br>*Bài học*<br>Muốn biết một subnet có phải là public subnet hay không, em xem bảng định tuyến của nó có đường trực tiếp tới Internet Gateway hay không.<br>*Ôn tập* — Kiểm tra mối liên hệ giữa IPv4 công khai của máy, bảng định tuyến của subnet và gateway của VPC. | 21/10/2026 | 21/10/2026 | [Internet Gateway](https://000003.awsfcaj.com/1-introduce/1.3-internetgateway/) |
| 4 | Xác định vị trí Security Group trên giao diện mạng của máy EC2.<br>*Ôn tập* — Đối chiếu nguồn truy cập và cổng đích của SSH với cổng mà ứng dụng Node.js sử dụng. | 21/10/2026 | 21/10/2026 | [Security Group](https://000003.awsfcaj.com/2-firewallinvpc/2.1-securitygroup/) |
| 4 | So sánh vị trí lọc lưu lượng của Security Group và Network ACL trên sơ đồ.<br>*Ôn tập* — Xét cả chiều đi và chiều về qua subnet. Xác định quy tắc nào khớp trước khi có nhiều quy tắc cùng áp dụng. | 21/10/2026 | 21/10/2026 | [Network ACL](https://000003.awsfcaj.com/2-firewallinvpc/2.2-networkacls/) |

### Kết quả đạt được tuần 4

* Em biết cách đọc dải CIDR của VPC và xác định phần địa chỉ dành cho từng subnet. Để nhận biết public subnet, em tìm đường định tuyến trực tiếp tới Internet Gateway trong bảng định tuyến của subnet đó.
* Em phân biệt được hai nơi cần kiểm tra khi kết nối bị chặn. Security Group áp dụng cho giao diện mạng của máy, còn Network ACL áp dụng cho cả subnet.
* **Chia địa chỉ.** Ví dụ, với VPC `10.0.0.0/16`, hai subnet `10.0.1.0/24` và `10.0.2.0/24` nằm trong dải của VPC và không trùng nhau. Nếu chọn thêm `10.0.1.128/25`, dải mới sẽ nằm trong subnet thứ nhất.
* **Đọc đường đi của gói tin.** Trong ví dụ máy EC2 có IPv4 công khai, em sẽ bắt đầu từ subnet chứa máy và tìm bảng định tuyến mà subnet thực sự sử dụng. Việc gắn Internet Gateway vào VPC vẫn chưa cho biết subnet đó có đường ra Internet hay chưa.
* **Liên hệ với [bài Node.js trên EC2](../1.5-week5/).** Nếu SSH vào được máy nhưng trình duyệt không mở được ứng dụng, em sẽ kiểm tra ứng dụng ngay trên máy trước. Nếu ứng dụng trả lời, bước tiếp theo là đối chiếu cổng ứng dụng với quy tắc cho phép truy cập. SSH và ứng dụng có thể dùng hai cổng khác nhau.
