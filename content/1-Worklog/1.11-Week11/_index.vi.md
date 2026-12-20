---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

- Kết nối luồng nhận tin từ webhook đến DynamoDB và xác định cách xử lý từng bản ghi lỗi.
- Hoàn thiện API cho Portal, kiểm tra quyền truy cập và bảo vệ các thay đổi khi nhiều người cùng thao tác.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | --- | :---: | :---: | --- |
| 2 | - Đối chiếu kế hoạch tích hợp với cấu hình hàng đợi chính và hàng đợi tin lỗi (DLQ).<br>&emsp;+ Rà thời gian ẩn tin, số lần nhận và liên kết giữa SQS với Lambda. | 07/12/2026 | 07/12/2026 | [Lambda · SQS configuration](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)<br>[SQS · DLQ](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)<br>[SQS · DLQ Redrive](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-dead-letter-queue-redrive.html) |
| 3 | - Xử lý webhook trong hàm Ingest.<br>&emsp;+ Kiểm tra nguồn gọi qua CloudFront và điều kiện nhận tin theo kênh.<br>&emsp;+ Chỉ xác nhận tiếp nhận sau khi SQS nhận tin thành công. | 08/12/2026 | 08/12/2026 | [Lambda · Packaging](https://docs.aws.amazon.com/lambda/latest/dg/nodejs-package.html)<br>[CloudFront · Origin headers](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/add-origin-custom-headers.html)<br>[Telegram Bot API](https://core.telegram.org/bots/api#setwebhook) |
| 4 | - Rà soát hàm Normalizer từ bước chuẩn hóa đến ghi dữ liệu.<br>&emsp;+ Phân biệt tin đã xử lý với lỗi xung đột phiên bản.<br>&emsp;+ Đối chiếu danh sách bản ghi cần thử lại với cấu hình Lambda. | 09/12/2026 | 09/12/2026 | [SQS · Partial batch response](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)<br>[DynamoDB · Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)<br>[Concurrency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BestPractices_ImplementingVersionControl.html) |
| 5 | - Hoàn thiện API đọc lịch sử, cập nhật phân công và cấp vé WebSocket.<br>&emsp;+ Xem phản hồi khi hai nhân viên cùng nhận một hội thoại từ dữ liệu cũ. | 10/12/2026 | 10/12/2026 | [DynamoDB · Query](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html)<br>[DynamoDB · Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)<br>[WebSocket IAM](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-control-access-iam.html)<br>[Pagination](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html) |
| 6 | - Rà soát REST API trên API Gateway.<br>&emsp;+ Kiểm tra Cognito authorizer trên API nhân viên, xác minh nguồn webhook và CORS trên cả phản hồi lỗi.<br>&emsp;+ Chuẩn bị các ca đối chiếu đường truy cập ở tuần sau. | 11/12/2026 | 11/12/2026 | [Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-enable-cognito-user-pool.html)<br>[REST API · CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html)<br>[Lambda Proxy Integration](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html)<br>[CloudFront · Origin headers](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/add-origin-custom-headers.html) |

### Kết quả đạt được tuần 11

- Khi tích hợp [ba hàm Lambda và REST API](../../5-workshop/3-manual-deployment/3-lambda-rest-api/), em xác định cần kiểm tra gì ở từng bước khi một tin chưa hiện trên Portal.

    | Hàm | Trách nhiệm | Dữ liệu cần đối chiếu |
    | --- | --- | --- |
    | `omni-webhook-ingest` | Xác minh nguồn, kiểm tra nội dung và đưa tin vào SQS. | Kênh gửi và kết quả tiếp nhận của hàng đợi. |
    | `omni-message-normalizer` | Chuẩn hóa dữ liệu, chống trùng và cập nhật hội thoại. | Mã tin gốc, bản ghi đã lưu, số chưa đọc và các bản ghi lỗi trong lô. |
    | `omni-api-handler` | Phục vụ các thao tác của nhân viên trên Portal. | Trang lịch sử, người phụ trách, phiên bản hội thoại và vé kết nối. |

- **Khi xử lý lỗi theo lô, em phải phân biệt hai loại mã.** Mã do kênh gửi cung cấp giúp em nhận diện tin đã được xử lý hay chưa. Khi báo lỗi từng phần cho Lambda, em phải dùng `messageId` của bản ghi SQS tương ứng.

    - Ví dụ, nếu chỉ tin B trong lô A, B, C gặp lỗi, hàm trả mã SQS của B trong `batchItemFailures`. Em kiểm tra cả tùy chọn `ReportBatchItemFailures` trên liên kết SQS với Lambda. Nếu toàn bộ lần gọi bị lỗi, các tin khác vẫn có thể được giao lại nên bước chống ghi trùng vẫn cần thiết.

- Cùng một lỗi ghi có điều kiện trên DynamoDB lại đòi hỏi hai cách xử lý. Nếu tin đã được ghi thành công, xử lý lại có thể làm số tin chưa đọc tăng thêm một lần. Nếu phiên bản hội thoại vừa thay đổi do nhân viên thao tác, bỏ qua luôn lại có thể làm mất tin. Vì vậy em đối chiếu khóa chống trùng và phiên bản hội thoại trước khi quyết định có cần đọc lại dữ liệu hay không.

- Với chức năng nhận hội thoại, em đặt tiêu chí cho tình huống hai nhân viên cùng nhìn thấy trạng thái chưa phân công. Sau khi người thứ nhất nhận thành công, yêu cầu dựa trên dữ liệu cũ của người còn lại cần trả `409 Conflict` để Portal cập nhật người phụ trách hiện tại.

- Khi rà soát bảo mật với nhóm, em tách ba câu hỏi. Yêu cầu có đi qua CloudFront không? Webhook có đúng nguồn gửi không? Nhân viên gọi API đã được xác thực chưa? CORS liên quan đến việc trình duyệt có đọc được phản hồi hay không. Việc tách từng lớp giúp em chuẩn bị ca kiểm tra cùng một yêu cầu qua CloudFront và qua API gốc.
