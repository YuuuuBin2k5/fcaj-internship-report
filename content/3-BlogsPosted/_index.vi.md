---
title: "Các bài viết đã đăng"
weight: 3
chapter: false
pre: "<b>3. </b>"
---

Ba bài đầu do nhóm OmniInbox cùng thực hiện. Bài thứ hai gần với công việc frontend của em nhất. Từ bài này, em học được cách kiểm tra nội dung phản hồi vì ngay cả khi nhận mã HTTP `200`, giao diện vẫn có thể nhận HTML thay vì JSON.

Ở bài thứ tư, em liên hệ ví dụ gửi email của Dương Trung Nam với cách OmniInbox xử lý tin nhắn khi người dùng thử gửi lại.

### [Blog 1 – Tối ưu chi phí cho backend serverless xử lý 3 triệu yêu cầu mỗi tháng](3.1-blog1/)

Nhóm em so sánh hai cấu hình trên AWS Pricing Calculator cho một website bán hàng tại Region Singapore. Bốn thay đổi giúp chi phí ước tính giảm từ **62,26 xuống 12,73 USD/tháng**. Riêng DynamoDB lại tăng 0,37 USD khi chuyển sang On-Demand. Bài viết giải thích vì sao nhóm vẫn chọn phương án này.

### [Blog 2 – Frontend chạy được nhưng vì sao API lại trả về HTML?](3.2-blog2/)

Một yêu cầu xem sản phẩm trả về `200 OK`, nhưng React lại báo lỗi khi đọc JSON. Nhóm em lần theo phản hồi từ API Gateway qua CloudFront để giải thích vì sao trình duyệt nhận được `index.html` và cách giữ đúng mã lỗi khi giao diện và API dùng chung tên miền.

### [Blog 3 – Cách Amazon CloudFront giảm tải cho máy chủ gốc khi phân phối GTA VI](3.3-blog3/)

Khi 10.000 người cùng tải một phần của trò chơi mà cache còn trống, bao nhiêu yêu cầu sẽ đến máy chủ gốc? Nhóm em phân tích số liệu từ đợt phát hành GTA VI và dùng ví dụ của AWS để giải thích cách CloudFront gộp yêu cầu, lưu dữ liệu qua nhiều tầng và giảm tải cho Amazon S3.

### [Blog 4 – Chuyển tác vụ định kỳ từ crontab trên EC2 sang EventBridge Scheduler và AWS Lambda](3.4-blog4/)

Nếu hệ thống tăng từ một lên ba máy EC2 trước giờ gửi báo cáo, người nhận sẽ nhận mấy email? Từ ví dụ của Trung Nam, em tìm hiểu cách tách lịch chạy khỏi máy chủ và cách tránh gửi trùng khi phải thử lại.
