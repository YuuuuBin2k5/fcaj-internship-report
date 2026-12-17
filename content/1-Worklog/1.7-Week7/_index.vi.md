---
title: "Worklog Tuần 7"
weight: 7
chapter: false
pre: "<b>1.7. </b>"
---

### Mục tiêu tuần 7:

* Tìm hiểu cách Lambda được cấp quyền, cách hàng đợi chuyển việc cho hàm xử lý và cách truy vấn lịch sử tin nhắn theo hội thoại.

### Các công việc cần triển khai trong tuần này:

*Lịch tự học đề xuất. Ngày học và kết quả thực hành cần được đối chiếu lại.*

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 3 | - Đọc ví dụ dùng Lambda để bật và tắt EC2 theo tag. Tách phần chọn máy cần thao tác khỏi phần gọi API.<br>- Đối chiếu các lệnh trong hàm với quyền được cấp qua IAM role. | 17/11/2026 |  | [Lambda execution role](https://000022.awsfcaj.com/4-createroleforlambda/)<br>[Lambda & EC2](https://000022.awsfcaj.com/5-createlambdafunction/) |
| 5 | - Quay lại ví dụ SQS trong buổi Community Day. Vẽ đường đi của một tin từ hàng đợi đến Lambda.<br>- Xét trường hợp hàm đã lưu dữ liệu rồi gặp lỗi. Tìm cách nhận ra tin đã xử lý khi Lambda nhận lại cùng nội dung. | 19/11/2026 |  | [Lambda & SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)<br>[SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| 6 | - Xem ví dụ `GetItem` và `Query` trong bài DynamoDB. Thử phác thảo trên giấy một hội thoại có ba tin nhắn, trong đó hai tin đến cùng giây.<br>- Chọn khóa để vừa lấy được lịch sử theo thời gian, vừa phân biệt được hai tin đó. | 20/11/2026 |  | [DynamoDB CLI](https://000039.awsfcaj.com/1-lhol/1.2/)<br>[DynamoDB keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |

### Kết quả đạt được tuần 7:

* **Dự kiến** — Một ví dụ dùng mã hội thoại làm partition key và ghép thời gian với mã tin cho sort key. Ghi riêng cách kiểm tra mã tin khi xử lý lại để tránh tạo thêm bản ghi.
