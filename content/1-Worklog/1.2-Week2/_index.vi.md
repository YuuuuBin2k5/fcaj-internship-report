---
title: "Worklog Tuần 2"
weight: 2
chapter: false
pre: "<b>1.2. </b>"
---

### Mục tiêu tuần 2:

* Tìm hiểu cách quản lý quyền bằng IAM User, Group, Policy và Role.
* Tìm hiểu cách cấp quyền qua nhóm và cách chuyển role trên AWS Console.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - So sánh tài khoản root với IAM user và xem cách quản lý người dùng theo nhóm.<br>- Đọc policy mẫu, đánh dấu các trường `Effect`, `Action` và `Resource`. | 12/10/2026 | 12/10/2026 | [IAM — phần giới thiệu](https://000002.awsfcaj.com/) |
| 4 | - Theo dõi các bước tạo `AdminGroup`, gắn policy cho nhóm và thêm `AdminUser`.<br>- Xem cách đăng nhập bằng IAM user và kiểm tra quyền được cấp qua nhóm. | 14/10/2026 | 14/10/2026 | [IAM — tạo Group và User](https://000002.awsfcaj.com/) |
| 6 | - Đọc ví dụ chuyển từ `OperatorUser` sang `AdminRole` bằng Switch Role.<br>- Đối chiếu trust policy với permissions policy của role và xem thứ tự dọn dẹp tài nguyên IAM sau bài lab. | 16/10/2026 | 16/10/2026 | [IAM — Role, Switch Role và cleanup](https://000002.awsfcaj.com/) |

### Kết quả đạt được tuần 2:

* Qua ví dụ `AdminGroup` và `AdminUser`, em hiểu cách cấp cùng một bộ quyền cho nhiều người. Khi thêm một IAM user vào nhóm, người đó được hưởng các quyền mà policy của nhóm cho phép.
* Khi đọc một policy, em xem `Effect` để biết quy tắc cho phép hay từ chối, sau đó đối chiếu `Action` với `Resource` để biết thao tác đó áp dụng cho tài nguyên nào.
* Phần Switch Role giúp em phân biệt hai câu hỏi dễ nhầm. Trust policy xác định ai được phép đảm nhận role, còn permissions policy quy định những thao tác được phép thực hiện với role đó.
