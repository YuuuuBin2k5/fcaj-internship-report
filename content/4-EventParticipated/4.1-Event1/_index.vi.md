---
title: "Event 1"
weight: 1
chapter: false
pre: "<b>4.1. </b>"
---

# Bài thu hoạch: FCAJ Community Day

**Thông tin sự kiện**

* **Tên sự kiện:** FCAJ Community Day
* **Thời gian:** 09:00–12:00, thứ Bảy, ngày 31/10/2026 (GMT+7).
* **Địa điểm:** Bitexco Financial Tower, Thành phố Hồ Chí Minh.
* **Vai trò:** Người tham dự.
* **Video:** [First Cloud AI Journey: Community Day 31/10](https://www.youtube.com/watch?v=qRSxBAPYttM) trên kênh AWS Study Group.

### Mục Đích Của Sự Kiện

* Giúp sinh viên mới bắt đầu học AWS biết cách chọn tài liệu, thực hành qua các bài lab và chuẩn bị cho dự án thực tập.
* Chia sẻ kinh nghiệm dùng AI trong quá trình phát triển phần mềm và duy trì việc đóng góp cho các dự án mã nguồn mở.
* Minh họa cách lựa chọn dịch vụ AWS qua ba ví dụ thực tế gồm một web game, một trang trắc nghiệm và một ứng dụng tạo nội dung bằng AI.

### Danh Sách Diễn Giả

* **Minh Tuấn** – Sinh viên Đại học FPT, thực tập sinh FCAJ. Chia sẻ lộ trình học AWS cho người mới.
* **Đức (Henry)** – Head of Engineering. Chia sẻ cách nhóm của anh đưa AI vào quy trình phát triển phần mềm.
* **Khanh Duong** – Thực tập sinh FCAJ. Giới thiệu dự án web game sau ba tháng thực tập.
* **Thịnh Nguyễn** – Cloud Engineer. Trình bày về AWS Lambda Web Functions.
* **Luong Cam Dao** – Chia sẻ cách xây dựng hệ thống xử lý bất đồng bộ với Amazon SQS.
* **Hưng Trần** – Người đóng góp cho dự án AWS CDK. Chia sẻ kinh nghiệm bắt đầu và duy trì việc đóng góp mã nguồn mở.

### Nội Dung Nổi Bật

#### Lộ trình học AWS cho người mới

* Minh Tuấn gợi ý học kiến thức nền tảng trên **AWS Skill Builder**, làm bài kiểm tra ngắn rồi chọn bài lab tương ứng của AWS Study Group. Bạn cũng giới thiệu AWS Cloud Quest để thực hành qua các tình huống trong trò chơi.
* Sau mỗi bài lab, người học có thể ghi lại lỗi, cách khắc phục và những tài nguyên cần xóa. Các ghi chú này có thể dùng để viết bài chia sẻ trên AWS Builder Center.

#### Ứng dụng AI trong quá trình phát triển phần mềm

* Anh Đức kể cách nhóm dùng AI từ lúc thảo luận ý tưởng. Khi chưa chốt giải pháp, nhóm đặt câu hỏi mở để xem xét nhiều phương án trước khi bắt đầu viết mã.
* Khi AI đề xuất thay đổi giao diện, nhóm dùng kiểm thử đầu cuối, ảnh trước và sau khi sửa hoặc video thao tác để kiểm tra lại luồng sử dụng. Nhóm cũng chuyển các tác vụ kiểm tra mã và cập nhật cấu trúc cơ sở dữ liệu lên máy chủ chung để giảm thời gian chờ trên máy cá nhân.

#### Ba tháng thực tập qua dự án web game

* Trong phần demo trò chơi thẻ bài theo lượt, người chơi có thể tạo bộ bài, đấu với nhau và xem thứ hạng. Ứng dụng dùng Lambda và DynamoDB để xử lý thao tác trong trận. Khi nhiều trận kết thúc cùng lúc, SQS giúp đưa kết quả vào hàng đợi để xử lý dần.
* Một chi tiết em nhớ là cách nhóm xử lý lượt chơi hết giờ. Việc liên tục kiểm tra hàng đợi phát sinh nhiều lượt gọi ngay cả khi chưa có tin. Nhóm chuyển phần theo dõi thời gian sang **Amazon EventBridge**.
* Diễn giả cũng chia sẻ kinh nghiệm tách quyền IAM theo từng chức năng, quản lý thông tin bí mật bằng AWS Secrets Manager và dùng AWS CDK để mô tả hạ tầng.

#### AWS Lambda Web Functions

* Anh Thịnh dùng trang trắc nghiệm tính cách MBTI chạy với CloudFront và Lambda Web Functions để minh họa cách một môi trường thực thi xử lý nhiều yêu cầu HTTP đồng thời.
* Trong lần demo, yêu cầu đầu tiên mất khoảng **186 ms**, các yêu cầu tiếp theo mất khoảng **13 ms**. Qua đó, em dễ hình dung hơn về thời gian khởi tạo môi trường Lambda (*cold start*). Các số đo này chỉ phản ánh lần chạy trong buổi chia sẻ.

#### Xử lý bất đồng bộ với Amazon SQS

* Trong ví dụ của Luong Cam Dao, người dùng phải chờ Amazon Bedrock tạo xong nội dung mới nhận được phản hồi. Sau khi thêm SQS, API đưa yêu cầu vào hàng đợi và trả trạng thái `pending`. Một tiến trình khác tiếp tục xử lý tác vụ.
* Qua phần demo tạo hàng đợi, gửi và nhận tin trên AWS Console và bằng mã nguồn, em thấy cách một tin nhắn được lấy ra để xử lý. Diễn giả cũng giải thích khi nào cần giữ thứ tự tin trong cùng một nhóm bằng hàng đợi FIFO.
* Trong thời gian *visibility timeout*, tin đã nhận tạm thời bị ẩn. Nếu xử lý lâu hơn dự kiến, tiến trình có thể gia hạn khoảng thời gian này. Những tin thất bại nhiều lần có thể được chuyển sang hàng đợi riêng (*dead-letter queue*) để kiểm tra.

#### Bắt đầu đóng góp mã nguồn mở

* Anh Hưng gợi ý tìm các issue có nhãn `good first issue` hoặc nhận một đầu việc nhỏ trong đợt chỉnh sửa mã nguồn đã có sẵn danh sách công việc.
* Từ kinh nghiệm đóng góp cho AWS CDK, anh chia sẻ cách theo dõi các tính năng AWS mới, kiểm tra dự án đã hỗ trợ chưa và gửi một pull request nhỏ để người duy trì dự án dễ xem xét.

### Những Gì Học Được

#### Cách học và phát triển nghề nghiệp

Em có thể bắt đầu một bài lab bằng một câu hỏi cụ thể. Chẳng hạn, khi học SQS, em muốn biết điều gì xảy ra nếu chương trình nhận được tin rồi dừng giữa chừng. Câu hỏi này giúp em biết cần quan sát gì khi thực hành và nên đọc tiếp phần nào trong tài liệu.

#### Lựa chọn dịch vụ theo bài toán

Trong cùng một trò chơi, việc xử lý kết quả của nhiều trận và việc xác định thời điểm hết lượt có yêu cầu khác nhau. SQS phù hợp để giữ các kết quả đang chờ xử lý. Với việc hết lượt, điều cần quan tâm là lúc nào hệ thống phải thực hiện hành động tiếp theo. Đây là lý do em nhớ ví dụ nhóm chuyển sang EventBridge.

#### Kiểm tra thay đổi trong phần mềm

Qua phần chia sẻ về AI và mã nguồn mở, em học được cách trình bày một thay đổi để người khác có thể kiểm tra lại. Một mô tả ngắn về lỗi, các bước tái hiện và kết quả sau khi sửa sẽ giúp người đọc hiểu vì sao cần thay đổi đoạn mã đó.

### Ứng Dụng Vào Công Việc

* **Theo dõi một tin nhắn.** Khi làm OmniInbox ở các tuần sau, em xác định [ba mốc cần theo dõi](../../1-worklog/1.10-week10/) từ Customer Simulator đến Agent Portal. Đó là lúc khách bấm gửi, lúc API trả về `QUEUED` và lúc nhân viên nhìn thấy tin. Nếu chỉ đo đến lúc API phản hồi, em sẽ bỏ qua thời gian người nhận còn phải chờ.
* **Kiểm tra tin bị lặp.** Trong bản mô phỏng, em gặp trường hợp một câu trả lời xuất hiện hai lần khi sự kiện WebSocket về trước phản hồi HTTP. Em đối chiếu mã tin nhắn và kiểm tra lại lịch sử sau khi tải lại trang. Cách này còn giúp phát hiện trường hợp tổng số tin vẫn đúng nhưng một tin bị thiếu và một tin khác bị lặp.
* **Viết kịch bản kiểm thử.** Trong [tuần 12](../../1-worklog/1.12-week12/), em dùng Playwright để mô phỏng hai nhân viên cùng nhận một hội thoại. Ngoài việc kiểm tra phản hồi `409`, em còn kiểm tra xem người bị từ chối nhận hội thoại có giữ được nội dung đang gõ hay không.

### Trải nghiệm trong event

#### Theo dõi hai bản demo

Ở phần web game, em chú ý đến tính năng tự chuyển lượt khi người chơi không thao tác. Từ phía người chơi, em chỉ thấy lượt chơi được chuyển cho đối thủ. Nghe Khanh Duong kể về số lần hệ thống phải kiểm tra hàng đợi, em mới thấy cách cài đặt một bộ đếm giờ cũng ảnh hưởng đến chi phí. Đến phần trắc nghiệm MBTI, em lại có dịp quan sát một chi tiết khác của backend qua thời gian chờ ở lần truy cập đầu tiên.

#### Điều em tìm hiểu thêm sau buổi chia sẻ

Em nhớ nhất ví dụ dùng SQS cho tác vụ tạo nội dung bằng Amazon Bedrock. Lúc nghe đến trạng thái `pending`, em thắc mắc nếu chương trình đã nhận việc nhưng dừng giữa chừng thì yêu cầu của người dùng sẽ đi đâu.

Khi viết lại nội dung buổi chia sẻ trong [Worklog tuần 6](../../1-worklog/1.6-week6/), em đọc thêm về *visibility timeout*. Em hiểu rằng nếu tiến trình chưa xóa tin trước khi hết thời gian này, SQS có thể giao lại tin. Từ đó, mỗi khi xem một luồng xử lý bất đồng bộ, em thường tự hỏi nếu cùng một yêu cầu được xử lý hai lần thì người dùng sẽ thấy gì.

#### Một số hình ảnh khi tham gia sự kiện

![Ảnh check-in tại FCAJ Community Day ngày 31/10/2026]({{< asset "images/events/community-day-31-10.png" >}})

*FCAJ Community Day, Bitexco Financial Tower, TP. Hồ Chí Minh, ngày 31/10/2026.*
