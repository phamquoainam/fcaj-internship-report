---
title: "Worklog Tuần 7"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

- Hiểu cơ chế xử lý bất đồng bộ, thử lại và cách cô lập tin lỗi.
- Phân biệt luồng thông báo trên ứng dụng web và luồng sự kiện dùng cho phân tích dữ liệu.
- Xác định cách xử lý khi một bước thất bại và cách kiểm tra xem dữ liệu có bị ghi lặp hay không.
- Phân biệt nhu cầu nhận dạng giọng nói, tra cứu thông tin và tạo nội dung trả lời.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | --- | :---: | :---: | --- |
| 2 | - So sánh SQS, SNS, EventBridge và Step Functions trong luồng đặt hàng.<br>&emsp;+ Phân biệt gửi email cho khách với phát sự kiện cho nhiều dịch vụ. | 09/11/2026 | 09/11/2026 | [FCAJ · SQS & SNS](https://000077.awsfcaj.com/)<br>[Video · Events](https://www.youtube.com/watch?v=F3fvIgeetGw&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=264)<br>[Amazon SNS](https://aws.amazon.com/sns/)<br>[EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)<br>[Amazon SES](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html) |
| 3 | - Tìm hiểu Lambda nhận tin theo lô từ SQS Standard và FIFO.<br>&emsp;+ Xem visibility timeout, giới hạn số lần nhận và DLQ.<br>&emsp;+ Đánh giá rủi ro ghi lặp khi thử lại một phần của lô. | 10/11/2026 | 10/11/2026 | [Lambda & SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)<br>[SQS · DLQ](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)<br>[SQS · Partial batch response](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)<br>[SQS FIFO](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fifo-queues.html)<br>[Retries & backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) |
| 4 | - Tìm hiểu REST API, HTTP API, stage, integration, CORS và Cognito authorizer.<br>&emsp;+ So sánh một API theo tài nguyên với truy vấn GraphQL theo nhu cầu hiển thị.<br>&emsp;+ So sánh hội thoại theo ý định với tác vụ nhiều bước có gọi API. | 11/11/2026 | 11/11/2026 | [FCAJ · API Gateway](https://000066.awsfcaj.com/)<br>[Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-enable-cognito-user-pool.html)<br>[REST API · CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html)<br>[AWS AppSync](https://docs.aws.amazon.com/appsync/latest/devguide/what-is-appsync.html)<br>[Amazon Lex](https://docs.aws.amazon.com/lexv2/latest/dg/what-is.html)<br>[Bedrock Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html) |
| 5 | - Theo dõi vòng đời kết nối WebSocket và cách máy chủ gửi thông báo.<br>&emsp;+ So sánh với bài toán nhận dữ liệu thiết bị theo chủ đề MQTT. | 12/11/2026 | 12/11/2026 | [WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-rest-api.html)<br>[AWS IoT Core](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html)<br>[IoT rules](https://docs.aws.amazon.com/iot/latest/developerguide/iot-rules.html) |
| 6 | - Phân tích cách đồng bộ sau khi mất kết nối.<br>- Tìm hiểu thêm Module 8 qua ví dụ phân tích dữ liệu và hỗ trợ khách hàng bằng giọng nói. | 13/11/2026 | 13/11/2026 | [WebSocket connections](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-how-to-call-websocket-api-connections.html)<br>[WebSocket IAM](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-control-access-iam.html)<br>[Amazon Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html)<br>[Amazon Polly](https://docs.aws.amazon.com/polly/latest/dg/what-is.html) |

### Kết quả đạt được tuần 7

- Phân biệt được hai nhu cầu thường gặp khi các dịch vụ trao đổi dữ liệu.

    | Tiêu chí | Amazon SQS | Amazon SNS |
    | --- | --- | --- |
    | Mục đích | Giữ công việc chờ xử lý. | Phân phối thông báo đến các bên đăng ký. |
    | Cách nhận | Bên xử lý lấy tin từ hàng đợi. | Chủ đề chuyển thông báo đến từng đích phù hợp. |
    | Ví dụ | Chờ xử lý một đơn hàng. | Thông báo cho nhiều hệ thống khi đơn hàng thay đổi. |

- Sau khi tạo đơn hàng, em muốn khách nhận một email xác nhận nhưng phần tạo đơn vẫn hoạt động nếu dịch vụ email tạm thời gặp lỗi. Một lựa chọn là đặt yêu cầu gửi vào SQS, để tiến trình phía sau gọi **Amazon SES** và ghi nhận kết quả. Nếu cả kho và bộ phận chăm sóc khách hàng đều cần biết có đơn mới, SNS có thể gửi thông báo đến từng hàng đợi riêng.

    - Khi xem thêm về **Amazon MQ**, em hiểu vì sao hệ thống cũ đang dùng ActiveMQ hoặc RabbitMQ cần cân nhắc mức độ tương thích giao thức và công sức sửa mã trước khi chuyển sang SQS.

- Nắm được vòng đời của tin trong **SQS Standard**.

    - Trong thời gian ẩn, tin vẫn còn trong hàng đợi. Nếu lần xử lý không hoàn thành, tin có thể được giao lại.
    - Khi chỉ một bản ghi trong lô lỗi, báo lỗi từng phần giúp tránh xử lý lại những bản ghi đã thành công.
    - Tin vượt ngưỡng nhận có thể được chuyển sang DLQ. Trước khi đưa tin trở lại, cần xử lý nguyên nhân và kiểm tra khả năng ghi trùng.

- Khi dịch vụ đích phản hồi chậm, em sẽ đặt thời gian chờ và chỉ thử lại có giới hạn với lỗi tạm thời. Tăng dần thời gian chờ giữa các lần thử và thêm độ trễ ngẫu nhiên giúp tránh nhiều máy cùng gửi lại một lúc. Với yêu cầu tạo đơn, em cần giữ một mã duy nhất cho cùng thao tác để đối chiếu kết quả nếu lần trả lời đầu tiên bị mất.

- Với ví dụ khách gọi điện hỏi tình trạng đơn hàng, em phân biệt được vai trò của các dịch vụ ở từng bước.

    - **Amazon Transcribe** có thể chuyển bản ghi âm thành văn bản để nhân viên đọc lại. **Amazon Polly** có thể đọc câu trả lời thành tiếng. Với một luồng hỏi đáp đã biết trước, **Amazon Lex** có thể nhận diện ý định và hỏi thêm mã đơn.
    - Nếu nhân viên cần tổng hợp nhiều ý trong cuộc trao đổi, em cân nhắc **Amazon Bedrock**. Với tác vụ cần tra chính sách rồi gọi API kiểm tra đơn, em tìm hiểu thêm cách Bedrock Agents phối hợp cơ sở tri thức với nhóm hành động. Việc thay đổi đơn vẫn cần được ứng dụng kiểm tra quyền và yêu cầu người dùng xác nhận.

- Với màn hình chi tiết đơn, em có thể dùng REST để lấy dữ liệu theo mã. Một HTTP API đơn giản trên API Gateway cũng đáng cân nhắc nếu đã đáp ứng yêu cầu xác thực và định tuyến. Khi nhiều giao diện cần các tập trường khác nhau, **AWS AppSync** hỗ trợ GraphQL để mỗi giao diện yêu cầu đúng trường cần hiển thị.

- Khi học thêm với ChatGPT, em đặt câu hỏi nếu khách mất kết nối ngay lúc đơn đổi trạng thái thì sao. WebSocket báo khi trạng thái thay đổi. Sau khi mất kết nối, giao diện đọc lại bản ghi qua REST để lấy trạng thái hiện tại. Cách kiểm tra em chọn là ngắt kết nối trước một lần cập nhật rồi so sánh màn hình sau khi kết nối lại với dữ liệu đã lưu.
