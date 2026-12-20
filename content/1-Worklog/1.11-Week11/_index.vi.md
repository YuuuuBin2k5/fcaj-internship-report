---
title: "Worklog Tuần 11"
weight: 11
chapter: false
pre: "<b>1.11. </b>"
---

### Mục tiêu tuần 11

* Chuẩn bị cấu hình để nhóm chạy giao diện với API qua CloudFront. Sắp xếp lại màn hình để nhân viên vừa đọc tin vừa kiểm tra người đang phụ trách.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 3 | **Tại văn phòng**<br>Đối chiếu báo cáo Hugo với mẫu FCAJ ở cả hai ngôn ngữ. Chuẩn hóa bảng công việc theo ngày và khôi phục các mục con của Workshop. | 08/12/2026 | 08/12/2026 | [FCAJ template](https://github.com/thienluhoan/fcj-workshop-template) |
| 3 | Kiểm tra lại đường dẫn từ mục lục đến từng tuần sau khi build.<br>*Bài học*<br>Hugo build thành công vẫn có thể để sót liên kết sai. Em cần mở từng bản ngôn ngữ và thử đi từ mục lục đến đúng bài. | 08/12/2026 | 08/12/2026 | [Hugo · 61446b1](https://github.com/YuuuuBin2k5/fcaj-internship-report/commit/61446b1) |
| 5 | Sắp xếp lại danh sách hội thoại, khung đọc tin, ô trả lời và phần bàn giao giữa các nhân viên.<br>*Ôn tập* — So sánh cùng yêu cầu trong Network với Postman. Nếu nhận HTML thay cho JSON, kiểm tra URL và cách CloudFront chọn origin. | 10/12/2026 | 10/12/2026 | [CloudFront · afe1124](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/afe1124068523517f790528e62684f888f8c868e)<br>[Kiểm tra trên trình duyệt](https://000135.awsfcaj.com/4-test-front-end/) |
| 5 | Thêm kiểm tra cấu hình trước khi build. Địa chỉ REST phải dùng HTTPS qua CloudFront với đường dẫn `/prod`. WebSocket có địa chỉ kết nối riêng.<br>*Ôn tập* — Đọc cấu hình API trong bài lab và xác định phần cần thay đổi khi REST của OmniInbox đi qua CloudFront.<br>*Ôn tập* — Chọn một yêu cầu mẫu để đối chiếu phương thức, đường dẫn, mã HTTP và dữ liệu phản hồi. | 10/12/2026 | 10/12/2026 | [CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html)<br>[API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[Cấu hình API Gateway](https://000135.awsfcaj.com/2-config-api-gw/)<br>[Thử API bằng Postman](https://000135.awsfcaj.com/3-test-api-by-postman/) |
| 5 | Đối chiếu quy tắc kiểm tra URL trong bài kiểm thử cấu hình trước khi build.<br>*Ôn tập* — Chọn mốc thời gian của một yêu cầu lỗi ở trình duyệt để tìm lần gọi Lambda tương ứng trong CloudWatch Logs.<br>*Ôn tập* — Xác định chỉ số, ngưỡng và khoảng đánh giá để giải thích khi nào một cảnh báo đổi trạng thái. | 10/12/2026 | 10/12/2026 | [CloudFront · afe1124](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/afe1124068523517f790528e62684f888f8c868e)<br>[Tìm lỗi qua log](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-1-cloudwatch-log/)<br>[Đọc cảnh báo](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-3-cloudwatch-alarm/) |

### Kết quả đạt được tuần 11

* Em đặt thông tin hội thoại và nút bàn giao ngay cạnh khung trả lời. Nhờ vậy, nhân viên vẫn đọc được các tin gần nhất trong lúc chuyển hội thoại cho người khác.
* Em bổ sung bước kiểm tra URL trước khi build. Nếu nhập nhầm địa chỉ API Gateway vào cấu hình REST thay vì URL CloudFront của nhóm, em thấy lỗi ngay trên máy.
* **Kiểm tra tài liệu song ngữ.** Khi thử liên kết từ mục lục đến một tuần, em cần đối chiếu cả số tuần, nội dung và ngôn ngữ của trang đích. Một đường dẫn mở bình thường vẫn có thể đưa người đọc từ bản tiếng Việt sang bản tiếng Anh.
* **Địa chỉ kết nối.** Khi kiểm tra cấu hình, em tách địa chỉ HTTPS dùng cho REST qua CloudFront với đường dẫn `/prod` và địa chỉ `wss://` dùng cho WebSocket. Nếu hộp thư tải được lịch sử nhưng không hiện tin mới, em sẽ kiểm tra kết nối WebSocket trước.
* **Chế độ chạy.** [Bài kiểm thử cấu hình](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/afe1124068523517f790528e62684f888f8c868e) còn kiểm tra trường hợp quên tắt chế độ mô phỏng. Nếu bỏ qua bước này, nhóm có thể nhìn thấy tin nhắn thử trên màn hình và nhầm rằng ứng dụng đã kết nối với AWS.
