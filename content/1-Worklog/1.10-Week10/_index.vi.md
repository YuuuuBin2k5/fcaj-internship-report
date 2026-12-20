---
title: "Worklog Tuần 10"
weight: 10
chapter: false
pre: "<b>1.10. </b>"
---

### Mục tiêu tuần 10

* Dùng bản mô phỏng tuần trước để xác định những gì cần kiểm tra khi chuyển sang API Gateway và WebSocket.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Tại văn phòng**<br>Dựa vào ví dụ nhắn tin giữa hai tab của bản mô phỏng để tìm hiểu đường đi của tin nhắn qua API trong thiết kế của nhóm.<br>Tìm hiểu vì sao phản hồi `QUEUED` vẫn chưa đủ để kết luận nhân viên đã nhận tin.<br>*Bài học*<br>Để đo thời gian chuyển tin, em cần ghi lại cả lúc khách bấm gửi và lúc tin xuất hiện trong hộp thư của nhân viên. | 30/11/2026 | 30/11/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[Lambda & SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| 3 | **Tại văn phòng**<br>Nếu khách gửi tin đúng lúc nhân viên mất mạng thì sau khi kết nối lại, em nên kiểm tra ở đâu?<br>*Bài học trong tuần*<br>WebSocket giúp giao diện nhận tin mới. Để biết có bỏ sót tin nào trong lúc mất kết nối, em cần đối chiếu với lịch sử hội thoại lấy qua REST. | 01/12/2026 | 01/12/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) |
| 4 | - Xét trường hợp nhân viên mất kết nối trong lúc khách gửi tin. Đối chiếu nội dung đang mở với lịch sử lấy lại qua REST.<br>- Ghi cách kiểm tra tin thiếu và tin trùng sau khi kết nối lại. | 02/12/2026 | 02/12/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) |
| 6 | - Xem ví dụ truy vấn trong CloudWatch Logs Insights, chú ý cách lọc các bản ghi có cùng mã tin nhắn.<br>- Xem cách bài lab đếm lỗi ứng dụng và tạo cảnh báo khi số lỗi vượt ngưỡng. | 04/12/2026 | 04/12/2026 | [Logs Insights](https://000008.awsfcaj.com/4-cloud-watch-logs/4.2-logs-insights/)<br>[CloudWatch Alarms](https://000008.awsfcaj.com/5-cloud-watch-alarm/) |
| 7 | - Tham gia thử thách Take Ownership trong 90 phút. Em làm giao diện React và cùng bạn phụ trách API kiểm tra luồng đặt hàng bằng Playwright. | 05/12/2026 | 05/12/2026 | [AWS re:Invent Watch & Build Party](../../4-eventparticipated/4.3-event3/) |

### Kết quả đạt được tuần 10

* Em phân biệt được thời điểm khách bấm gửi, lúc API trả về `QUEUED` và lúc tin xuất hiện trong hộp thư. Trong OmniInbox, `QUEUED` chỉ cho biết yêu cầu đã vào hàng đợi. Để kiểm tra tin đã đến hay chưa, em cần xem cả phía nhân viên.
* Khi WebSocket kết nối lại, em có thể đối chiếu mã từng tin trên giao diện với lịch sử lấy qua REST. Nếu chỉ so tổng số tin, em có thể bỏ sót trường hợp một tin bị thiếu và một tin khác hiển thị hai lần.
* Qua bài CloudWatch, em hiểu cách lọc log theo mã tin để xem quá trình xử lý dừng ở bước nào. Với lỗi lặp lại nhiều lần, em có thể dùng metric filter để đếm lỗi và đặt cảnh báo theo ngưỡng.
