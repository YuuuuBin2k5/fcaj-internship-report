---
title: "Bản đề xuất"
weight: 2
chapter: false
pre: "<b>2. </b>"
---

# OmniInbox – Hộp thư chăm sóc khách hàng đa kênh

## Xây dựng giao diện nhận và trả lời tin nhắn trên AWS Serverless

### 1. Tóm tắt điều hành

OmniInbox là dự án nhóm em đề xuất cho một cửa hàng trực tuyến có hai nhân viên cùng trực tin nhắn. Khi mở hộp thư, mỗi người cần biết khách vừa hỏi gì, ai đang phụ trách và câu hỏi nào còn chờ trả lời.

Trong dự án này, em phụ trách **Agent Portal** để nhân viên xử lý hội thoại và **Customer Simulator** để nhóm thử gửi tin từ phía khách hàng. Em sẽ kết nối hai giao diện với các dịch vụ AWS và kiểm tra xem tin nhắn hiển thị ở hai phía có khớp với lịch sử đã lưu hay không.

Phạm vi bản demo gồm một kênh thật là **Telegram** và ba kênh mô phỏng là **Shopee, Zalo và WebChat**. Các hội thoại do Simulator tạo sẽ có nhãn *Mô phỏng* trên Portal.

### 2. Tuyên bố vấn đề

*Vấn đề hiện tại*

Giả sử một khách nhắn hỏi cửa hàng còn áo cỡ M hay không. Nhân viên thứ nhất đang kiểm tra kho. Nhân viên thứ hai vừa vào ca, thấy tin nhắn chưa có câu trả lời nên cũng đi kiểm tra. Cả hai đều đọc được câu hỏi nhưng chưa biết người còn lại đang làm gì. Nếu khách nhắn thêm trong lúc bàn giao ca, yêu cầu mới cũng dễ bị bỏ sót.

*Giải pháp*

Em đề xuất đặt tên người phụ trách và trạng thái hội thoại ngay cạnh khung trả lời. Nhân viên có thể lọc những cuộc trò chuyện chưa có người nhận, nhận một hội thoại, trả lời rồi đánh dấu đã giải quyết. Khi hai người cùng bấm nhận, hệ thống chỉ ghi nhận một người. Người còn lại thấy thông tin mới nhất và vẫn giữ được phần đang gõ.

*Lợi ích và hoàn vốn đầu tư (ROI)*

Cửa hàng có thể giảm thời gian hỏi lại đồng nghiệp và hạn chế trả lời trùng. Để đánh giá hiệu quả, em sẽ cho hai người xử lý cùng một bộ câu hỏi theo cách cũ và trên OmniInbox, sau đó so sánh thời gian đến phản hồi đầu tiên, số câu bị bỏ sót và số câu được trả lời hai lần. Khi có số giờ tiết kiệm được và đơn giá giờ làm, cửa hàng có thể đối chiếu giá trị thời gian đó với chi phí vận hành hằng tháng.

### 3. Kiến trúc giải pháp

Nhóm chọn **Asia Pacific (Sydney), `ap-southeast-2`** cho các tài nguyên theo vùng. Amazon CloudFront và AWS WAF ở phạm vi toàn cầu. Với hai nhân viên làm việc theo ca, nhóm dùng Lambda để xử lý các yêu cầu khi phát sinh và SQS để tiếp nhận những đợt tin đến cùng lúc.

![Sơ đồ OmniInbox từ các kênh nhắn tin qua dịch vụ AWS đến giao diện nhân viên]({{< asset "images/2-Proposal/omniinbox-architecture.png" >}})

*Hình 1. Kiến trúc tổng thể do nhóm OmniInbox xây dựng. [Xem sơ đồ kích thước đầy đủ]({{< asset "images/2-Proposal/omniinbox-architecture.png" >}}).*

*Dịch vụ AWS sử dụng*

- **Amazon S3, Amazon CloudFront và AWS WAF** phân phối giao diện từ bucket riêng tư qua Origin Access Control (OAC). WAF lọc yêu cầu tại CloudFront. CloudFront chuyển tiếp REST API và webhook đến API Gateway, tắt bộ nhớ đệm cho cả hai đường dẫn này.
- **Amazon Cognito** xác thực nhân viên. **AWS IAM** giới hạn quyền của từng hàm Lambda. **AWS Systems Manager Parameter Store** lưu thông tin bí mật của bot để nhóm không phải đưa chúng vào mã giao diện.
- **Amazon API Gateway và AWS Lambda** xử lý yêu cầu nhận hội thoại, truy vấn lịch sử và gửi phản hồi. WebSocket API giúp Portal nhận tin mới ngay khi nhân viên đang mở hộp thư.
- **Amazon SQS** tách bước tiếp nhận khỏi bước xử lý tin. **Amazon DynamoDB** lưu tin nhắn, trạng thái và người phụ trách để nhân viên có thể xem lại khi đổi ca.
- **Amazon CloudWatch và Amazon SNS** giúp nhóm theo dõi lỗi và nhận cảnh báo. **AWS CloudTrail** ghi lại các thay đổi cấu hình để nhóm tra cứu khi cần.

*Thiết kế thành phần*

1. **Đăng nhập.** Portal đăng nhập trực tiếp với Cognito, gọi REST API qua CloudFront để lấy lịch sử và xin vé kết nối. Trình duyệt dùng vé này để mở WebSocket trực tiếp với API Gateway. Kết nối Cognito và WebSocket nằm ngoài phạm vi Web ACL của CloudFront.
2. **Nhận tin.** Telegram gửi webhook qua CloudFront. Lambda tiếp nhận yêu cầu và đưa tin vào SQS. Hàm xử lý kiểm tra tin trùng, lưu vào DynamoDB và thông báo cho Portal qua WebSocket. Với ba kênh mô phỏng, Simulator gửi tin thử qua REST API. Khi nhận phản hồi `QUEUED`, em chỉ biết tin đã vào hàng đợi. Em cần kiểm tra thêm thời điểm tin xuất hiện trên Portal.
3. **Trả lời.** Portal gửi nội dung kèm mã hội thoại. Dựa vào hội thoại đã lưu, backend xác định đúng người nhận và kênh trả lời. Em sẽ mở lại lịch sử ở Portal và đối chiếu với nội dung nhận được bên Telegram hoặc Simulator.

### 4. Triển khai kỹ thuật

*Các giai đoạn triển khai*

1. Dựng hai giao diện bằng React và Vite. Dùng hai tab trình duyệt để thử gửi câu hỏi, nhận hội thoại và trả lời với dữ liệu mô phỏng.
2. Thống nhất với nhóm cách nhận diện từng tin nhắn, phiên bản hội thoại và trạng thái gửi. Kiểm tra riêng trường hợp sự kiện WebSocket đến trước phản hồi REST để một tin chỉ xuất hiện một lần.
3. Cấu hình bản build cho Sydney, kết nối Cognito, REST API và WebSocket. Cùng nhóm kiểm tra đường dẫn API qua CloudFront và xác nhận yêu cầu gọi thẳng đến REST API gốc bị chặn.
4. Chạy lại các tình huống bằng hai tài khoản riêng, đo thời gian nhận tin và đối chiếu với CloudWatch. Ghi riêng kết quả trên máy và trên AWS, kèm hướng dẫn chạy lại và dọn dẹp sau buổi demo.

*Yêu cầu kỹ thuật*

- Tài khoản AWS có quyền triển khai theo phân công, hai tài khoản thử trên Cognito và một Telegram Bot do nhóm cấu hình.
- Node.js 22, React, Vite và Playwright cho phần giao diện. Backend dùng AWS Lambda với Node.js 22.x trên kiến trúc arm64.
- Giao diện cần địa chỉ CloudFront, địa chỉ WebSocket và cấu hình công khai của Cognito. Chỉ backend được phép đọc thông tin bí mật của bot.

### 5. Lộ trình & Mốc triển khai

| Thời gian | Phần việc của em | Kết quả cần có |
| --- | --- | --- |
| Tuần 1–7 | Học về IAM, mạng, máy chủ và cách xử lý tin bằng Lambda, SQS, DynamoDB. | Mô tả được đường đi của một tin nhắn và quyền cần cấp cho từng thành phần. |
| Tuần 8 | Làm Agent Portal và Customer Simulator với dữ liệu mô phỏng. | Gửi và trả lời được một câu hỏi giữa hai tab. |
| Tuần 9 | Cùng nhóm rà soát kiến trúc, tải dự kiến và cách theo dõi tin nhắn. | Xác định các bước cần đo từ lúc gửi đến khi tin xuất hiện. |
| Tuần 10–11 | Cấu hình giao diện cho CloudFront, xử lý xung đột phân công và đồng bộ lịch sử. | Có bản build và bộ kiểm thử Playwright cho các tình huống nhận, gửi và kết nối lại. |
| Tuần 12 | Kiểm tra trên AWS cùng nhóm, đối chiếu chi phí và hoàn thiện hướng dẫn song ngữ. | Bản demo, bảng số đo theo kênh và các bước dọn dẹp tài nguyên. |

### 6. Ước tính ngân sách

Dự toán của nhóm giả định hai nhân viên làm việc 8 giờ/ngày, 22 ngày/tháng. Trong **6.000 tin nhắn mỗi tháng**, có 3.000 tin đến và 3.000 câu trả lời. Nếu cả hai người mở Portal suốt ca, tổng thời gian kết nối WebSocket là **2 × 8 × 22 × 60 = 21.120 phút/tháng**.

*Chi phí hạ tầng*

| Hạng mục | Giả định mỗi tháng | USD/tháng |
| --- | --- | ---: |
| Amazon API Gateway | 12.000 yêu cầu REST và webhook, 20.000 tin WebSocket, 21.120 phút kết nối | 0,08 |
| AWS Lambda | Khoảng 19.276 lượt gọi, 905,27 GB-giây | 0,02 |
| Amazon SQS | Đưa tin vào hàng đợi, nhận, xóa và kiểm tra hàng đợi khi chưa có tin | 0,26 |
| Amazon DynamoDB | Lưu lịch sử và cập nhật trạng thái hội thoại | 0,06 |
| Amazon S3 | Lưu và phục vụ các tệp giao diện cho CloudFront | 0,03 |
| Amazon CloudFront | 10.000 yêu cầu web, 12.000 yêu cầu REST và webhook, 1,12 GB đến người dùng | 0,17 |
| Amazon Cognito | 2 nhân viên sử dụng gói Lite | 0,00 |
| AWS WAF | 1 Web ACL toàn cầu, 2 quy tắc, 22.000 yêu cầu | 7,01 |
| CloudWatch, SNS, CloudTrail và Parameter Store | Nhật ký, cảnh báo, theo dõi thay đổi và lưu cấu hình | 0,85 |
| Truyền dữ liệu ngoài CloudFront | 0,18 GB cho WebSocket, Telegram và các kết nối trực tiếp khác | 0,02 |
| **Tổng chi phí cơ sở** | **Chưa gồm thuế và tính năng AI tùy chọn** | **8,50** |

Nếu giữ nguyên mức sử dụng, chi phí 12 tháng là **102 USD**. Tính năng gợi ý câu trả lời bằng Amazon Bedrock được ước tính riêng ở mức 0,06 USD/tháng. Bảng trên dùng dự toán của nhóm theo mức sử dụng, chưa trừ AWS credits. Em sẽ đối chiếu các giả định với [AWS Pricing Calculator](https://calculator.aws/) và kiểm tra lượng sử dụng trong kỳ demo trên AWS Billing.

*Tối ưu chi phí*

AWS WAF chiếm khoảng **82,5%** tổng dự toán. Em sẽ cùng nhóm so sánh chi phí hiện tại với gói CloudFront có tích hợp WAF ở cùng mức tải và yêu cầu bảo vệ. Trên Portal, em sẽ đếm số lần gọi API lấy lịch sử sau mỗi lần WebSocket kết nối lại. Nếu có yêu cầu lặp, em sẽ thử bỏ bớt rồi đối chiếu từng mã tin để chắc chắn giao diện vẫn tải đủ lịch sử.

Nhóm dự kiến đặt AWS Budgets ở mức **10 USD/tháng**, gửi cảnh báo tại 80% và 100% ngân sách. Sau buổi thử, em sẽ dừng Simulator, đóng các phiên kết nối và cùng nhóm rà soát những tài nguyên cần gỡ, đặc biệt là Web ACL và các quy tắc còn tính phí.

### 7. Đánh giá rủi ro

*Ma trận rủi ro*

| Rủi ro | Khả năng xảy ra | Mức ảnh hưởng |
| --- | --- | --- |
| Hai nhân viên cùng nhận một hội thoại | Trung bình | Cao |
| Mất kết nối hoặc hiển thị trùng tin | Trung bình | Cao |
| Tài khoản khác xem được dữ liệu của phiên trước | Thấp | Cao |
| Chi phí tiếp tục phát sinh sau buổi thử | Trung bình | Trung bình |

*Chiến lược giảm thiểu*

- Khi nhận hội thoại, Portal gửi kèm phiên bản đang hiển thị. Nếu API trả về `409 Conflict`, Portal cập nhật người phụ trách và giữ lại bản nháp.
- Khi kết nối lại, Portal tải phần lịch sử còn thiếu qua REST và đối chiếu mã từng tin với dữ liệu đã nhận qua WebSocket.
- Khi đăng xuất hoặc nhận lỗi `401`, Portal đóng kết nối và xóa dữ liệu hội thoại của phiên cũ. Em sẽ thử đăng nhập bằng tài khoản thứ hai trên cùng trình duyệt để kiểm tra.
- Nhóm theo dõi cảnh báo ngân sách và kiểm tra lại danh sách tài nguyên sau khi dọn dẹp.

*Kế hoạch dự phòng*

Nếu WebSocket chưa kết nối lại được, nhân viên có thể tải lại hội thoại qua REST. Khi chưa rõ khách đã nhận tin hay chưa, nhân viên cần kiểm tra lịch sử trước. Portal chỉ cho phép thử lại khi lần gửi trước đã được xác nhận thất bại. Nếu Telegram gặp sự cố trong buổi demo, em sẽ dùng Simulator để minh họa phần giao diện và ghi riêng phần Telegram cần kiểm tra lại.

### 8. Kết quả kỳ vọng

*Cải tiến kỹ thuật*

- Một tin gửi từ Telegram xuất hiện đúng một lần trong Portal. Khách nhận được câu trả lời trong đúng cuộc trò chuyện và lịch sử vẫn khớp sau khi tải lại trang.
- Hai nhân viên cùng nhận một hội thoại thì chỉ một người thành công. Người còn lại thấy đúng người phụ trách và không mất bản nháp.
- Tin đến trong lúc mất kết nối được tải bù đầy đủ. Em sẽ so từng mã tin vì tổng số tin vẫn có thể đúng khi một tin bị thiếu và một tin khác bị lặp.
- Bảng đo tách thời gian API phản hồi khỏi thời gian từ lúc gửi đến lúc phía nhận thấy tin. Với từng kênh, em sẽ ghi số mẫu, số lỗi, trung vị (p50) và phân vị thứ 95 (p95). Các tin chưa đến được ghi riêng.

*Giá trị dài hạn*

Khi cửa hàng muốn kết nối thêm một kênh thật, nhóm có thể dùng lại các tình huống đã thử trên Simulator để kiểm tra việc nhận tin, bàn giao và trả lời đúng khách. Với em, phần quan trọng nhất là có thể lần theo một tin nhắn từ lúc khách bấm gửi đến khi nhân viên đọc được, kể cả khi kết nối bị gián đoạn.
