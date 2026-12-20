---
title: "Worklog Tuần 9"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

- Xác định phần backend em phụ trách và những điểm cần phối hợp với các thành viên khác.
- Lần theo một tin nhắn từ khi khách gửi đến khi nhân viên đọc được trên Portal.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | --- | :---: | :---: | --- |
| 2 | - Thảo luận bài toán quản lý tin nhắn từ nhiều kênh trên OmniInbox.<br>- Nhận phần tiếp nhận tin, xử lý dữ liệu và API cho Portal. | 23/11/2026 | 23/11/2026 | [AWS Serverless](https://aws.amazon.com/architecture/serverless/)<br>[AWS Architecture Center](https://aws.amazon.com/architecture/) |
| 3 | - Đối chiếu dữ liệu của Telegram với WebChat mô phỏng.<br>&emsp;+ Xác định mã cuộc trò chuyện, mã tin gốc và nội dung cần giữ khi chuẩn hóa. | 24/11/2026 | 24/11/2026 | [Telegram Bot API](https://core.telegram.org/bots/api#setwebhook)<br>[Lambda Proxy Integration](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| 4 | - Đọc sơ đồ kiến trúc cùng nhóm.<br>&emsp;+ Tách luồng ghi qua hàng đợi khỏi luồng đọc lịch sử.<br>&emsp;+ Xác định bước có thể kiểm tra bằng phản hồi API, log hoặc dữ liệu đã lưu. | 25/11/2026 | 25/11/2026 | [Video · draw.io](https://www.youtube.com/watch?v=l8isyDe-GwY&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=2)<br>[AWS Architecture Icons](https://aws.amazon.com/architecture/icons/)<br>[App integration](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/application-integration.html) |
| 5 | - Đối chiếu dữ liệu Portal cần với Nhật Anh và các sự kiện WebSocket với Duy.<br>&emsp;+ Xem cách tải tin cũ và đồng bộ sau khi mất kết nối. | 26/11/2026 | 26/11/2026 | [DynamoDB · Query](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html)<br>[Pagination](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html)<br>[WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) |
| 6 | - Lập các tình huống cần kiểm tra khi tích hợp.<br>&emsp;+ Một tin được gửi lại hoặc đến muộn.<br>&emsp;+ Hai nhân viên cùng nhận một hội thoại. | 27/11/2026 | 27/11/2026 | [SQS · DLQ](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)<br>[DynamoDB · Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)<br>[Concurrency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BestPractices_ImplementingVersionControl.html) |

### Kết quả đạt được tuần 9

- Với OmniInbox, nhân viên có thể theo dõi và trả lời tin từ nhiều kênh trên cùng một màn hình. Từ sơ đồ của nhóm, em xác định **hai luồng dữ liệu** liên quan trực tiếp đến phần backend mình phụ trách.

    - Khi khách gửi tin, API Gateway chuyển yêu cầu đến hàm Ingest. Hàm kiểm tra nguồn gửi, đưa tin vào SQS rồi trả kết quả tiếp nhận. Hàm Normalizer đọc tin từ hàng đợi, chuẩn hóa và ghi vào DynamoDB.
    - Khi nhân viên mở hội thoại, Portal gọi REST API để lấy lịch sử. WebSocket báo cho giao diện biết có thay đổi. Sau khi mất kết nối, Portal có thể đọc lại dữ liệu đã lưu.

- **Lúc nào em có thể xác nhận một tin đã được lưu?** Phản hồi `QUEUED` cho em biết SQS đã nhận tin. Em cần tìm lại mã tin trong lịch sử rồi đối chiếu với Portal. Nếu lịch sử đã có tin nhưng giao diện chưa hiển thị, em có thể thu hẹp phạm vi kiểm tra sang bước thông báo và đồng bộ giao diện.

- Từ [sơ đồ OmniInbox của nhóm](../../5-workshop/1-introduction/), em xác định những điểm cần thống nhất với từng thành viên.

    - Với Vĩ, em liệt kê các thao tác từng hàm cần thực hiện trên bảng, hàng đợi và tham số cấu hình để giới hạn quyền IAM.
    - Với Duy, em phân biệt địa chỉ API gốc dùng để cấu hình CloudFront với địa chỉ công khai mà Portal và webhook sử dụng. Phần của em cấp vé kết nối qua REST. Duy phụ trách xử lý kết nối WebSocket và gửi tin đi.
    - Với Nhật Anh và Trung Nam, em làm rõ các trường cần đối chiếu khi kiểm thử, gồm mã tin, trạng thái, số tin chưa đọc và người phụ trách hội thoại.

- Em chuyển yêu cầu “không để mất hoặc trùng tin” thành các kết quả có thể kiểm tra. Dù webhook gửi cùng một tin nhiều lần, số tin chưa đọc chỉ được tăng một lần. Tin đến muộn vẫn có trong lịch sử và phần xem trước vẫn hiển thị tin mới nhất. Đây là cơ sở để em chọn khóa dữ liệu ở tuần sau.
