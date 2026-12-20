---
title: "Worklog Tuần 4"
weight: 4
chapter: false
pre: "<b>1.4. </b>"
---

### Mục tiêu tuần 4:

* Ôn tập VPC và cách kiểm soát truy cập bằng Security Group.
* Tìm hiểu EC2, kết nối máy chủ Linux và chuẩn bị môi trường chạy ứng dụng Node.js.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Ôn cách chia dải địa chỉ VPC thành các subnet và đọc bảng định tuyến của từng subnet.<br>- So sánh đường đi của lưu lượng nội bộ với lưu lượng ra Internet qua Internet Gateway.<br>- Xem lại cách Security Group và Network ACL xử lý lưu lượng phản hồi trước khi làm bài EC2. | 26/10/2026 | 26/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| 4 | **Tại văn phòng**<br>Xem lại public subnet, bảng định tuyến và Internet Gateway dùng cho bài EC2.<br>Theo hướng dẫn tạo máy Amazon Linux, tìm hiểu cách chọn AMI, loại máy, dung lượng EBS và key pair.<br>Xem cách cấp IP công khai, giới hạn SSH theo IP cá nhân và tìm thông tin kết nối trên EC2 Console.<br>*Bài học*<br>Khi đăng nhập qua SSH, em cần dùng khóa riêng tương ứng với cặp khóa đã chọn lúc tạo máy. | 28/10/2026 | 28/10/2026 | [Amazon EC2](https://000004.awsfcaj.com/) |
| 5 | - Đọc cách dùng khóa riêng để đăng nhập bằng SSH và cách kiểm tra cổng 22 khi kết nối bị lỗi.<br>- Làm quen với các lệnh `pwd`, `ls`, `cd`, `mkdir`, `cat` và trình soạn thảo `nano`.<br>- Xem cách cài Node.js qua `nvm`, kiểm tra phiên bản bằng `node -v`, `npm -v` và lấy mã nguồn bằng Git. | 29/10/2026 | 29/10/2026 | [Kết nối EC2 Linux](https://000004.awsfcaj.com/4-launchlinuxinstance/4.2-connectlinuxinstance/) |
| 6 | **Tại văn phòng**<br>Tiếp tục phần kết nối EC2 và chuẩn bị môi trường Node.js.<br>Tìm hiểu cách kiểm tra một endpoint Node.js ngay trên máy chủ và từ trình duyệt. Đọc cách đối chiếu phản hồi với log ứng dụng.<br>Rà lại các tài nguyên cần dọn sau bài lab, gồm máy EC2, ổ EBS và các thành phần mạng.<br>*Bài học*<br>Nếu ứng dụng chạy được trên máy chủ nhưng trình duyệt không truy cập được, em cần kiểm tra cả địa chỉ ứng dụng đang lắng nghe và cổng được phép truy cập. | 30/10/2026 | 30/10/2026 | [Node.js trên EC2](https://000004.awsfcaj.com/6-awsfcjmanagement-linux/6.2-setupnodejsonec2linux/) |
| 7 | - Tham dự FCAJ Community Day. Qua ví dụ một tác vụ AI chạy lâu, em ghi lại cách dùng hàng đợi để người gửi không phải chờ xử lý xong. | 31/10/2026 | 31/10/2026 | [FCAJ Community Day](../../4-eventparticipated/4.1-event1/) |

### Kết quả đạt được tuần 4:

* Em hiểu rõ hơn vai trò của từng lựa chọn khi tạo máy EC2. AMI cung cấp hệ điều hành ban đầu, loại máy quyết định cấu hình CPU và bộ nhớ, còn EBS là nơi lưu dữ liệu trên ổ đĩa.
* Với máy Amazon Linux trong bài, em biết cách đăng nhập bằng `ec2-user` và khóa riêng tương ứng với key pair đã chọn. Em cũng hiểu vì sao nên giới hạn cổng SSH 22 cho địa chỉ IP công khai của máy mình.
* Điểm em rút ra từ bài Node.js là SSH vào được máy chủ chưa đủ để biết ứng dụng có thể truy cập từ bên ngoài. Em cần kiểm tra phản hồi ngay trên máy chủ, sau đó xem địa chỉ ứng dụng đang lắng nghe, cổng và quy tắc của Security Group.
