---
title: "Worklog Tuần 8"
weight: 8
chapter: false
pre: "<b>1.8. </b>"
---

### Mục tiêu tuần 8:

* Dựng bản chạy trên máy để nhóm thử gửi và nhận tin ở hai phía. Xử lý tình huống hai nhân viên cùng thao tác trên một hội thoại.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 6 | - Xây dựng Agent Portal để nhân viên xem, nhận và trả lời hội thoại. Ở tab thứ hai, dùng Customer Simulator để gửi tin thử từ phía khách.<br>- Thêm kiểm tra người phụ trách trước khi cho gửi. Nếu hai người cùng nhận một hội thoại, xử lý phản hồi `409` để người còn lại biết hội thoại đã được nhận. | 27/11/2026 | 27/11/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[DynamoDB conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| 7 | - Sửa cách đọc địa chỉ REST và WebSocket để loại khoảng trắng và dấu `/` thừa ở cuối. Bổ sung bài kiểm thử cho hai kiểu URL.<br>- Ghi cách cấu hình vào README và thêm kiểm tra cấu trúc của tệp AWS SAM trước khi triển khai. | 28/11/2026 | 28/11/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification-template-anatomy.html) |

### Kết quả đạt được tuần 8:

* Em đã bàn giao bản mô phỏng chạy trên máy. Khi mở hai tab cùng trình duyệt, nhóm có thể gửi tin từ phía khách rồi trả lời từ hộp thư nhân viên. Dữ liệu của bản này được chia sẻ giữa các tab.
* Bản bàn giao ngày 27/11 có 18 bài kiểm thử đơn vị, cả 18 đều đạt. Phần kết nối đến AWS cần được kiểm tra riêng khi có cấu hình của nhóm.
