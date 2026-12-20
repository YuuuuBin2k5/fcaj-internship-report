---
title: "Worklog Tuần 6"
weight: 6
chapter: false
pre: "<b>1.6. </b>"
---

### Mục tiêu tuần 6

* Tổng hợp các phiên chia sẻ tại FCAJ Community Day ngày 31/10. Em muốn hiểu vì sao ứng dụng cần hàng đợi khi một tác vụ mất nhiều thời gian.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 3 | **Tại văn phòng**<br>Rà lại tên diễn giả và bổ sung ảnh tham dự FCAJ Community Day. | 03/11/2026 | 03/11/2026 | [FCAJ Community Day](../../4-eventparticipated/4.1-event1/)<br>[Event 1 · 77f86f7](https://github.com/YuuuuBin2k5/fcaj-internship-report/commit/77f86f7610fffd2d25429f12f7c2e4c9e42eca65) |
| 3 | Viết bài thu hoạch VI/EN về cách hàng đợi tách bước tiếp nhận yêu cầu khỏi tác vụ AI.<br>*Ôn tập* — So sánh Standard và FIFO khi các tin trong cùng hội thoại cần được xử lý theo thứ tự. | 03/11/2026 | 03/11/2026 | [FCAJ Community Day](../../4-eventparticipated/4.1-event1/)<br>[Chọn hàng đợi](https://000077.awsfcaj.com/1-introduce/1.3-sqs/) |
| 3 | Trong phần Amazon SQS, ghi lại điều gì xảy ra khi một tác vụ xử lý AI mất nhiều thời gian hoặc gặp lỗi giữa chừng.<br>*Ôn tập* — Theo dõi một sự kiện từ SNS đến các hàng đợi đăng ký nhận tin. Phân biệt lúc tin vào hàng đợi với lúc tác vụ hoàn tất.<br>*Ôn tập* — Đối chiếu hai sự kiện có thuộc tính khác nhau để giải thích vì sao chỉ một sự kiện đến hàng đợi đích. | 03/11/2026 | 03/11/2026 | [SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)<br>[Kiểm tra tin trong hàng đợi](https://000077.awsfcaj.com/3-simplesubpub/3.3-sqs-verify/)<br>[Bộ lọc tin](https://000077.awsfcaj.com/4-messagefiltering/4.2-verify-filtering/) |
| 3 | *Bài học*<br>Nếu một tác vụ chạy lâu hơn thời gian ẩn tin của SQS, tiến trình khác có thể nhận lại cùng tin. Vì vậy em phải tính đến trường hợp xử lý trùng.<br>*Ôn tập* — So sánh phản hồi khi đặt hàng với kết quả xử lý sau đó. Liên hệ với việc kiểm tra tin đã hiện trên Portal sau khi API trả `QUEUED`. | 03/11/2026 | 03/11/2026 | [SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)<br>[Ví dụ xử lý đơn hàng](https://000083.awsfcaj.com/4-test-operation/) |

### Kết quả đạt được tuần 6

* Em đã hoàn thành [bài thu hoạch FCAJ Community Day](../../4-eventparticipated/4.1-event1/). Em nhớ nhất ví dụ về tác vụ AI mất nhiều thời gian. Ứng dụng có thể báo cho người dùng biết yêu cầu đã vào hàng đợi trong lúc hệ thống tiếp tục xử lý.
* Qua phần *visibility timeout*, em hiểu vì sao cùng một tin có thể được xử lý hai lần. Nếu hết thời gian này mà tiến trình xử lý vẫn chưa xóa tin khỏi hàng đợi, SQS có thể giao lại tin đó.
* **Thời gian xử lý.** Giả sử hàng đợi ẩn tin trong 30 giây nhưng tác vụ AI cần 45 giây. Từ giây thứ 30, một tiến trình khác có thể nhận tin khi tiến trình đầu vẫn đang làm việc. Đây là lý do em cần so sánh thời gian ẩn tin với thời gian xử lý thực tế.
* **Xử lý tin nhận lại.** Nếu kết quả đã được lưu nhưng tiến trình dừng trước khi xóa tin khỏi hàng đợi, lần nhận sau cần kiểm tra mã yêu cầu trước khi ghi thêm kết quả. Với ứng dụng nhắn tin, em sẽ kiểm tra cả số lần một tin xuất hiện trong lịch sử.
* **Tách tin lỗi.** Khi cấu hình hàng đợi lỗi (DLQ), cần phân biệt lỗi tạm thời với lỗi dữ liệu. Nếu tin thiếu trường bắt buộc, gửi lại nguyên nội dung nhiều lần cũng không bổ sung được trường đó. Trước khi xử lý lại, cần tìm nguyên nhân và kiểm tra xem lần trước đã lưu kết quả hay chưa.
