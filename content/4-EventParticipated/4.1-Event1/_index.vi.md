---
title: "Event 1"
date: 2026-09-29
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# AWS Cloud and AI Day Hanoi – Watch Party tại TP.HCM

| Thông tin | Chi tiết |
| --- | --- |
| Thời gian | Thứ Ba, 29/09/2026, từ 08:00 đến 17:00 (giờ Việt Nam) |
| Địa điểm tham dự | Văn phòng Amazon Web Services Việt Nam, tầng 26, số 2 Hải Triều, Quận 1, TP.HCM |
| Hình thức | Em có mặt tại văn phòng AWS ở TP.HCM và theo dõi các phiên được truyền trực tiếp từ Hà Nội. |
| Vai trò | Người tham dự (Attendee) |
| Đơn vị tổ chức | Amazon Web Services (AWS) |

![Em check-in cùng thẻ Nam Pham tại Watch Party ở TP.HCM](/images/4-EventParticipated/4.1-Event1/check-in.jpg)

*Em cùng thẻ tham dự AWS Cloud and AI Day Hanoi tại điểm cầu TP.HCM.*

### Mục đích của sự kiện

Em muốn biết khi đưa AI vào một dự án đang vận hành, đội ngũ phát triển kiểm soát những thay đổi do AI tạo ra như thế nào. Tại Watch Party, em được nghe cả góc nhìn của doanh nghiệp đang thay đổi cách làm việc lẫn góc nhìn của kỹ sư phải chịu trách nhiệm về từng thay đổi trong mã nguồn.

### Diễn giả và chương trình em theo dõi

Trong số các diễn giả keynote được AWS công bố, em chú ý đến **Dr. Jens Lottner** (CEO, Techcombank), **Mai Le** (Director of Product Management, Katalon) và **Dr. Werner Vogels** (CTO, Amazon).

Keynote bắt đầu lúc 09:00. Trong [lịch chính thức của AWS](https://aws.amazon.com/events/cloud-day-hanoi/agenda/), phiên **Building software like never before with agentic AI** lúc 11:00 có mã riêng **DVT205** cho điểm cầu TP.HCM. Các phiên chuyên đề tiếp tục vào buổi chiều, từ 13:10 và 15:20.

![Phòng Watch Party tại TP.HCM với màn hình giới thiệu Mai Le từ Katalon](/images/4-EventParticipated/4.1-Event1/watch-party.jpg)

*Màn hình tại văn phòng AWS ở TP.HCM khi chương trình giới thiệu diễn giả Mai Le.*

### Nội dung nổi bật

#### Techcombank và TCBS đưa AI vào công việc như thế nào?

Phần em ấn tượng nhất trong keynote là câu chuyện chuyển đổi tại **Techcombank**. Trước buổi này, mỗi lần học cùng ChatGPT, em thường tập trung vào một câu hỏi cụ thể về AWS hoặc một đoạn code đang vướng. Nghe câu chuyện của ngân hàng, em bắt đầu nghĩ đến một vấn đề khác. Nếu nhiều người cùng dùng AI để sửa một hệ thống, làm sao để mọi người hiểu giống nhau về kết quả cần đạt?

Phiên chia sẻ của **Chứng khoán Kỹ Thương (TCBS)** về quá trình chuyển từ cách làm theo sprint sang phát triển phần mềm với AI giúp em hình dung rõ hơn. Em ghi lại ý *one standard workspace for every task*. Với em, giá trị của một không gian làm việc chung là người tiếp nhận có thể đọc lại yêu cầu, quyết định thiết kế và các bước còn dang dở mà không phải lần theo toàn bộ lịch sử trò chuyện với AI.

[Bài viết của Amazon về TCBS](https://www.aboutamazon.sg/news/aws/vietnam-is-transforming-its-ai-ambitions-into-business-impact) cho biết hơn 460 nhân sự TCBS sử dụng Kiro. Ở quy mô đó, em hiểu vì sao việc thống nhất cách mô tả công việc lại quan trọng đến vậy.

#### Từ yêu cầu đến ca kiểm thử với Kiro

![Slide so sánh các giai đoạn phát triển phần mềm truyền thống và AI-DLC](/images/4-EventParticipated/4.1-Event1/ai-dlc.jpg)

*Slide em chụp ở phiên kỹ thuật về sự thay đổi từ SDLC sang AI-DLC.*

Trong phần giới thiệu **AI-DLC**, em chú ý đến việc lập trình viên vẫn phải đưa ra quyết định ở từng giai đoạn. Cách làm em muốn thử nhất là **spec-driven development** trong Kiro. Với một chức năng mới, em có thể bắt đầu bằng ba câu hỏi.

| Bước | Câu hỏi em cần trả lời |
| --- | --- |
| Requirements | Người dùng mong đợi điều gì? Trường hợp nào dễ bị bỏ sót? |
| Design | Dữ liệu đi qua đâu, được ghi ở bước nào và nếu bước đó thất bại thì sao? |
| Tasks | Có thể tách thay đổi thành những phần nào để mỗi phần đều kiểm tra được? |

Em thích cách diễn giả ví bản đặc tả như một thỏa thuận về hành vi giữa lập trình viên và AI agent. **Steering** giúp ghi lại quy ước chung của dự án. **Hooks** có thể kích hoạt những việc lặp lại như chạy kiểm thử sau khi sửa tệp. Với **property-based testing**, em phải chỉ ra điều luôn đúng với nhiều đầu vào, kể cả các tổ hợp mà em chưa nghĩ tới khi viết từng ví dụ.

Phần nói về những lỗi thường gặp khi dùng AI cũng rất gần với cách em tự học. Khi phải sửa prompt nhiều lần, em có thể đang giao một việc quá rộng. Em thấy dễ kiểm tra hơn nếu giới hạn phạm vi ở một hàm hoặc một luồng, đưa cho agent ví dụ từ mã nguồn hiện có rồi yêu cầu viết kiểm thử cho thay đổi đó.

#### Từ hạ tầng Lambda đến việc đo chất lượng của chatbot

![Slide Firecracker minh họa cách cô lập nhiều microVM](/images/4-EventParticipated/4.1-Event1/firecracker.jpg)

*Phần trình bày về Firecracker, hiệu quả sử dụng tài nguyên và khả năng cô lập môi trường thực thi.*

Qua phần nói về Lambda và Firecracker, em bắt đầu để ý đến chi phí thời gian của việc khởi tạo môi trường thực thi. Khi xem số liệu độ trễ, em cần biết lần gọi nào có thêm bước khởi tạo và lần nào dùng lại môi trường sẵn có. Điều này giúp em đọc kết quả đo Lambda trong dự án sau đó cẩn thận hơn.

Ví dụ em nhớ nhất về giám sát là chatbot **Bruce**. Bốn tín hiệu quen thuộc gồm độ trễ, lỗi, lưu lượng và mức sử dụng tài nguyên đều có vẻ ổn, nhưng người dùng lại không muốn nói chuyện với Bruce. Một yêu cầu có thể trả HTTP 200 rất nhanh mà câu trả lời vẫn chẳng giúp khách giải quyết được việc gì.

Từ ví dụ này, em ghi thêm ba câu hỏi khi đánh giá một ứng dụng AI.

- **Chất lượng.** Khách đã giải quyết được vấn đề hay phải hỏi lại cùng một câu?
- **An toàn.** Câu trả lời có chứa dữ liệu mà người hỏi không có quyền xem không?
- **Chi phí.** Mỗi lần giải quyết được một yêu cầu tiêu tốn bao nhiêu token? Lịch sử hội thoại dài thêm có khiến chi phí tăng dù lượng người dùng giữ nguyên không?

#### Giới hạn quyền của AI agent

Trong phần về quản trị AI, em ghi lại ba bước *theo dõi, kiểm soát và chuẩn hóa*. Đến phiên về **MCP**, em hình dung rõ hơn lý do cần làm theo thứ tự đó. Nếu agent chỉ cần tra cứu chính sách, em có thể cung cấp một công cụ tìm kiếm trong kho tài liệu. Cấp thêm quyền sửa dữ liệu khách hàng sẽ tạo ra rủi ro mà tác vụ này không cần đến.

Với **AWS Security Agent**, điều em muốn học theo là viết yêu cầu bảo mật ngay khi thiết kế, rồi dùng yêu cầu đó để rà soát mã và các thay đổi trên pull request. Ví dụ, quy định “nhân viên chỉ được đọc hội thoại thuộc phạm vi được phân quyền” có thể chuyển thành một ca kiểm thử cụ thể với hai tài khoản có quyền khác nhau.

### Những gì em học được

Trước đây, khi AI trả về một đoạn code chạy được, em thường chú ý trước tiên đến kết quả. Sau buổi này, em tự đặt thêm một câu hỏi trước khi chấp nhận thay đổi. Nếu bỏ phần giải thích của AI đi, em có tự lần theo luồng dữ liệu, giải thích vì sao cần đoạn code đó và chỉ ra trường hợp nó có thể sai được không?

### Ứng dụng vào công việc sau sự kiện

Sau buổi Watch Party, em tìm hiểu kỹ hơn về **Spec-driven Development** khi làm việc với AI. Em bắt đầu áp dụng từ những đồ án cá nhân, sau đó tiếp tục dùng trong các đồ án trên trường và cả dự án OmniInbox trong kỳ thực tập.

Thay đổi rõ nhất với em là cách bắt đầu một tính năng mới. Trước đây, em thường mô tả ý tưởng cho AI viết thử rồi đọc code và bổ sung dần những yêu cầu còn thiếu. Bây giờ, em ghi rõ người dùng cần làm gì, kết quả mong đợi là gì và những trường hợp nào dễ bị bỏ sót. Sau đó, em cùng AI xem lại phương án thiết kế, chia nhỏ công việc rồi mới triển khai từng phần.

Em thấy cách làm này đặc biệt hữu ích khi quay lại một tính năng sau vài ngày. Đọc lại bản đặc tả, em nhớ được vì sao mình chọn cách xử lý đó và biết cần kiểm tra gì khi sửa code. Khi làm đồ án nhóm, em cũng dễ trao đổi với các bạn hơn vì cả nhóm có thể dựa vào cùng một yêu cầu để thống nhất thế nào là làm xong.

### Trải nghiệm tại điểm cầu TP.HCM

Điều đọng lại nhiều nhất với em sau buổi này là **Spec-driven Development khi làm việc với AI**. Nghe Techcombank kể về quá trình chuyển đổi và TCBS chia sẻ cách dùng Kiro, em nghĩ lại những lần mình phải sửa prompt mãi vì ngay từ đầu em cũng chưa hình dung rõ tính năng cần hoạt động ra sao. Viết đặc tả trước giúp chính em nhận ra những chỗ mình còn chưa nghĩ kỹ.

Em cũng nhớ câu *“Your best work is invisible.”* Sau này, khi triển khai Lambda trên AWS và xem độ trễ trên CloudWatch, em mới hiểu thêm phần công việc phía sau một thao tác tưởng chừng rất đơn giản của người dùng.

![Thẻ tham dự ghi Nam Pham và vai trò Attendee](/images/4-EventParticipated/4.1-Event1/badge.jpg)

*Thẻ tham dự của em tại sự kiện.*

![Email AWS xác nhận đăng ký Watch Party tại TP.HCM ngày 29/09/2026](/images/4-EventParticipated/4.1-Event1/confirmation.webp)

*Thư xác nhận đăng ký của AWS ghi thời gian và địa chỉ điểm cầu TP.HCM.*

### Tài liệu đối chiếu

- [AWS Cloud and AI Day Hanoi · Keynote](https://aws.amazon.com/events/cloud-day-hanoi/) · [Agenda · HCMC Watch Party](https://aws.amazon.com/events/cloud-day-hanoi/agenda/)
- [AWS · AI-Driven Development Life Cycle](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/)
- Kiro · [Specs](https://kiro.dev/docs/specs/) · [Property-based testing](https://kiro.dev/docs/specs/correctness/) · [Steering](https://kiro.dev/docs/steering/) · [Hooks](https://kiro.dev/docs/hooks/) · [MCP](https://kiro.dev/docs/mcp/)
- [AWS Security Agent](https://docs.aws.amazon.com/securityagent/latest/userguide/what-is.html) · [CloudWatch · Generative AI observability](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/GenAI-observability.html)
- AWS Lambda · [Execution environment lifecycle](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html)
