---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

- Thiết kế khóa và chỉ mục cho danh sách hội thoại và lịch sử tin nhắn.
- Xử lý tình huống tin đến muộn, gửi lại hoặc được ghi cùng lúc với thao tác của nhân viên.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | --- | :---: | :---: | --- |
| 2 | - Tách dữ liệu tóm tắt hội thoại khỏi lịch sử tin.<br>- Xác định khóa chính và mục đích của bốn bảng DynamoDB. | 30/11/2026 | 30/11/2026 | [FCAJ · DynamoDB](https://000060.awsfcaj.com/)<br>[DynamoDB · Primary Key](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |
| 3 | - Thiết kế chỉ mục để lấy các hội thoại mới cập nhật.<br>&emsp;+ Xem thứ tự hiển thị và cách đi tiếp khi trang hiện tại không có kết quả sau khi lọc. | 01/12/2026 | 01/12/2026 | [DynamoDB · GSI](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)<br>[DynamoDB · Query](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html)<br>[Pagination](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html)<br>[Read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html)<br>[Query · FilterExpression](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.FilterExpression.html) |
| 4 | - Rà soát dữ liệu tạm của khóa chống trùng, vé kết nối và phiên WebSocket.<br>&emsp;+ Phân biệt thời điểm vé hết hiệu lực với lúc DynamoDB xóa bản ghi. | 02/12/2026 | 02/12/2026 | [DynamoDB · TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)<br>[WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[Expired items](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ttl-expired-items.html) |
| 5 | - Đối chiếu hai trường hợp dễ nhầm.<br>&emsp;+ Cùng một webhook được gửi lại.<br>&emsp;+ Hai cuộc trò chuyện Telegram khác nhau có cùng số thứ tự tin. | 03/12/2026 | 03/12/2026 | [Telegram Bot API](https://core.telegram.org/bots/api#setwebhook)<br>[SQS Standard](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)<br>[DynamoDB · Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| 6 | - Rà soát giao dịch ghi tin và cập nhật hội thoại.<br>&emsp;+ Kiểm tra điều kiện giữ nội dung xem trước khi tin cũ đến sau.<br>&emsp;+ Xem xét trường hợp nhân viên vừa thay đổi người phụ trách. | 04/12/2026 | 04/12/2026 | [DynamoDB · Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)<br>[Concurrency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BestPractices_ImplementingVersionControl.html)<br>[DynamoDB · Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |

### Kết quả đạt được tuần 10

- **Làm sao nhận ra một tin đã xử lý khi webhook gửi lại?** Ví dụ, hai cuộc trò chuyện Telegram đều có thể có tin số 15. Nếu chỉ so sánh số 15, một tin hợp lệ có thể bị bỏ qua. Nếu dùng thời điểm backend nhận tin, cùng một tin gửi lại sau vài giây lại có thể bị ghi hai lần.

    - Em kết hợp tên kênh, `chat.id` và `message_id` để nhận diện tin Telegram. Khi đối chiếu WebChat mô phỏng, em cũng kiểm tra mã khách và mã tin gốc có được giữ nguyên giữa các lần gửi hay không.

- Em dựa vào cách Portal đọc và cập nhật dữ liệu để thiết kế khóa cho [bốn bảng DynamoDB](../../5-workshop/3-manual-deployment/2-dynamodb-sqs-dlq/).

    | Bảng | Khóa | Dữ liệu sử dụng |
    | --- | --- | --- |
    | OmniConversations | conversationId | Trạng thái, người phụ trách, tin cuối và số chưa đọc. |
    | OmniMessages | conversationId + messageId | Lịch sử tin của từng hội thoại. |
    | OmniIdempotency | messageKey | Khóa chống trùng và vé kết nối có tiền tố riêng. |
    | OmniWSConnections | connectionId | Thông tin tạm của kết nối WebSocket. |

- Em xác định hai cách đọc cho Portal. Danh sách dùng chỉ mục `gsi-all-by-time` để lấy hội thoại theo `lastMessageAt` từ mới đến cũ. Màn hình chi tiết truy vấn theo `conversationId` và hiển thị các tin trong trang theo trình tự thời gian.

    - Có hai điểm cần lưu ý khi tìm một hội thoại bị thiếu. Chỉ mục có thể cập nhật chậm hơn bảng gốc. Ngoài ra, một trang có thể rỗng sau khi lọc nhưng vẫn còn `nextToken`. Trong trường hợp đó, em cần xem trang kế tiếp trước khi kết luận đã hết dữ liệu.

- Khi một tin cũ đến muộn, em cần lưu tin đó vào lịch sử nhưng vẫn giữ tin mới nhất ở phần xem trước. Em rà soát việc ghi tin cùng với cập nhật hội thoại trong một giao dịch. Nếu một nhân viên vừa đổi phân công, phần xử lý phải đọc lại phiên bản mới trước khi tính lại thay đổi, tránh ghi đè quyết định của nhân viên.

- Với vé WebSocket, em tách thời hạn sử dụng khỏi thời gian dọn dữ liệu. Vé đã hết hạn phải bị từ chối ngay cả khi bản ghi vẫn còn trong bảng chờ DynamoDB xử lý TTL.
