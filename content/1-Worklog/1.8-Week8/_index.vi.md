---
title: "Worklog Tuần 8"
weight: 8
chapter: false
pre: "<b>1.8. </b>"
---

### Mục tiêu tuần 8:

* Làm bản mô phỏng để nhóm thử nhắn tin ở cả vai trò khách hàng và nhân viên. Xử lý tình huống hai nhân viên cùng thao tác trên một hội thoại.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 6 | - Xây dựng Agent Portal để nhân viên xem, nhận và trả lời hội thoại. Ở tab thứ hai, dùng Customer Simulator để gửi tin thử từ phía khách.<br>- Thêm kiểm tra người phụ trách trước khi cho gửi. Nếu hai người cùng nhận một hội thoại, xử lý phản hồi `409` để người còn lại biết hội thoại đã được nhận. | 27/11/2026 | 27/11/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[DynamoDB conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)<br>[Portal · 07f6a83](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/07f6a83f7c28e733c04db2415e5b67695a8e18bf) |
| 7 | - Sửa cách đọc địa chỉ REST và WebSocket để loại khoảng trắng và dấu `/` thừa ở cuối. Bổ sung bài kiểm thử cho hai kiểu URL.<br>- Ghi cách cấu hình vào README và thêm kiểm tra cấu trúc của tệp AWS SAM trước khi triển khai. | 28/11/2026 | 28/11/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification-template-anatomy.html)<br>[WebSocket · 3fb2e6b](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/3fb2e6b926ee7a5326ac779985cffa7d7102f334)<br>[AWS SAM · d49361f](https://github.com/YuuuuBin2k5/fcaj-omniinbox-backend/commit/d49361fd6d8689303270541f1ba9f5b950a72c4f) |

### Kết quả đạt được tuần 8:

* Em đã bàn giao bản mô phỏng cho nhóm. Hai tab trong cùng trình duyệt dùng chung dữ liệu nên một người có thể vừa gửi câu hỏi từ Customer Simulator, vừa mở Agent Portal để trả lời.
* Cả 18 bài kiểm thử đơn vị của bản ngày 27/11 đều đạt. Ở thời điểm bàn giao, em mới kiểm tra trên máy với dữ liệu mô phỏng.
