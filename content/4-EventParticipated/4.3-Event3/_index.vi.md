---
title: "Event 3"
weight: 3
chapter: false
pre: "<b>4.3. </b>"
---

# Bài thu hoạch: AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City

**Thông tin sự kiện**

* **Tên sự kiện:** AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City
* **Thời gian:** 09:00–12:00, thứ Bảy, ngày 05/12/2026 (GMT+7).
* **Địa điểm:** Tầng 26, Bitexco Financial Tower, Thành phố Hồ Chí Minh.
* **Vai trò:** Người tham dự và thí sinh Mini-Hackathon (phụ trách Frontend).
* **Sản phẩm nhóm:** [Take Ownership Web Shop](https://github.com/truongvi-ute/take-ownership) — thực hiện cùng thành viên **Nguyễn Đoàn Trường Vĩ** (Backend) và **Đào Nguyễn Nhật Anh** (Frontend).
* **Trang sự kiện:** [AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City](https://luma.com/2ji5zv18) trên Luma.
* **Video:** [AWS Re:invent Watch and Build Party](https://www.youtube.com/watch?v=khOaNuF2U58) trên kênh AWS Study Group.

### Mục Đích Của Sự Kiện

* Cập nhật các điểm mới về công cụ phát triển phần mềm có AI hỗ trợ từ AWS re:Invent 2026, trọng tâm là **Kiro** (lấy cảm hứng từ phiên `DVT207`: *Learn new AI development skills with Kiro*).
* Giới thiệu quy trình **AI-DLC** (*AI-Driven Development Lifecycle*) và minh họa cách Kiro Crew cùng Kiro Bot quản lý ngữ cảnh, bước xác nhận của lập trình viên và tệp lưu trữ quyết định xuyên suốt dự án.
* Tổ chức **Build Time** — Mini-Hackathon kéo dài 90 phút để các nhóm xây dựng ứng dụng fullstack trong giới hạn 50 credit và chia sẻ kho mã nguồn cùng bài tổng kết với cộng đồng.

### Danh Sách Diễn Giả

* **Anh Tịnh** – AWS Community Builder. Trình bày chuyên đề *Kiro & AI-DLC*, điểm qua cập nhật Kiro từ AWS re:Invent 2026 và demo trực tiếp Kiro Crew, Agent Harness cùng Kiro Bot.
* **Đội ngũ đồng tổ chức và điều phối** – AWS First Cloud AI Journey và AWS Student Builder Group HUFLIT, cùng các host sự kiện (IT An, Danh Hoàng Hiếu Nghị) và nhóm điều phối tại chỗ (MC, anh Kiệt, anh Lực). Phổ biến thể lệ Mini-Hackathon, hỗ trợ thiết lập tài khoản Kiro và điều phối phần nộp bài, Lucky Draw.

### Nội Dung Nổi Bật

#### Cập nhật Kiro từ AWS re:Invent 2026 (DVT207)

* Phần *From Watch to Build* tổng hợp các điểm mới lấy cảm hứng từ phiên `DVT207` (*Learn new AI development skills with Kiro*): **Kiro Web**, **Kiro cho iOS và Android**, bộ nhớ (*Kiro memories*) đồng bộ giữa các thiết bị, **Kiro Crew** và không gian làm việc nhóm **Kiro Crew for Teams**.
* Người tham dự đăng nhập Kiro Crew bằng tài khoản Google/Gmail để nhận **50 credit miễn phí** và dùng thử nhiều mô hình khác nhau (như Claude, OpenAI/ChatGPT và các mô hình của Amazon).

#### Kiro & AI-DLC: Mô hình làm việc có kiểm soát với AI

* Diễn giả ví von rõ vai trò từng thành phần: **Model** giống bộ não của người đầu bếp, **Harness** là căn bếp cùng công thức và dụng cụ, còn **Kiro** chính là lớp harness bao quanh mô hình.
* Vấn đề thường gặp khi trò chuyện quá lâu với AI được minh họa bằng hình ảnh chú cá vàng: khi dự án phình to và cuộc hội thoại kéo dài, AI dễ quên các quyết định đã thống nhất từ đầu (*context drift*) và tự động nén ngữ cảnh khi cửa sổ ngữ cảnh đạt ngưỡng cao (~70%).
* **AI-DLC tóm gọn trong một câu:** AI đề xuất và đặt câu hỏi → lập trình viên trả lời và phê duyệt → chỉ sau đó mới chuyển sang bước tiếp theo → **mọi quyết định đều được lưu thành tệp**.

#### Demo trực tiếp Kiro Crew, Agent Harness và Kiro Bot

* Trong phần demo, diễn giả cấu hình thêm MCP server ngay qua khung trò chuyện (chẳng hạn Figma MCP) và mở mục Settings để chuyển đổi **Agent Harness** bên dưới (như Claude Code, OpenCode với mô hình cục bộ hoặc Amazon Ergo) mà vẫn giữ nguyên phiên làm việc đang mở khi sắp hết credit.
* **Kiro Bot** được trình bày như một trợ lý điều phối: thay vì nhồi mọi yêu cầu nghiên cứu và trao đổi phụ vào một luồng chat duy nhất, bot tạo các phiên con tách biệt để tra cứu rồi gom kết quả gọn gàng về luồng chính. Phần demo cũng giới thiệu các chế độ quyền của workspace (`Normal`, `Read-only`, `Yolo`) và cách lưu lại *Memory / Lessons Learned*.

#### Build Time – Thử thách Take Ownership trong 90 phút

* Đề bài chính thức yêu cầu xây dựng **Take Ownership**, một web shop bán laptop, điện thoại và máy tính bảng tân trang bằng **Kiro** kết hợp quy trình **AgentWorks** (hai pha **Define** / **Deliver** với `.kiro/steering/` và `agentworks-docs/`) trên stack cố định: **React 18 + TypeScript + Vite** (frontend), **Python 3.12 + FastAPI + SQLite/SQLAlchemy Core** (backend) và bốn lệnh gốc `npm install`, `npm run dev`, `npm run seed`, `npm test` (chạy Vitest, pytest và Playwright E2E) trong giới hạn 90 phút và 50 credit.
* Bài nộp gồm kho mã nguồn GitHub công khai có commit trong ngày, tệp `SUBMISSION.md` và bài đăng LinkedIn hoặc AWS Builder Center kèm hashtag của sự kiện gửi qua Google Form để ban tổ chức chấm sau buổi (ghi nhận khoảng 51 bài nộp trước khi đóng cổng).
* Khép lại buổi sáng là phần quay số **Lucky Draw** theo hình thức đua vịt (*Duck Race*) sôi động và trao quà sự kiện như bình nước, PopSocket, túi tote và áo thun Student Builder Group.

#### Phần Frontend của nhóm trên sản phẩm Take Ownership

* **Phân công nhóm:** Em phối hợp với **Nguyễn Đoàn Trường Vĩ** trên cùng kho mã nguồn [take-ownership](https://github.com/truongvi-ute/take-ownership) — Trường Vĩ phụ trách API backend (FastAPI, quy tắc tồn kho và phí vận chuyển), còn em phụ trách giao diện người dùng (React, TypeScript, Vite) và ghép luồng qua nhánh phát triển cùng pull request.
* **Giao diện cửa hàng và quản trị:** Hoàn thiện trọn bộ màn hình bắt buộc gồm trang chủ (`Home`) hiển thị lưới 10 thiết bị mẫu kèm nhãn tình trạng máy (`GradeBadge`), phần trăm pin, tìm kiếm/lọc theo danh mục và tình trạng, hiển thị hết hàng; trang chi tiết (`ProductPage`) có thanh pin, tồn kho và chọn số lượng; giỏ hàng (`CartPage`) đồng bộ số lượng trên thanh điều hướng cùng tạm tính và phí giao hàng (miễn phí từ `500.000 đ`, dưới mức này `30.000 đ`); trang thanh toán (`CheckoutPage`) kiểm tra trường bắt buộc và trang xác nhận mã đơn (`ConfirmationPage`); cùng hai trang quản trị sản phẩm (`AdminProducts`) và danh sách đơn hàng (`AdminOrders`).
* **Xử lý lỗi tích hợp và phạm vi nộp bài:** Trong giờ thi, hai thành viên liên tục đối chiếu hợp đồng giữa giao diện và API để sửa các lỗi thực tế như tiền tố `/api`, đường dẫn ảnh bị lặp `/images/`, lỗi tham số `URLSearchParams` làm trống danh sách sản phẩm và lệch slug lọc danh mục (`may-tinh-bang`), sau đó kiểm chứng bằng `npm test` (Vitest cho định dạng tiền tệ, pytest ở phía backend và Playwright E2E đặt hàng đầu cuối). Theo `SUBMISSION.md`, nhóm hoàn thành đầy đủ các tính năng bắt buộc trong 90 phút; các phần mở rộng như lưu giỏ hàng bằng `localStorage`, tra cứu đơn hàng (`OrderLookup`), trang tổng quan quản trị (`AdminOverview`), trang 404 và tinh chỉnh giao diện được tiếp tục hoàn thiện sau mốc nộp chính.

### Những Gì Học Được

#### Tách rõ vai trò giữa mô hình AI và quy trình bao quanh

Điều đáng nhớ nhất với em là chất lượng đầu ra khi làm việc cùng AI không chỉ phụ thuộc vào việc đổi sang mô hình mới nhất, mà nằm nhiều ở lớp harness bao quanh nó. Khi có quy tắc rõ ràng, công cụ phù hợp qua MCP và bước dừng để người dùng kiểm duyệt, công cụ AI mới hỗ trợ ổn định qua nhiều lượt thay đổi.

#### Lưu quyết định vào tệp để tránh trôi ngữ cảnh

Hình ảnh "con cá vàng" giải thích rất trúng lý do vì sao càng chat dài thì AI càng dễ làm lệch yêu cầu ban đầu. Việc ghi lại yêu cầu, trường hợp biên và quy tắc đã chốt vào tệp trong repository giúp mọi phiên làm việc mới đều có chung một điểm xuất phát đáng tin cậy.

#### Làm việc kỷ luật trong giới hạn thời gian và tài nguyên

Thể lệ 90 phút cùng mức trần 50 credit buộc nhóm phải chốt sớm các luồng bắt buộc trước khi nghĩ đến tính năng mở rộng. Qua sản phẩm Take Ownership, em thấy rõ việc thống nhất hợp đồng API và định dạng URL giữa frontend và backend ngay từ đầu giúp tránh tắc nghẽn phút chót, để còn thời gian chạy `npm test` kiểm chứng luồng đặt hàng thật.

### Ứng Dụng Vào Công Việc

* **Lưu cấu hình và quy tắc kiểm tra thành tệp trong repo:** Áp dụng nguyên tắc *everything saved to files* khi hoàn thiện cấu hình môi trường Sydney (`ap-southeast-2`), giữ bước kiểm tra URL CloudFront `/prod` trước khi build ở [tuần 11](../../1-worklog/1.11-week11/) và viết hướng dẫn song ngữ cho phần giao diện ở [tuần 12](../../1-worklog/1.12-week12/) thay vì chỉ trao đổi rời rạc qua tin nhắn. Kinh nghiệm bắt sớm lỗi tiền tố `/api`, tham số truy vấn và lệch slug danh mục ở Take Ownership cũng giúp em chặt chẽ hơn khi kiểm tra cấu hình URL của OmniInbox.
* **Tách từng đầu việc nhỏ và kiểm tra xong mới bước tiếp:** Khi sửa các tình huống dễ phát sinh lỗi trên Agent Portal ở [tuần 12](../../1-worklog/1.12-week12/) — giữ bản nháp khi gặp mã `409`, đối chiếu phiên bản hội thoại trước khi ghi dữ liệu và chống hiển thị trùng tin khi sự kiện WebSocket về trước phản hồi HTTP — em tách gọn từng thay đổi để dễ rà soát và tránh làm ảnh hưởng luồng khác.
* **Kiểm chứng thay đổi bằng kịch bản tự động:** Tiếp nối cách chạy Playwright E2E đặt hàng ở Take Ownership và tinh thần duyệt từng bước của AI-DLC, em kết hợp bộ kịch bản Playwright từ `MF-01` đến `MF-11` cùng 82 bài kiểm thử đơn vị trong [tuần 12](../../1-worklog/1.12-week12/), bảo đảm mỗi bản sửa giao diện đều được xác nhận lại bằng kết quả chạy thực tế.

### Trải nghiệm trong event

#### Ấn tượng với ví dụ "con cá vàng" và bản demo Kiro Crew

Trong phần *Kiro & AI-DLC*, slide con cá vàng khiến nhiều người trong phòng bật cười vì đúng với trải nghiệm hằng ngày khi nhờ AI sửa code trên một cuộc trò chuyện quá dài. Đến lúc xem anh Tịnh demo Kiro Bot tách các phiên con độc lập để tra cứu và chuyển đổi `Agent Harness` ngay trong Settings, em thấy rõ hơn cách tổ chức công cụ AI như một quy trình có kiểm soát thay vì để một cửa sổ chat phình to dần khó theo dõi.

#### 90 phút Build Time cùng Trường Vĩ và phần Lucky Draw

Sáng thứ Bảy ngày 05/12 ở tầng 26 Bitexco — cuối [tuần 10](../../1-worklog/1.10-week10/), trước khi em tiếp tục làm giao diện OmniInbox ở [tuần 11](../../1-worklog/1.11-week11/) — là trải nghiệm làm việc nhóm rất đáng nhớ khi em cùng **Nguyễn Đoàn Trường Vĩ** bắt tay dựng **Take Ownership** trong 90 phút. Hai đứa chia rõ Backend/Frontend trên cùng kho GitHub, liên tục tạo nhánh và duyệt pull request để ghép giao diện với API. Khoảnh khắc căng thẳng nhưng vui nhất là lúc cùng rà lại tiền tố `/api`, lỗi lặp đường dẫn `/images/`, bug `URLSearchParams` và lệch slug `may-tinh-bang` ngay trước giờ chốt `SUBMISSION.md`, rồi thở phào khi cả luồng đặt hàng chạy thông suốt từ đầu đến cuối. Hết giờ thi, màn đua vịt Lucky Draw làm cả phòng hào hứng hẳn lên trước khi chụp ảnh kỷ niệm cùng bạn bè với những món quà re:Invent 2026 trên tay, khép lại chuỗi ba sự kiện cộng đồng trước hai tuần nước rút hoàn thiện OmniInbox.

#### Một số hình ảnh khi tham gia sự kiện

![Ảnh check-in cùng bạn tại AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City ngày 05/12/2026]({{< asset "images/events/watch-build-party-05-12-1.jpg" >}})

![Ảnh cùng bạn và quà sự kiện AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City]({{< asset "images/events/watch-build-party-05-12-2.jpg" >}})

*AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City, tầng 26 Bitexco Financial Tower, TP. Hồ Chí Minh, ngày 05/12/2026.*
