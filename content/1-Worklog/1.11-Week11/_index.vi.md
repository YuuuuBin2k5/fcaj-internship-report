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
| 3 | **Tại văn phòng**<br>Đối chiếu báo cáo Hugo với mẫu FCAJ ở cả hai ngôn ngữ. Chuẩn hóa bảng công việc theo ngày và khôi phục các mục con của Workshop.<br>Kiểm tra lại đường dẫn từ mục lục đến từng tuần sau khi build.<br>*Bài học*<br>Hugo build thành công vẫn có thể để sót liên kết sai. Em cần mở từng bản ngôn ngữ và thử đi từ mục lục đến đúng bài. | 08/12/2026 | 08/12/2026 | [FCAJ template](https://github.com/thienluhoan/fcj-workshop-template)<br>[Hugo · 61446b1](https://github.com/YuuuuBin2k5/fcaj-internship-report/commit/61446b1) |
| 5 | - Sắp xếp lại danh sách hội thoại, khung đọc tin, ô trả lời và phần bàn giao giữa các nhân viên.<br>- Thêm kiểm tra cấu hình trước khi build. Địa chỉ REST phải dùng HTTPS qua CloudFront với đường dẫn `/prod`. WebSocket có địa chỉ kết nối riêng. | 10/12/2026 | 10/12/2026 | [CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html)<br>[API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[CloudFront · afe1124](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/afe1124068523517f790528e62684f888f8c868e) |

### Kết quả đạt được tuần 11

* Em đặt thông tin hội thoại và nút bàn giao ngay cạnh khung trả lời. Nhờ vậy, nhân viên vẫn đọc được các tin gần nhất trong lúc chuyển hội thoại cho người khác.
* Em bổ sung bước kiểm tra URL trước khi build. Nếu nhập nhầm địa chỉ API Gateway vào cấu hình REST thay vì URL CloudFront của nhóm, em thấy lỗi ngay trên máy.
