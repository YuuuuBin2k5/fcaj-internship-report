---
title: "Worklog Tuần 7"
weight: 7
chapter: false
pre: "<b>1.7. </b>"
---

### Mục tiêu tuần 7:

* Tìm hiểu cách Lambda được cấp quyền, cách hàng đợi chuyển việc cho hàm xử lý và cách truy vấn lịch sử tin nhắn theo hội thoại.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 3 | - Đọc ví dụ dùng Lambda để bật và tắt EC2 theo tag. Tách phần chọn máy cần thao tác khỏi phần gọi API.<br>- Đối chiếu các lệnh trong hàm với quyền được cấp qua IAM role. | 17/11/2026 | 17/11/2026 | [Lambda execution role](https://000022.awsfcaj.com/4-createroleforlambda/)<br>[Lambda & EC2](https://000022.awsfcaj.com/5-createlambdafunction/) |
| 5 | - Quay lại ví dụ SQS trong buổi Community Day. Vẽ đường đi của một tin từ hàng đợi đến Lambda.<br>- Xét trường hợp hàm đã lưu dữ liệu rồi gặp lỗi. Tìm cách nhận ra tin đã xử lý khi Lambda nhận lại cùng nội dung. | 19/11/2026 | 19/11/2026 | [Lambda & SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)<br>[SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| 6 | - Xem ví dụ `GetItem` và `Query` trong bài DynamoDB. Thử phác thảo trên giấy một hội thoại có ba tin nhắn, trong đó hai tin đến cùng giây.<br>- Chọn khóa để vừa lấy được lịch sử theo thời gian, vừa phân biệt được hai tin đó. | 20/11/2026 | 20/11/2026 | [DynamoDB CLI](https://000039.awsfcaj.com/1-lhol/1.2/)<br>[DynamoDB keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |

### Kết quả đạt được tuần 7:

* Qua ví dụ bật và tắt EC2 bằng Lambda, em hiểu cách dùng tag để chọn máy cần thao tác. Quyền gọi `StartInstances` và `StopInstances` được cấp qua IAM role của hàm.
* Điều em chú ý nhất là trường hợp Lambda đã lưu tin nhắn rồi gặp lỗi. SQS có thể giao lại tin đó, nên em cần dùng mã tin nhắn gốc để kiểm tra trùng khi ghi dữ liệu.
* Với ví dụ hai tin nhắn đến cùng một giây, em chọn mã hội thoại làm partition key và ghép thời gian với mã tin nhắn làm sort key. Cách này giúp phân biệt hai tin và dùng `Query` để lấy lịch sử của từng hội thoại.
