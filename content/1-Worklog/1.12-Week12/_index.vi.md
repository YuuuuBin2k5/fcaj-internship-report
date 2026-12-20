---
title: "Worklog Tuần 12"
weight: 12
chapter: false
pre: "<b>1.12. </b>"
---

### Mục tiêu tuần 12

* Kiểm tra xem nhân viên có bị mất bản nháp hoặc thấy tin nhắn trùng khi cùng xử lý một hội thoại hay không.
* Đo thời gian nhận tin, nghiệm thu các luồng trên AWS và hoàn thiện báo cáo cùng video demo.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Cập nhật cấu hình mẫu cho Sydney (`ap-southeast-2`) và hai tài khoản thử. Sửa cách xóa dữ liệu hội thoại khi đăng xuất hoặc khi API trả `401`.<br>- Viết bản nháp hướng dẫn chạy giao diện và kiểm tra luồng tin nhắn bằng cả tiếng Việt và tiếng Anh. | 14/12/2026 | 14/12/2026 | [Cognito JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html)<br>[CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html) |
| 3 | - Sửa lỗi mất nội dung đang gõ khi API trả `409` do hội thoại vừa được người khác nhận.<br>- Kiểm tra phiên bản hội thoại trước khi gửi cập nhật và khi nhận dữ liệu từ REST hoặc WebSocket. Bổ sung trường hợp phản hồi cũ đến sau tin mới làm sai số tin chưa đọc. | 15/12/2026 | 15/12/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[DynamoDB conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| 4 | - Sửa trường hợp một câu trả lời xuất hiện hai lần khi sự kiện WebSocket về trước phản hồi gửi tin. Viết các kịch bản Playwright cho luồng tin nhắn từ MF-01 đến MF-11.<br>- Thêm chức năng xuất CSV và tính p50, p95 riêng cho từng nhóm thao tác. | 16/12/2026 | 16/12/2026 | [Playwright](https://playwright.dev/docs/mock)<br>[API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) |
| 5 | - Sửa nút tải thêm khi API trả về một trang rỗng nhưng vẫn còn `nextToken`. Em cũng viết công cụ tổng hợp kết quả Playwright và đối chiếu các tệp CSV. | 17/12/2026 | 17/12/2026 | [Phân trang với DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html)<br>[Đo hiệu năng](../../5-workshop/4-testing-demo/4-performance-demo-video/) |
| 6 | - Đo thời gian gửi và nhận 20 tin WebChat trên bản #11. Sau khi nhóm chuyển sang #14, em kiểm tra Telegram hai chiều, tải lại lịch sử và chạy các ca còn lại với dữ liệu thử đã chuẩn bị.<br>- Hỗ trợ backend kiểm tra quyền kết nối WebSocket. Em viết bài kiểm thử để xác nhận khi hai kết nối dùng cùng một vé thì chỉ một kết nối được chấp nhận. | 18/12/2026 | 18/12/2026 | [Luồng tin nhắn](../../5-workshop/4-testing-demo/1-message-flow/)<br>[Kết quả R1810](../../5-workshop/4-testing-demo/4-performance-demo-video/)<br>[Backend PR #11](https://github.com/YuuuuBin2k5/fcaj-omniinbox-backend/pull/11) |
| 7 | - Sửa cảnh báo ghi nhầm Telegram trong hội thoại WebChat. Bổ sung bước kiểm tra tên kênh vào Playwright rồi chạy lại hai ca MF-11 trên #15. Em cũng quay các thao tác trên Portal và AWS Console cho video demo. | 19/12/2026 | 19/12/2026 | [Giao diện trên CloudFront](../../5-workshop/3-manual-deployment/5-frontend/)<br>[Minh chứng MF-11](../../5-workshop/4-testing-demo/1-message-flow/) |
| CN | - Thu âm lời thuyết minh, rà lại phụ đề và hình ảnh của 19 cảnh demo. Đối chiếu nhật ký với lịch sử Git, ghép Proposal và Workshop vào báo cáo cá nhân, kiểm tra đường dẫn ảnh và tệp CSV ở cả hai ngôn ngữ. | 20/12/2026 | 20/12/2026 | [Proposal](../../2-proposal/)<br>[Workshop](../../5-workshop/) |

### Kết quả đạt được tuần 12

* **Trên máy cá nhân.** Ngày 16/12, bản `7eb7bf5` đạt 82/82 bài kiểm thử đơn vị và 21/21 bài Playwright dùng dữ liệu mô phỏng. Em kiểm tra cả trường hợp một nhân viên khác nhận hội thoại khi em đang gõ. Khi API trả `409`, ô trả lời vẫn giữ bản nháp để em đọc lại trước khi quyết định làm gì tiếp theo.
* **Đo WebChat trên AWS.** Trong lượt R1810, Portal nhận đủ 20 tin. Thời gian phản hồi của webhook ở p95 là 641,8 ms. Tính từ lúc gửi đến khi Portal nhận sự kiện WebSocket, p95 là 1.505 ms. Ban đầu em hay nhìn thời gian ở tab gửi. Lần này em mở riêng một phiên nhận để đo đúng lúc tin đến.
* **Nghiệm thu cùng nhóm.** Lượt R1812 trên bản #14 đạt 17/17 bài. Khi xem lại ảnh, em vẫn thấy cảnh báo của WebChat ghi nhầm Telegram. Lúc viết bài kiểm thử, em đã kiểm tra xem ứng dụng có tự gửi lại tin không nhưng lại bỏ sót tên kênh. Trên bản #15, em chạy lại riêng hai ca `SENDING` và `UNKNOWN`. Cả hai đều đạt (2/2), hiện đúng kênh và không phát sinh yêu cầu gửi thêm tin.
* **Báo cáo và video demo.** Em rà lại lời thuyết minh, phụ đề và hình ảnh của 19 cảnh trong [video demo OmniInbox](https://www.youtube.com/watch?v=oyU8aZz6aiY). Em cũng kiểm tra các đường dẫn đến ảnh và tệp CSV trong cả hai bản báo cáo để người đọc có thể đối chiếu số liệu với từng lượt thử.
