---
title: "Bài viết 4"
weight: 4
chapter: false
pre: "<b>3.4. </b>"
---

# Chuyển tác vụ định kỳ từ crontab trên EC2 sang EventBridge Scheduler và AWS Lambda

*Người đăng bài gốc: Dương Trung Nam · [Bài đăng trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/posts/2376039456494346/) · [Bài viết và sơ đồ của Trung Nam](https://trungnam05.github.io/fcaj-workshop-report/vi/3-blogsposted/3.4-blog4/)*

## Một lịch gửi, ba email

Một cửa hàng muốn nhận báo cáo doanh thu lúc 8 giờ sáng mỗi ngày. Nếu đặt cùng một lệnh trong `crontab` trên từng máy EC2, số email gửi đi sẽ phụ thuộc vào số máy đang chạy. Giả sử mỗi máy gửi một lần và ứng dụng chưa có cơ chế chạy bù hay chống trùng.

| Tình trạng lúc 8 giờ | Kết quả |
| --- | --- |
| Một máy hoạt động bình thường | Cửa hàng nhận một email. |
| Máy duy nhất đang khởi động lại đến 8 giờ 05 | Báo cáo sáng đó bị bỏ lỡ. |
| Auto Scaling đã tăng lên ba máy | Cả ba máy cùng gửi báo cáo. |

## Tách lịch gửi khỏi máy chủ

Trong ví dụ này, [Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) quản lý một lịch chung với biểu thức `cron(0 8 * * ? *)` và múi giờ `Asia/Ho_Chi_Minh`. Khi đến giờ, [Scheduler gọi AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html) để tổng hợp doanh thu và chuyển báo cáo cho dịch vụ email. Việc thêm máy EC2 để phục vụ khách hàng không tạo thêm lịch gửi.

## Nếu Lambda hết thời gian chờ thì sao?

Điểm em thấy dễ bỏ sót là dịch vụ email có thể đã nhận yêu cầu trước khi Lambda kịp ghi nhận kết quả. Nếu gửi lại ngay, cửa hàng có thể nhận hai bản báo cáo dù chỉ có một lịch.

Nếu dịch vụ email hỗ trợ khóa chống trùng, có thể ghép mã cửa hàng, loại báo cáo và ngày báo cáo thành một khóa, chẳng hạn `store-01:sales:2026-12-18`. Các lần thử lại của cùng báo cáo dùng lại khóa đó. Báo cáo ngày hôm sau dùng khóa mới.

Trong [bài kiểm thử MF-06 và MF-11 của OmniInbox](../../5-workshop/4-testing-demo/1-message-flow/), em cũng gặp hai tình huống cần xử lý khác nhau. Với MF-06, em thử gửi lại đúng một lần khi tin ở trạng thái `FAILED`. Tin chuyển sang `SENT`, giữ nguyên `messageId` và chỉ xuất hiện một lần trong lịch sử. Với MF-11, khi kết quả gửi còn là `UNKNOWN`, em kiểm tra để chắc rằng ứng dụng không tự gửi lại.
