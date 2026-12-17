---
title: "Worklog Tuần 12"
weight: 12
chapter: false
pre: "<b>1.12. </b>"
---

### Mục tiêu tuần 12:

* Kiểm tra lại luồng tin trên môi trường Sydney cùng nhóm, tổng hợp kết quả đo và hoàn thiện các bước để người khác có thể chạy lại phần giao diện.

### Các công việc cần triển khai trong tuần này:

*Kế hoạch tuần 21–25/12/2026.*

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đối chiếu phiên bản giao diện trên CloudFront với các hàm Lambda nhóm đang dùng. Mở hai phiên trình duyệt độc lập, đăng nhập bằng hai tài khoản thử và kiểm tra quyền nhận hội thoại.<br>- Ghi lại lỗi và bước tái hiện nếu một trong hai phiên bị từ chối. | 21/12/2026 |  | [CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html)<br>[Cognito JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| 3 | - Gửi một tin thử qua Simulator, theo dõi sự kiện WebSocket rồi tải lại trang để đối chiếu lịch sử. Kiểm tra riêng đường đi của tin Telegram nếu bot đã sẵn sàng.<br>- So sánh thời gian gửi và nhận theo từng kênh, ghi riêng các tin chưa thấy ở phía nhận. | 22/12/2026 |  | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[Logs Insights](https://000008.awsfcaj.com/4-cloud-watch-logs/4.2-logs-insights/) |
| 5 | - Đối chiếu số lượt gọi REST, số tin và số phút kết nối WebSocket với giả định trong dự toán. Ghi rõ thời gian lấy số liệu và các khoản chỉ mới ước tính.<br>- Rà lại hướng dẫn chạy thử, ảnh minh họa và cách dừng Simulator sau buổi demo. | 24/12/2026 |  | [AWS Pricing Calculator](https://calculator.aws/)<br>[Cost Explorer](https://000034.awsfcaj.com/)<br>[AWS Budgets](https://000007.awsfcaj.com/) |

### Kết quả đạt được tuần 12:

* **Dự kiến** — Bảng kết quả theo từng kênh, kèm phiên bản đã thử và trạng thái sau khi tải lại trang. Tách riêng dữ liệu mô phỏng, số đo trên AWS và những bước còn chờ nhóm xác nhận.
* Hướng dẫn song ngữ cho phần giao diện, có ảnh đã che thông tin đăng nhập và ghi chú các bước cần làm sau buổi thử.
