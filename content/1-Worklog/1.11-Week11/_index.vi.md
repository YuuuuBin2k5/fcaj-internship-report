---
title: "Worklog Tuần 11"
weight: 11
chapter: false
pre: "<b>1.11. </b>"
---

### Mục tiêu tuần 11:

* Kiểm tra những tình huống dễ làm mất bản nháp hoặc hiển thị trùng tin khi hai nhân viên cùng làm việc. Bổ sung cách đo thời gian phản hồi của hộp thư.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Cập nhật cấu hình mẫu cho Sydney (`ap-southeast-2`) và hai tài khoản thử. Sửa cách xóa dữ liệu hội thoại khi đăng xuất hoặc khi API trả `401`.<br>- Viết bản nháp hướng dẫn chạy giao diện và kiểm tra luồng tin nhắn bằng cả tiếng Việt và tiếng Anh. | 14/12/2026 | 14/12/2026 | [Cognito JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html)<br>[CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html) |
| 3 | - Sửa lỗi mất nội dung đang gõ khi API trả `409` do hội thoại vừa được người khác nhận.<br>- Kiểm tra phiên bản hội thoại trước khi gửi cập nhật và khi nhận dữ liệu từ REST hoặc WebSocket. Bổ sung trường hợp phản hồi cũ đến sau tin mới làm sai số tin chưa đọc. | 15/12/2026 | 15/12/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[DynamoDB conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| 4 | - Sửa trường hợp một câu trả lời xuất hiện hai lần khi sự kiện WebSocket về trước phản hồi gửi tin. Viết các kịch bản Playwright cho luồng tin nhắn từ MF-01 đến MF-11.<br>- Thêm chức năng xuất CSV và tính p50, p95 riêng cho từng nhóm thao tác. | 16/12/2026 | 16/12/2026 | [Playwright](https://playwright.dev/docs/mock)<br>[API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) |

### Kết quả đạt được tuần 11:

* Trước đây, nếu một nhân viên khác nhận hội thoại đúng lúc em đang trả lời, lỗi `409` có thể làm mất phần đang gõ. Sau khi sửa, ô trả lời vẫn giữ bản nháp để em kiểm tra lại người phụ trách.
* Điều em rút ra khi đo độ trễ là API có thể phản hồi nhanh nhưng người nhận vẫn phải chờ tin xuất hiện. Vì vậy, em tách hai khoảng thời gian này khi xem kết quả.
* Ngày 16/12, bản `7eb7bf5` đạt 82/82 bài kiểm thử đơn vị và 21/21 bài Playwright với dữ liệu mô phỏng.
