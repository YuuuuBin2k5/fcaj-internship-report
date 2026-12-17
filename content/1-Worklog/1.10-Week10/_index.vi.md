---
title: "Worklog Tuần 10"
weight: 10
chapter: false
pre: "<b>1.10. </b>"
---

### Mục tiêu tuần 10:

* Chuẩn bị cấu hình để nhóm chạy giao diện với API qua CloudFront. Sắp xếp lại màn hình để nhân viên vừa đọc tin vừa kiểm tra người đang phụ trách.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 3 | - Đối chiếu báo cáo Hugo với mẫu FCAJ ở cả hai ngôn ngữ. Chuẩn hóa bảng công việc theo ngày và khôi phục các mục con của Workshop.<br>- Kiểm tra lại đường dẫn từ mục lục đến từng tuần sau khi build. | 08/12/2026 | 08/12/2026 | [FCAJ template](https://github.com/thienluhoan/fcj-workshop-template)<br>[Hugo · 61446b1](https://github.com/YuuuuBin2k5/fcaj-internship-report/commit/61446b1) |
| 5 | - Sắp xếp lại danh sách hội thoại, khung đọc tin, ô trả lời và phần bàn giao giữa các nhân viên.<br>- Thêm kiểm tra cấu hình trước khi build. Địa chỉ REST phải dùng HTTPS qua CloudFront với đường dẫn `/prod`. WebSocket có địa chỉ kết nối riêng. | 10/12/2026 | 10/12/2026 | [CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html)<br>[API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) |

### Kết quả đạt được tuần 10:

* Em đã đưa phần xem thông tin hội thoại và bàn giao vào cùng màn hình với khung trả lời. Khi đổi người phụ trách, nhân viên vẫn xem được những tin vừa trao đổi.
* Nếu cấu hình REST trỏ thẳng tới API Gateway, bước kiểm tra sẽ báo lỗi trước khi đóng gói giao diện. Nhờ vậy nhóm có thể phát hiện nhầm địa chỉ ngay trên máy.
