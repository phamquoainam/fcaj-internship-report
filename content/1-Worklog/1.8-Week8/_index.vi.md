---
title: "Worklog Tuần 8"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

- Biết cách theo dõi hệ thống, lập dự toán và đánh giá các phương án kiến trúc.
- Làm quen với di chuyển ứng dụng và mô tả hạ tầng bằng mã.
- Giải thích một sơ đồ từ đầu đến cuối và xác định cách chứng minh hệ thống an toàn, hoạt động đúng và có thể khôi phục.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | --- | :---: | :---: | --- |
| 2 | - Ôn Module 10 về giám sát, tuân thủ và quản trị.<br>&emsp;+ Chọn Logs, Metrics, Dashboard, Alarm và chủ đề SNS.<br>&emsp;+ Đối chiếu tín hiệu từ ứng dụng với kết quả kiểm tra từ phía người dùng. | 16/11/2026 | 16/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[FCAJ · CloudWatch](https://000008.awsfcaj.com/)<br>[CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)<br>[CloudWatch Synthetics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html)<br>[DLQ alarms](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/dead-letter-queues-alarms-cloudwatch.html) |
| 3 | - Ôn Module 11 về giá và hỗ trợ.<br>&emsp;+ Lập giả định cho AWS Pricing Calculator theo Region, lượt gọi, lưu trữ và truyền dữ liệu.<br>&emsp;+ Xác định nguồn hỗ trợ và các khoản phí dễ bỏ sót sau bài lab.<br>&emsp;+ Ước tính riêng lượng token cho tính năng tóm tắt theo yêu cầu. | 17/11/2026 | 17/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[AWS Pricing Calculator](https://calculator.aws/)<br>[AWS charges](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/checklistforunwantedcharges.html)<br>[Emptying a bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html)<br>[Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) |
| 4 | - Tham khảo Module 12 và 13 về di chuyển và Well-Architected.<br>&emsp;+ Đọc sơ đồ cửa hàng trực tuyến theo từng luồng dữ liệu.<br>&emsp;+ So sánh chiến lược di chuyển, mục tiêu khôi phục và điểm có thể gây gián đoạn. | 18/11/2026 | 18/11/2026 | [AWS Migration Strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html)<br>[AWS CAF](https://aws.amazon.com/cloud-adoption-framework/)<br>[Migration tools](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/migration-services.html)<br>[Six pillars](https://docs.aws.amazon.com/wellarchitected/latest/framework/definitions.html)<br>[AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| 5 | - Tìm hiểu CloudFormation, SAM và CDK.<br>&emsp;+ So sánh tạo hạ tầng bằng mã với quy trình build, kiểm thử và phát hành ứng dụng.<br>&emsp;+ Xác định dữ liệu cần sao lưu riêng và cách quay lại phiên bản ổn định. | 19/11/2026 | 19/11/2026 | [FCAJ · CloudFormation](https://000037.awsfcaj.com/)<br>[AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)<br>[AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html)<br>[RTO & RPO](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_objective_defined_recovery.html) |
| 6 | - Đọc ví dụ CDK bằng TypeScript và cách kiểm tra thay đổi trước khi triển khai.<br>- Rà tiêu chí Workshop FCAJ theo sáu trụ cột.<br>&emsp;+ Xác định ca kiểm thử, minh chứng demo và thứ tự dọn tài nguyên.<br>&emsp;+ Xác định cách đánh giá một bản tóm tắt do mô hình tạo. | 20/11/2026 | 20/11/2026 | [FCAJ · CDK](https://000038.awsfcaj.com/)<br>[CDK CLI](https://docs.aws.amazon.com/cdk/v2/guide/cli.html)<br>[AWS Well-Architected Tool](https://aws.amazon.com/well-architected-tool/)<br>[AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/)<br>[FCAJ · Workshop](https://hcm-rules.awsfcaj.com/3-project/)<br>[Bedrock evaluations](https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation.html) |

### Kết quả đạt được tuần 8

- Em quay lại sơ đồ cửa hàng trực tuyến với một tình huống cụ thể. Khách đã bấm đặt hàng nhưng trang vẫn báo **“Đang xử lý”**. Em lần theo yêu cầu từ trình duyệt, qua CloudFront và API đến nơi ghi đơn. Ở bước xử lý qua hàng đợi, em đánh dấu riêng lúc hệ thống tiếp nhận yêu cầu và lúc dữ liệu được lưu.

- Em chọn chỉ số CloudWatch theo từng nguyên nhân có thể làm đơn bị chậm.

    | Dịch vụ | Chỉ số | Điều em cần kiểm tra thêm |
    | --- | --- | --- |
    | EC2 | CPUUtilization | Mức sử dụng CPU tăng trong thời gian ngắn hay kéo dài? |
    | Lambda | Errors, Duration | Lần chạy nào bị lỗi hoặc sắp vượt thời gian chờ? |
    | SQS | ApproximateAgeOfOldestMessage | Tin chờ lâu do lượng gửi tăng hay bên tiêu thụ xử lý chậm? |

- Hiểu cách thiết lập cảnh báo CloudWatch.

    - Chọn chỉ số, chu kỳ, ngưỡng và số điểm dữ liệu cần thiết rồi cấu hình thông báo SNS.
    - Phân biệt OK, ALARM và INSUFFICIENT_DATA. Khi thiếu dữ liệu, em phải xem lại cách đánh giá trước khi kết luận hệ thống ổn định.

- Em dùng **sáu trụ cột AWS Well-Architected** để rà lại cách xử lý đơn hàng này.

    - **Vận hành xuất sắc (Operational Excellence).** Có thể dùng mã yêu cầu để lần theo đơn từ API đến bước ghi dữ liệu không? Khi có cảnh báo, ai sẽ kiểm tra và làm theo hướng dẫn nào?
    - **Bảo mật (Security).** Chỉ người có quyền mới được xem đơn. Log cần đủ thông tin để tìm lỗi và tránh ghi thông tin thanh toán nhạy cảm.
    - **Độ tin cậy (Reliability).** Nếu khách bấm lại sau khi mất kết nối, hệ thống cần nhận ra yêu cầu cũ để tránh tạo hai đơn.
    - **Hiệu quả sử dụng tài nguyên (Performance Efficiency).** Em so sánh độ trễ p95 của API với thời gian truy vấn để xác định bước chậm trước khi tăng tài nguyên. p95 cho biết ngưỡng thời gian mà 95% yêu cầu hoàn tất trong khoảng đo.
    - **Tối ưu chi phí (Cost Optimization).** Em so sánh chi phí cho mỗi đơn thành công, tính cả yêu cầu thử lại, lưu log và truyền dữ liệu.
    - **Tính bền vững (Sustainability).** Em xem có thể giảm số lần xử lý lặp, dung lượng dữ liệu đọc và tài nguyên nhàn rỗi mà vẫn đáp ứng thời gian phản hồi hay không.

- Để tập dùng **AWS Pricing Calculator**, em đặt giả định cửa hàng có 1.000 lượt xem mỗi ngày, mỗi lượt gọi API ba lần. Với 30 ngày, phần này tương ứng **90.000 lượt gọi API**. Nếu mỗi lượt gọi kích hoạt một Lambda dùng 256 MB trong 200 ms thì nhu cầu tính toán ước tính là **4.500 GB-giây**.

- Khi tính thêm chi phí tóm tắt bằng Amazon Bedrock, em tách số lượt nhân viên thực sự cần tóm tắt khỏi tổng số lượt xem trang. Em cần ước lượng riêng lượng token đầu vào và đầu ra cho mỗi lần gọi mô hình.

- Phân biệt được các công cụ triển khai.

    - CloudFormation quản lý tài nguyên theo stack. SAM rút gọn cách mô tả ứng dụng serverless. CDK dùng các construct trong mã nguồn để sinh mẫu CloudFormation.
    - Khi đọc ví dụ TypeScript, em biết dùng `cdk synth` để xem mẫu và `cdk diff` để kiểm tra thay đổi dự kiến trước khi triển khai.

- Em dùng một ví dụ để phân biệt **RTO và RPO**. Giả sử hệ thống gặp sự cố lúc 10 giờ, phải hoạt động lại trước hoặc đúng 11 giờ và chỉ được mất tối đa 15 phút dữ liệu. RTO là 60 phút và RPO là 15 phút. Bản sao lúc 9 giờ 30 không đáp ứng mục tiêu dữ liệu nếu đó là điểm khôi phục gần nhất. Vì vậy, khi thử khôi phục, em cần đo cả thời gian phục hồi và mốc dữ liệu mới nhất đọc lại được.
