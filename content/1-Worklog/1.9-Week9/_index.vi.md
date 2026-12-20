---
title: "Worklog Tuần 9"
weight: 9
chapter: false
pre: "<b>1.9. </b>"
---

### Mục tiêu tuần 9

* Làm bản mô phỏng để nhóm thử nhắn tin ở cả vai trò khách hàng và nhân viên. Xử lý tình huống hai nhân viên cùng thao tác trên một hội thoại.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 6 | - Xây dựng Agent Portal để nhân viên xem, nhận và trả lời hội thoại. Ở tab thứ hai, dùng Customer Simulator để gửi tin thử từ phía khách.<br>- Thêm kiểm tra người phụ trách trước khi cho gửi. Nếu hai người cùng nhận một hội thoại, xử lý phản hồi `409` để người còn lại biết hội thoại đã được nhận. | 27/11/2026 | 27/11/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[DynamoDB conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)<br>[Portal · 07f6a83](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/07f6a83f7c28e733c04db2415e5b67695a8e18bf) |
| 7 | - Sửa cách đọc địa chỉ REST và WebSocket để loại khoảng trắng và dấu `/` thừa ở cuối. Bổ sung bài kiểm thử cho hai kiểu URL.<br>- Ghi cách cấu hình vào README và thêm kiểm tra cấu trúc của tệp AWS SAM trước khi triển khai. | 28/11/2026 | 28/11/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification-template-anatomy.html)<br>[WebSocket · 3fb2e6b](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/3fb2e6b926ee7a5326ac779985cffa7d7102f334)<br>[AWS SAM · d49361f](https://github.com/YuuuuBin2k5/fcaj-omniinbox-backend/commit/d49361fd6d8689303270541f1ba9f5b950a72c4f) |

### Kết quả đạt được tuần 9

* Em đã bàn giao bản mô phỏng cho nhóm. Hai tab trong cùng trình duyệt dùng chung dữ liệu nên một người có thể vừa gửi câu hỏi từ Customer Simulator, vừa mở Agent Portal để trả lời.
* Cả 18 bài kiểm thử đơn vị của bản ngày 27/11 đều đạt. Ở thời điểm bàn giao, em mới kiểm tra trên máy với dữ liệu mô phỏng.
* **Quyền trả lời.** Sau khi nhân viên mở hộp thư, người phụ trách có thể thay đổi ở một tab khác. Vì vậy, trước khi gửi cần kiểm tra lại người phụ trách. Nếu API trả `409`, giao diện cần cho biết hội thoại đã có người nhận.
* **Trạng thái tin gửi.** Trong [bộ kiểm thử bản mô phỏng](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/07f6a83f7c28e733c04db2415e5b67695a8e18bf), phản hồi HTTP `200` vẫn có thể mang trạng thái `FAILED`. Khi kiểm tra chức năng thử lại, em cần đối chiếu `messageId` để biết ứng dụng cập nhật tin cũ hay tạo thêm một tin khác.
* **Giới hạn của kiểm thử trên máy.** Kiểm tra cấu trúc tệp SAM giúp phát hiện thiếu khai báo tài nguyên. Để xác nhận một tin thực sự đi qua hàng đợi và đến được Portal, nhóm còn phải đối chiếu kết quả trên AWS ở [tuần 12](../1.12-week12/).

#### Gợi ý tự học theo bài lab FCAJ

* [Phân phối giao diện](https://000117.awsfcaj.com/2-static-website/2.2-cloudfront/) — Vẽ đường đi của yêu cầu tải trang từ trình duyệt qua CloudFront đến S3. Phân biệt với yêu cầu lấy hội thoại.
* [API Gateway](https://000117.awsfcaj.com/3-api/3.3-api-gateway/) — Ghép từng thao tác của giao diện với phương thức HTTP và tài nguyên mà API cung cấp.
* [Gọi API](https://000117.awsfcaj.com/3-api/3.4-call-api/) — So sánh nội dung gửi đi và phản hồi trong ví dụ với dữ liệu mà bản mô phỏng OmniInbox cần trả về.
* [Lưu lịch sử](https://000117.awsfcaj.com/4-dynamodb/4.3-read-write/) — Dùng một tin cụ thể để mô tả thao tác ghi và đọc lại sau khi tải lại trang. Chọn trường dùng để nhận diện tin trùng.
* [Kiểm soát truy cập](https://000117.awsfcaj.com/6-identity/6.3-authorizer/) — Phân biệt quyền gọi API của người đã đăng nhập với quyền trả lời một hội thoại được giao cho nhân viên khác.
