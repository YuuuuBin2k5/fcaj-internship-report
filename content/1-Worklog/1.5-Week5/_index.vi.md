---
title: "Worklog Tuần 5"
weight: 5
chapter: false
pre: "<b>1.5. </b>"
---

### Mục tiêu tuần 5:

* Tổng hợp các phiên chia sẻ tại FCAJ Community Day ngày 31/10. Em muốn hiểu vì sao ứng dụng cần hàng đợi khi một tác vụ mất nhiều thời gian.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 3 | - Viết bài thu hoạch bằng tiếng Việt và tiếng Anh, rà lại tên diễn giả và bổ sung ảnh tham dự.<br>- Trong phần Amazon SQS, ghi lại điều gì xảy ra khi một tác vụ xử lý AI mất nhiều thời gian hoặc gặp lỗi giữa chừng. | 03/11/2026 | 03/11/2026 | [FCAJ Community Day](../../4-eventparticipated/4.1-event1/)<br>[SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)<br>[SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |

### Kết quả đạt được tuần 5:

* Em đã hoàn thành [bài thu hoạch FCAJ Community Day](../../4-eventparticipated/4.1-event1/). Em nhớ nhất ví dụ về tác vụ AI mất nhiều thời gian. Ứng dụng có thể báo cho người dùng biết yêu cầu đã vào hàng đợi trong lúc hệ thống tiếp tục xử lý.
* Qua phần *visibility timeout*, em hiểu vì sao cùng một tin có thể được xử lý hai lần. Nếu hết thời gian này mà tiến trình xử lý vẫn chưa xóa tin khỏi hàng đợi, SQS có thể giao lại tin đó.
