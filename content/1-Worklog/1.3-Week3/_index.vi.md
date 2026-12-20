---
title: "Worklog Tuần 3"
weight: 3
chapter: false
pre: "<b>1.3. </b>"
---

### Mục tiêu tuần 3

* Tìm hiểu cách quản lý quyền bằng IAM User, Group, Policy và Role.
* Tìm hiểu cách cấp quyền qua nhóm và cách chuyển role trên AWS Console.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | So sánh tài khoản root với IAM user và xem cách quản lý người dùng theo nhóm. | 12/10/2026 | 12/10/2026 | [IAM — phần giới thiệu](https://000002.awsfcaj.com/) |
| 2 | Đọc policy mẫu, đánh dấu các trường `Effect`, `Action` và `Resource`.<br>*Ôn tập* — Chọn một câu lệnh trong policy và xác định thao tác, tài nguyên và điều kiện áp dụng nếu có. | 12/10/2026 | 12/10/2026 | [Đọc policy](https://000002.awsfcaj.com/1-introduction/1.2-iam-policy/) |
| 4 | Theo dõi các bước tạo `AdminGroup`, gắn policy cho nhóm và thêm `AdminUser`.<br>Xem cách đăng nhập bằng IAM user và kiểm tra quyền được cấp qua nhóm.<br>*Ôn tập* — So sánh quyền gắn trực tiếp cho một người dùng với quyền nhận qua nhóm. Khi bỏ người dùng khỏi nhóm, quyền nào có thể vẫn còn? | 14/10/2026 | 14/10/2026 | [IAM — tạo Group và User](https://000002.awsfcaj.com/)<br>[IAM User và Group](https://000002.awsfcaj.com/1-introduction/1.1-group-user/) |
| 6 | Đọc ví dụ chuyển từ `OperatorUser` sang `AdminRole` bằng Switch Role.<br>*Ôn tập* — Đối chiếu danh tính đang dùng trước và sau khi chuyển role để tránh thử quyền bằng nhầm phiên. | 16/10/2026 | 16/10/2026 | [Chuyển role](https://000002.awsfcaj.com/4-switch-roles/4.3-switchrole/) |
| 6 | Đối chiếu trust policy với permissions policy của role và xem thứ tự dọn dẹp tài nguyên IAM sau bài lab.<br>*Ôn tập* — Tách hai câu hỏi khi đọc cấu hình của Lambda. Dịch vụ nào được nhận role và hàm được làm gì sau đó? | 16/10/2026 | 16/10/2026 | [IAM — Role, Switch Role và cleanup](https://000002.awsfcaj.com/)<br>[IAM Role](https://000002.awsfcaj.com/1-introduction/1.3-iam-role/) |

### Kết quả đạt được tuần 3

* Qua ví dụ `AdminGroup` và `AdminUser`, em hiểu cách cấp cùng một bộ quyền cho nhiều người. Khi thêm một IAM user vào nhóm, người đó được hưởng các quyền mà policy của nhóm cho phép.
* Khi đọc một policy, em xem `Effect` để biết quy tắc cho phép hay từ chối, sau đó đối chiếu `Action` với `Resource` để biết thao tác đó áp dụng cho tài nguyên nào.
* Phần Switch Role giúp em phân biệt hai câu hỏi dễ nhầm. Trust policy xác định ai được phép đảm nhận role, còn permissions policy quy định những thao tác được phép thực hiện với role đó.
* **Đọc một yêu cầu bị từ chối.** Ví dụ, nếu người dùng xem được danh sách máy EC2 nhưng không bật được máy, em sẽ kiểm tra riêng quyền cho thao tác bật máy. Việc xem được danh sách chỉ xác nhận quyền đọc.
* **Phân biệt hai thời điểm kiểm tra quyền.** Nếu không chuyển được sang role, em sẽ xem ai được phép sử dụng role đó. Nếu đã chuyển được nhưng vẫn không bật được EC2, em sẽ xem các quyền của phiên hiện tại. Đây cũng là cách đọc [ví dụ Lambda điều khiển EC2 ở tuần 8](../1.8-week8/).
