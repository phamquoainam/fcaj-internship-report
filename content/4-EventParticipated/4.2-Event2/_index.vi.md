---
title: "Event 2"
date: 2026-10-31
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# FCAJ Community Day

| Thông tin | Chi tiết |
| --- | --- |
| Thời gian | Thứ Bảy, 31/10/2026, từ 09:00 đến 12:00 |
| Địa điểm | Tầng 26, Bitexco Financial Tower, số 2 Hải Triều, TP.HCM |
| Hình thức | Trực tiếp |
| Vai trò | Người tham dự |
| Chương trình | AWS First Cloud AI Journey (FCAJ) |

![Em check-in tại phòng tổ chức FCAJ Community Day](/images/4-EventParticipated/4.2-Event2/check-in.jpg)

*Em tại phòng tổ chức FCAJ Community Day ở tầng 26, Bitexco Financial Tower.*

### Mục đích của sự kiện

FCAJ Community Day là dịp để sinh viên nghe các anh chị trong ngành chia sẻ cách xây dựng phần mềm và kinh nghiệm thực tập trên AWS. Trong tuần diễn ra sự kiện, em vừa học về CloudFront và DynamoDB. Em muốn biết khi ghép các dịch vụ lại thành một ứng dụng, người thiết kế dựa vào đâu để chọn cách xử lý từng yêu cầu.

### Diễn giả và chương trình

Theo [poster của sự kiện](https://images.lumacdn.com/uploads/9m/678b9d60-af26-4a8e-b1c4-79934f7821d7.png), sáu diễn giả gồm **Thinh Nguyen** (STYL Solutions), **Henry Duc Bui** (CloudThinker), **Hung Tran** (NAB) cùng **Dao Luong**, **Khang Duong** và **Tuan Tran** (FCAJ).

| Thời gian | Nội dung theo [chương trình trên Luma](https://luma.com/1izeyind) |
| --- | --- |
| 09:00–09:25 | Kinh nghiệm xây dựng quy trình phát triển phần mềm với AI tại CloudThinker |
| 09:30–09:55 | Sinh viên cần chuẩn bị gì để làm việc trong lĩnh vực điện toán đám mây? |
| 10:00–10:25 | AWS Lambda Web Functions và kiến trúc web serverless |
| 10:30–11:00 | Xây dựng hệ thống bất đồng bộ với Amazon SQS |
| 11:00–11:25 | Hành trình ba tháng thực tập AWS |
| 11:30–12:00 | Bắt đầu và duy trì thói quen đóng góp cho dự án mã nguồn mở |

### Nội dung nổi bật

#### Cả nhóm xem gì trước khi bắt đầu viết code?

Ở phiên mở đầu, anh Henry Duc Bui chia sẻ kinh nghiệm của đội ngũ CloudThinker khi áp dụng AI vào phát triển phần mềm. Chi tiết em nhớ nhất trên slide *Talk first, code last* là một trang HTML.

![Slide Talk first, code last với bốn bước Talk, Decide, Ticket và Build](/images/4-EventParticipated/4.2-Event2/talk-first.jpg)

*Nhóm thảo luận với AI agent, xem lại phương án trên một trang HTML, tạo ticket cho phần đã thống nhất rồi mới triển khai.*

Ở sự kiện trước, em đã được nghe về cách viết đặc tả với Kiro. Lần này em hình dung rõ hơn cách cả nhóm cùng xem xét một ý tưởng. Nếu hai người hiểu khác nhau về cách một tính năng hoạt động, nhìn vào cùng một phương án và chỉ ra chỗ cần sửa sẽ dễ hơn nhiều so với việc đọc lại từng đoạn trao đổi với AI.

#### Một môi trường Lambda có thể xử lý bao nhiêu yêu cầu?

Con số **128** trên slide lúc đầu khiến em thắc mắc vì em đã quen với cách tính một môi trường Lambda xử lý một yêu cầu tại một thời điểm. Khi đối chiếu [tài liệu Lambda Web Functions](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-revisions.html), em hiểu 128 là mức tối đa có thể cấu hình cho số yêu cầu HTTP đồng thời trong **một môi trường Web Function**. Mức mặc định là 64.

![Slide về xử lý đồng thời và CloudFront Origin Access Control](/images/4-EventParticipated/4.2-Event2/lambda.jpg)

*Hai nội dung được đặt cạnh nhau trong phần trình bày về Lambda Web Functions và bảo vệ đường truy cập vào ứng dụng.*

Phần **Origin Access Control (OAC)** gợi em nhớ đến bài CloudFront với S3 vừa học trong tuần. Với Lambda Function URL, em cũng cần đặt câu hỏi tương tự. Nếu đã đưa CloudFront ra trước ứng dụng, người dùng có thể bỏ qua CloudFront và gọi thẳng URL gốc hay không? Để giới hạn đường truy cập này, cần cấu hình xác thực IAM cho Function URL và dùng OAC để CloudFront ký yêu cầu, đồng thời giới hạn quyền gọi hàm cho distribution đã chọn.

#### Một tin đã vào hàng đợi thì đã xử lý xong chưa?

![Phiên Amazon SQS về xây dựng hệ thống bất đồng bộ](/images/4-EventParticipated/4.2-Event2/sqs.jpg)

*Phần chia sẻ về Amazon SQS và cách tách bên gửi khỏi bên xử lý.*

Em lấy ví dụ một ứng dụng gửi email xác nhận sau khi tạo đơn hàng. Trang đặt hàng có thể báo tạo đơn thành công trong lúc yêu cầu gửi email vẫn nằm trong SQS. Nếu khách chưa nhận được email, chỉ kiểm tra kết quả tạo đơn thì chưa biết lỗi nằm ở đâu.

Điểm em muốn tìm hiểu thêm là trường hợp email đã gửi đi nhưng tiến trình xử lý dừng trước khi xóa tin khỏi hàng đợi. Khi hết *visibility timeout*, tin có thể xuất hiện trở lại. Nếu cứ nhận được tin là gửi, khách có thể nhận hai email cho cùng một đơn. Ví dụ này giúp em hiểu vì sao bên xử lý cần nhận ra công việc đã hoàn tất khi gặp lại cùng một yêu cầu.

### Những gì em học được

Trước đây, khi xem một sơ đồ kiến trúc, em hay tập trung vào tên dịch vụ. Sau phiên SQS, em thử dừng ở từng mũi tên và tự hỏi bên nhận đã làm xong việc gì, bước nào còn đang chờ và nếu phải thực hiện lại thì điều gì có thể xảy ra. Cách đọc này giúp em hiểu rõ hơn trách nhiệm của từng thành phần.

### Ứng dụng vào công việc

Khi làm các đồ án có dùng AI, em áp dụng cách viết đặc tả đã tìm hiểu từ trước. Ví dụ trang HTML của CloudThinker gợi cho em một cách trao đổi với các bạn trong nhóm khi yêu cầu còn mơ hồ. Với phần giao diện, em có thể dùng một bản mẫu đơn giản. Với API, em có thể đưa ra một cặp yêu cầu và phản hồi mẫu để cả nhóm thống nhất ý nghĩa của kết quả trả về.

Sau đó, khi làm backend cho OmniInbox, em gặp đúng câu hỏi về hàng đợi. Webhook trả về `QUEUED` khi SQS đã nhận tin. Để xác nhận tin đến được màn hình nhân viên, em còn phải đối chiếu mã tin trong lịch sử với nội dung trên Portal.

### Trải nghiệm tại sự kiện

![Màn hình Deck Builder trong dự án game thẻ bài của chị Khang Duong và nhóm](/images/4-EventParticipated/4.2-Event2/demo.jpg)

*Chị Khang Duong giới thiệu tính năng chọn thẻ để xây dựng bộ bài.*

Em đặc biệt ấn tượng với dự án game thẻ bài của **chị Khang Duong và nhóm**. Lúc xem demo, em chú ý ngay đến đồ họa của từng lá bài và cách nhóm bố trí màn hình chọn thẻ. Đến phần chị giải thích kiến trúc hệ thống, em mới hình dung được các thành phần phía sau phối hợp với nhau như thế nào.

Điều em nhớ nhất là chị kể lại những khó khăn mà nhóm gặp trong quá trình làm game và cách cả nhóm tìm ra giải pháp hiệu quả hơn. Nếu chỉ xem sơ đồ kiến trúc cuối cùng, có lẽ em khó hình dung được vì sao nhóm lại chọn cách làm đó.

![Thư xác nhận đăng ký FCAJ Community Day ngày 31/10/2026](/images/4-EventParticipated/4.2-Event2/confirmation.webp)

*Thư xác nhận đăng ký của FCAJ ghi thời gian và địa điểm tổ chức.*

### Tài liệu tham khảo

- [FCAJ Community Day · Luma](https://luma.com/1izeyind)
- [Henry Duc Bui · Lessons Learned from Building Software Factories](https://vn.linkedin.com/posts/bmd1905_trong-su%E1%BB%91t-6-th%C3%A1ng-qua-team-cloudthinker-activity-7521451084012417024-iN26)
- [AWS Lambda · Web Functions](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-env-lifecycle.html)
- [Amazon CloudFront · Origin Access Control for Lambda function URLs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-lambda.html)
- [Amazon SQS · Visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [AWS Lambda · Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
