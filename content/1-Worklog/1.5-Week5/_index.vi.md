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

* Em đã hoàn thành [bài thu hoạch FCAJ Community Day](../../4-eventparticipated/4.1-event1/). Ví dụ em nhớ nhất là người dùng có thể nhận phản hồi ngay khi hệ thống tiếp nhận yêu cầu, còn phần xử lý AI tiếp tục ở phía sau.
* Nếu bên xử lý chưa xóa tin khỏi hàng đợi khi hết thời gian ẩn, tin có thể được nhận lại. Em hiểu thêm vì sao cần tính đến trường hợp cùng một tác vụ chạy hai lần.
