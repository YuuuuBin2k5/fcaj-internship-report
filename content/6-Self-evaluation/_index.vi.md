---
title: "Tự đánh giá"
weight: 6
chapter: false
pre: "<b>6. </b>"
---

Lúc mới làm OmniInbox, em thường mở hai tab, gửi được một tin qua lại là thấy khá yên tâm. Đến khi thử với hai nhân viên cùng nhận một hội thoại, em mới tự hỏi nếu thao tác bị từ chối thì câu trả lời vừa gõ có còn đó không?

Em dựa vào những việc mình đã làm đến ngày 20/12/2026 để tự đánh giá.

| STT | Tiêu chí | Em tự nhận xét | Tốt | Khá | Trung bình |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Em làm được giao diện React và kết nối với Cognito, REST, WebSocket. Khi gặp lỗi ở lớp hạ tầng, em vẫn cần trao đổi thêm với các bạn phụ trách. | ☐ | ☑ | ☐ |
| 2 | **Khả năng học hỏi** | Từ bản mô phỏng trên máy, em học cách theo dõi cùng một tin qua trình duyệt, CloudWatch và lịch sử hội thoại. | ☑ | ☐ | ☐ |
| 3 | **Chủ động** | Trong lúc chờ tích hợp, em viết sẵn các bài Playwright để nhóm có thể thử từng luồng. | ☑ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Em theo sát lỗi hiển thị sai tên kênh đến khi kiểm tra lại được trên bản đang chạy ở CloudFront. | ☑ | ☐ | ☐ |
| 5 | **Kỷ luật** | Em lưu kết quả theo từng lượt chạy. Có lần em đã lưu CSV nhưng thiếu ảnh chụp ngay lúc đo. | ☐ | ☑ | ☐ |
| 6 | **Tính cầu tiến** | Sau khi trao đổi với bạn làm backend, em bổ sung bước kiểm tra phiên bản hội thoại trước khi cập nhật. | ☑ | ☐ | ☐ |
| 7 | **Giao tiếp** | Em mô tả được cách tái hiện lỗi, nhưng đôi lúc báo cáo quá dài nên bạn đọc khó thấy ngay việc cần phối hợp. | ☐ | ☑ | ☐ |
| 8 | **Hợp tác nhóm** | Em cùng các bạn thống nhất lúc nào được thử gửi lại một tin lỗi để mọi người kịp lưu trạng thái ban đầu. | ☑ | ☐ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Trước khi đưa ảnh AWS Console vào báo cáo, em rà lại những thông tin cần làm mờ. | ☑ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Em tái hiện trường hợp WebSocket báo tin đến trước phản hồi gửi, rồi sửa lỗi hiển thị hai lần cùng một tin. | ☑ | ☐ | ☐ |
| 11 | **Đóng góp vào dự án/tổ chức** | Ngoài Portal và Simulator, em viết công cụ xuất CSV và chuẩn bị hướng dẫn kiểm tra lại luồng tin nhắn. | ☑ | ☐ | ☐ |
| 12 | **Tổng thể** | Em đã theo phần giao diện từ lúc làm thử đến khi chạy trên AWS. Em còn cần luyện cách phân tích lỗi và bàn giao kết quả gọn hơn. | ☐ | ☑ | ☐ |

### Điều em muốn cải thiện

**Chuẩn bị minh chứng trước khi chạy thử.** Ở lượt R1809, em có số liệu nhưng thiếu ảnh gốc của hai bảng REST và WebSocket. Đến lượt R1810 em mới chụp đủ. Lần sau em sẽ ghi trước tên những màn hình cần chụp và kiểm tra lại ngay khi hai phiên trình duyệt vẫn còn mở.

**Báo lỗi ngắn và đúng phạm vi.** Ở bài MF-10, em có thể xác nhận Portal chỉ hiện một tin. Muốn biết hai hàm Lambda ghi dữ liệu theo thứ tự nào, nhóm phải kiểm tra riêng. Khi báo lỗi, em sẽ ghi trước phiên bản, cách tái hiện và kết quả em quan sát được, sau đó mới nêu phần cần bạn khác kiểm tra.

Nhóm em ghi lại hai trường hợp này ở [phần đo hiệu năng](../5-workshop/4-testing-demo/4-performance-demo-video/) và [phần kiểm thử luồng tin](../5-workshop/4-testing-demo/1-message-flow/).
