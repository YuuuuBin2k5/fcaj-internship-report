---
title: "Worklog Tuần 9"
weight: 9
chapter: false
pre: "<b>1.9. </b>"
---

### Mục tiêu tuần 9:

* Dùng bản mô phỏng tuần trước để xác định những gì cần kiểm tra khi chuyển sang API Gateway và WebSocket.

### Các công việc cần triển khai trong tuần này:

*Lịch tự học đề xuất. Ngày học và kết quả thực hành cần được đối chiếu lại.*

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đặt hai tab cạnh nhau và theo dõi một tin thử. Ghi riêng lúc khách bấm gửi, lúc API chấp nhận yêu cầu và lúc hộp thư hiển thị tin.<br>- Tìm hiểu vì sao phản hồi `QUEUED` vẫn chưa đủ để kết luận nhân viên đã nhận tin. | 30/11/2026 |  | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[Lambda & SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| 4 | - Xét trường hợp nhân viên mất kết nối trong lúc khách gửi tin. Đối chiếu nội dung đang mở với lịch sử lấy lại qua REST.<br>- Ghi cách kiểm tra tin thiếu và tin trùng sau khi kết nối lại. | 02/12/2026 |  | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) |
| 6 | - Đọc ví dụ lọc log trong CloudWatch Logs Insights. Chọn mã tin thử làm dấu để tra các bước tiếp nhận, xử lý và gửi sự kiện.<br>- Xem cách bài lab đếm lỗi ứng dụng và tạo cảnh báo khi số lỗi vượt ngưỡng. | 04/12/2026 |  | [Logs Insights](https://000008.awsfcaj.com/4-cloud-watch-logs/4.2-logs-insights/)<br>[CloudWatch Alarms](https://000008.awsfcaj.com/5-cloud-watch-alarm/) |

### Kết quả đạt được tuần 9:

* **Dự kiến** — Một bảng kiểm cho ba trường hợp gồm nhận tin bình thường, nhận lại cùng một tin và mất kết nối. Mỗi trường hợp cần đối chiếu nội dung trên màn hình với lịch sử sau khi tải lại trang.
