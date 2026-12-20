---
title: "Worklog Tuần 12"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12

- Kiểm chứng khả năng khôi phục tin lỗi, chống ghi trùng và bảo vệ các cập nhật đồng thời.
- Đối chiếu kết quả giữa API, CloudWatch, DynamoDB và Portal để bàn giao cho nhóm kiểm thử.
- Hoàn thiện dữ liệu demo, tài liệu dọn dẹp và cùng nhóm đánh giá chi phí vận hành sau khi triển khai.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | --- | :---: | :---: | --- |
| 2 | - Đối chiếu hai lượt thử lại, chuyển tin lỗi vào DLQ và đưa tin về hàng đợi chính sau khi xử lý nguyên nhân.<br>&emsp;+ Kiểm tra tên cảnh báo trong email SNS cùng Trung Nam. | 14/12/2026 | 14/12/2026 | [SQS · DLQ](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)<br>[SQS · DLQ Redrive](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-dead-letter-queue-redrive.html)<br>[CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)<br>[OmniInbox · 5.4.3](../../5-workshop/4-testing-demo/3-deduplication-retry-dlq/) |
| 3 | - Chuẩn bị kiểm thử tích hợp HN-19.<br>&emsp;+ Xác định yêu cầu dùng để so sánh CloudFront với API gốc và những trường cần lưu trong access log. | 15/12/2026 | 15/12/2026 | [CloudFront · Origin headers](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/add-origin-custom-headers.html)<br>[Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-enable-cognito-user-pool.html)<br>[API Gateway · Access logs](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html) |
| 4 | - Đối chiếu cấu hình CORS của REST API sau triển khai.<br>&emsp;+ Kiểm tra vì sao hai bản xuất cấu hình của cùng một lần triển khai cho kết quả khác nhau.<br>- Cùng nhóm xem tỷ trọng AWS WAF trong dự toán ban đầu. | 16/12/2026 | 16/12/2026 | [REST API export](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-export-api.html)<br>[REST API · CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html)<br>[Lambda Proxy Integration](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html)<br>[Calculator · Pay-as-you-go](https://calculator.aws/#/estimate?id=2ec318ee48e87a4d9bcf951d3d545e9e7c58b79f)<br>[AWS WAF pricing](https://aws.amazon.com/waf/pricing/) |
| 5 | - Đối chiếu hai đường truy cập bằng trường requestId trong log.<br>- Kiểm thử HN-19 trên WebChat mô phỏng.<br>&emsp;+ Rà lịch sử, phân công, gửi lặp và cấu hình sau khi khôi phục. | 17/12/2026 | 17/12/2026 | [CloudWatch · JSON filters](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/FilterAndPatternSyntax.html)<br>[API Gateway · Access logs](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html)<br>[DynamoDB · Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)<br>[Concurrency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BestPractices_ImplementingVersionControl.html)<br>[OmniInbox · 5.4.4](../../5-workshop/4-testing-demo/4-performance-demo-video/) |
| 6 | - Rà soát dữ liệu demo và kết quả kiểm thử backend.<br>&emsp;+ Chuẩn bị hướng dẫn tạo, kiểm tra và thu hồi dữ liệu thử cho Trung Nam và Nhật Anh.<br>&emsp;+ Đối chiếu danh sách tài nguyên backend với thứ tự dọn dẹp sau demo. | 18/12/2026 | 18/12/2026 | [SQS metrics](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)<br>[SQS · Partial batch response](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)<br>[DynamoDB · Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)<br>[OmniInbox · 5.6](../../5-workshop/6-manual-cleanup/)<br>[AWS charges](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/checklistforunwantedcharges.html) |
| 7 | - Đối chiếu kết quả MF-06 do Nhật Anh gửi và các lượt đo WebChat của nhóm.<br>&emsp;+ Kiểm tra trạng thái, số bản ghi, thời gian phản hồi và những kết luận cần thêm minh chứng. | 19/12/2026 | 19/12/2026 | [WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[DynamoDB · Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)<br>[DLQ alarms](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/dead-letter-queues-alarms-cloudwatch.html)<br>[OmniInbox · 5.4](../../5-workshop/4-testing-demo/) |
| CN | - Cùng nhóm rà lại bản demo, tài liệu Workshop và dự toán CloudFront Free.<br>&emsp;+ Hoàn thiện phần đóng góp cá nhân và ghi rõ điều kiện áp dụng phương án tối ưu. | 20/12/2026 | 20/12/2026 | [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/)<br>[CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)<br>[OmniInbox · 5.5](../../5-workshop/5-cost-optimization/)<br>[CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/)<br>[Calculator · CloudFront Free](https://calculator.aws/#/estimate?id=b619df39bfe60958c523bab4a49ce7bba362bd23) |

### Kết quả đạt được tuần 12

- **Demo và dữ liệu.** Nhóm em hoàn thiện bản demo và tài liệu Workshop. Trong [hai lượt đo WebChat](../../5-workshop/4-testing-demo/4-performance-demo-video/) R1809 và R1810, Portal nhận đủ 20 tin mỗi lượt. Ở R1810, khi đọc lại lịch sử qua REST, nhóm đối chiếu đủ 20 mã tin. Đây là bước em còn băn khoăn ở tuần 9 khi webhook chỉ trả về `QUEUED`.

- **Tìm log theo mã yêu cầu.** Ngày 17/12, em đã nhận phản hồi API nhưng tìm theo chuỗi UUID lại không thấy log. Khi lọc theo trường JSON `requestId`, em tìm được một bản ghi cho mỗi yêu cầu. Ở ca [kiểm tra đường truy cập API](../../5-workshop/4-testing-demo/2-auth-access-security/) này, CloudFront trả 200 và API gốc trả 403 khi gọi trực tiếp.

- **Gửi lặp và thử lại.** Ở bước gửi lại trong lượt tích hợp HN-19, lịch sử vẫn có ba tin. Với MF-06, Nhật Anh thử lại một tin gửi lỗi. Em đối chiếu sự kiện WebSocket, lịch sử trên Portal và bản tổng hợp kiểm tra DynamoDB. Tin chuyển từ `FAILED` sang `SENT`, giữ nguyên mã gốc. Sau khi tải lại Portal, hội thoại vẫn có hai tin, trong đó chỉ có một tin đi. Phiên bản hội thoại là 3 và số tin chưa đọc bằng 0. Theo [kết quả R1812](../../5-workshop/4-testing-demo/), nhóm đạt **17/17 bài Playwright** trên 11 kịch bản luồng tin nhắn.

- **Bàn giao.** Em chuyển cho nhóm QA cách tạo và thu hồi dữ liệu thử. Trong [hướng dẫn dọn dẹp](../../5-workshop/6-manual-cleanup/), em lưu ý cần dừng nguồn gửi mới, kiểm tra hàng đợi chính và DLQ trước khi gỡ Lambda Normalizer để tránh bỏ sót tin.

- **Chi phí vận hành.** Khi rà lại [dự toán của nhóm](../../5-workshop/5-cost-optimization/) cho hai nhân viên xử lý 6.000 tin/tháng tại Sydney, em chú ý đến phí duy trì Web ACL và hai quy tắc. Riêng AWS WAF chiếm **7,01 trong tổng số 8,45 USD/tháng**, khoảng 83%. Đây là khoản đáng xem xét trước cả thời gian chạy Lambda và số lượt đọc, ghi DynamoDB mà em thường theo dõi.

    - OmniInbox đã dùng CloudFront kết hợp với AWS WAF. Nhóm em so sánh cách tính phí riêng từng dịch vụ với [gói CloudFront Free theo tháng](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html). Gói này có giá 0 USD/tháng và bao gồm Web ACL gắn với CloudFront, các quy tắc được hỗ trợ và phí kiểm tra yêu cầu.

    | Khoản mục (USD/tháng) | Dự toán ban đầu · Pay-as-you-go | Đề xuất · CloudFront Free |
    | --- | ---: | ---: |
    | AWS WAF | 7,01 | Đã bao gồm trong gói |
    | Amazon CloudFront | 0,17 | 0,00 |
    | Mười dịch vụ còn lại | 1,27 | 1,27 |
    | **Tổng dự toán** | **8,45** | **1,27** |

    - Cả hai phương án đều chưa tính Amazon Bedrock, thuế, tín dụng AWS và 0,18 GB dữ liệu truyền trực tiếp ngoài CloudFront.
    - Chênh lệch giữa hai dự toán là **7,18 USD/tháng**, tương đương khoảng **85%**. Nếu [hạn mức miễn phí của CloudFront Pay-as-you-go](https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/) đã đủ để trang trải toàn bộ 0,17 USD, phần có thể tiết kiệm còn **7,01 USD/tháng** từ WAF.

- **Đến 20/12, nhóm chưa chuyển gói.** Lưu lượng dự kiến 22.000 yêu cầu và 1,12 GB/tháng nằm trong hạn mức 1 triệu yêu cầu và 100 GB. Hai quy tắc cũng nằm trong giới hạn năm quy tắc. Trước khi đổi gói, nhóm cần kiểm tra từng quy tắc và cân nhắc việc mất nhật ký chi tiết của CloudFront và WAF.
