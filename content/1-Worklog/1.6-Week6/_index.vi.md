---
title: "Worklog Tuần 6"
weight: 6
chapter: false
pre: "<b>1.6. </b>"
---

### Mục tiêu tuần 6:

* Từ ứng dụng Node.js ở tuần 4, tìm hiểu cách xác định máy chủ đang chạy ở đâu và cách ứng dụng kết nối tới cơ sở dữ liệu riêng trong VPC.

### Các công việc cần triển khai trong tuần này:

*Lịch tự học đề xuất. Ngày học và kết quả thực hành cần được đối chiếu lại.*

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Xem cách chọn profile và Region trong AWS CLI.<br>- Đối chiếu các trường trong kết quả `aws ec2 describe-instances` với thông tin trên EC2 Console, tập trung vào trạng thái máy, subnet và IP riêng. | 09/11/2026 |  | [AWS CLI](https://000011.awsfcaj.com/3-installcli/)<br>[EC2 & AWS CLI](https://000011.awsfcaj.com/9-ec2/) |
| 4 | - Theo sơ đồ bài RDS, xác định các subnet dành cho cơ sở dữ liệu và Availability Zone của từng subnet.<br>- Xem cách dùng Security Group của EC2 làm nguồn cho quy tắc cho phép kết nối đến cổng cơ sở dữ liệu. | 11/11/2026 |  | [DB subnet group](https://000005.awsfcaj.com/2-prerequiste/2.3-create-rds-subnet-group/) |
| 5 | - Lần theo chỗ ứng dụng lấy địa chỉ RDS, cổng và tên cơ sở dữ liệu.<br>- Lập thứ tự kiểm tra cho hai tình huống thường gặp khi kết nối là hết thời gian chờ và sai thông tin đăng nhập. Xem lại các tài nguyên cần dọn sau bài lab. | 12/11/2026 |  | [EC2 & RDS](https://000005.awsfcaj.com/5-deploy-app/)<br>[RDS cleanup](https://000005.awsfcaj.com/7-cleanup/) |

### Kết quả đạt được tuần 6:

* **Dự kiến** — Một sơ đồ ngắn mô tả đường kết nối từ EC2 đến RDS và bảng kiểm theo từng lỗi. Với lỗi hết thời gian chờ, kiểm tra địa chỉ, cổng và quyền truy cập mạng trước. Với lỗi xác thực, kiểm tra tài khoản và cấu hình ứng dụng.
