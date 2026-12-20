---
title: "Worklog Tuần 5"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

- Tìm hiểu cách phân phối tệp qua CloudFront và kiểm soát truy cập ở lớp ứng dụng.
- Chọn cách lưu và truy vấn phù hợp khi tra cứu từng đơn hàng hoặc tổng hợp báo cáo.
- Xác định dữ liệu nào cần đọc trực tiếp từ nguồn và dữ liệu nào có thể cập nhật chậm hơn.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | --- | :---: | :---: | --- |
| 2 | - Tìm hiểu HTTPS, chứng chỉ ACM, CloudFront và nguồn S3 riêng tư.<br>&emsp;+ Đối chiếu đường truy cập qua CloudFront với yêu cầu trực tiếp tới S3.<br>&emsp;+ So sánh cách triển khai giao diện bằng Amplify Hosting. | 26/10/2026 | 26/10/2026 | [FCAJ · CloudFront](https://000094.awsfcaj.com/)<br>[Video · CloudFront](https://www.youtube.com/watch?v=n3uovWBqA88&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=144)<br>[CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)<br>[ACM & CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html)<br>[Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html) |
| 3 | - Tìm hiểu Web ACL, thứ tự quy tắc WAF và cách liên kết với CloudFront.<br>&emsp;+ Phân biệt WAF, Shield và S3 Block Public Access.<br>&emsp;+ Xác định yêu cầu nào nên được phép và yêu cầu nào cần bị chặn. | 27/10/2026 | 27/10/2026 | [FCAJ · WAF](https://000026.awsfcaj.com/)<br>[Web ACL](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-associating-aws-resource.html)<br>[Security & compliance](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/security-services.html)<br>[S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| 4 | - Học Module 7 · Databases.<br>&emsp;+ So sánh mô hình quan hệ và NoSQL.<br>&emsp;+ Xem bài lab kết nối ứng dụng với RDS.<br>&emsp;+ So sánh mục tiêu chuyển đổi khi có lỗi và tăng khả năng đọc. | 28/10/2026 | 28/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Video · RDS & Aurora](https://www.youtube.com/watch?v=qbrobQZrokY&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=218)<br>[Video · RDS instance](https://www.youtube.com/watch?v=SlP-KdSs3IM&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=225)<br>[RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) |
| 5 | - Tìm hiểu khóa và dung lượng đọc ghi của DynamoDB.<br>&emsp;+ So sánh truy vấn theo mã, đọc qua cache và tìm kiếm theo từ khóa. | 29/10/2026 | 29/10/2026 | [FCAJ · DynamoDB](https://000060.awsfcaj.com/)<br>[Video · DynamoDB console](https://www.youtube.com/watch?v=_2vrHA0s-DY&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=259)<br>[DynamoDB capacity](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadWriteCapacityMode.html)<br>[OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html) |
| 6 | - Thực hành đọc và cập nhật dữ liệu, so sánh GetItem, Query và Scan.<br>&emsp;+ Tìm hiểu cách theo dõi thay đổi bằng DynamoDB Streams.<br>- Liên hệ Module 8 với báo cáo doanh thu từ dữ liệu trên S3.<br>&emsp;+ Tìm hiểu cách dùng tài liệu trên S3 để trả lời câu hỏi qua Bedrock Knowledge Bases. | 30/10/2026 | 30/10/2026 | [DynamoDB · Query](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html)<br>[DynamoDB · GSI](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)<br>[Video · Key design](https://www.youtube.com/watch?v=kTroCGJwA3g&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=262)<br>[AWS Analytics](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/analytics.html)<br>[DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html)<br>[Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html) |

### Kết quả đạt được tuần 5

- Khi ôn bài cơ sở dữ liệu, em thử thay đổi yêu cầu của cùng một cửa hàng trực tuyến.

    | Yêu cầu | Phương án | Lý do lựa chọn |
    | --- | --- | --- |
    | Xem chi tiết đơn hàng và sản phẩm | RDS hoặc Aurora | Dữ liệu có quan hệ rõ ràng và cần truy vấn kết hợp nhiều bảng. |
    | Đọc hoạt động gần đây của một khách | DynamoDB | Có thể nhóm theo mã khách và sắp xếp bản ghi theo thời gian. |

- Trong phần thực hành DynamoDB, em tập chọn thao tác đọc dựa trên thông tin đã có trong tay.

    - GetItem cần đủ khóa chính. Query xác định nhóm bản ghi theo partition key và có thể giới hạn theo sort key. Scan đọc lần lượt dữ liệu của bảng hoặc chỉ mục.
    - Khi cần một thứ tự tra cứu khác, em xem xét GSI và cân nhắc chi phí ghi thêm vào chỉ mục.
    - On-demand phù hợp khi khó dự báo tải. Với tải ổn định, em có thể so sánh chi phí với provisioned capacity và chính sách tự điều chỉnh.

- Em thử đổi yêu cầu từ “tìm sản phẩm theo mã” thành “tìm áo khoác theo từ khóa và lọc theo giá”. Với yêu cầu thứ hai, **Amazon OpenSearch Service** có thể lập chỉ mục nội dung để tìm kiếm. **DynamoDB Streams** có thể cung cấp các thay đổi của bảng cho một hàm Lambda cập nhật chỉ mục. Nếu chỉ mục cập nhật chậm, bước đặt hàng vẫn phải lấy giá và tồn kho từ nguồn chính.

    - Trong các ví dụ mở rộng, Amazon DocumentDB phù hợp để xem xét khi ứng dụng dùng mô hình tài liệu và cần kiểm tra tính tương thích với MongoDB. Amazon Neptune phù hợp hơn với câu hỏi về nhiều tầng quan hệ giữa người dùng, sản phẩm và lượt mua.

- Hiểu được luồng phân phối tệp qua **CloudFront**.

    - Khi có bản sao hợp lệ tại điểm biên, CloudFront có thể trả ngay nội dung. Khi cần lấy tệp gốc, CloudFront gửi yêu cầu đến S3.
    - Với OAC, em chọn bucket S3 làm nguồn và giới hạn quyền đọc theo bản phân phối. OAC không hỗ trợ địa chỉ website tĩnh của S3.
    - Để kiểm tra, em so sánh cùng một tệp qua hai đường truy cập và lưu ý khả năng CloudFront đang trả dữ liệu từ cache.

- Phân biệt được vai trò của **WAF** và **OAC**. WAF đánh giá yêu cầu web theo các quy tắc của Web ACL. OAC kiểm soát cách CloudFront truy cập nguồn S3. Một phản hồi bị chặn cần được đối chiếu với đúng lớp xử lý.

- Em dùng hai câu hỏi để kiểm tra lại sơ đồ CloudFront và S3. Người dùng được phép tải ảnh theo đường nào? Nếu họ dùng thẳng URL của S3 thì chính sách bucket có cho đọc không? Với bucket riêng, em giữ Block Public Access và giới hạn quyền đọc cho distribution cần dùng qua OAC.

- Với cùng cửa hàng, em đặt thêm câu hỏi **điều gì xảy ra nếu cơ sở dữ liệu chính gặp sự cố ngay lúc thanh toán?**

    - Ở mô hình RDS Multi-AZ dùng một bản dự phòng, bản dự phòng phục vụ chuyển đổi khi có lỗi. Khi trang danh mục có quá nhiều lượt đọc, em sẽ xem xét read replica và tính đến độ trễ sao chép.
    - ElastiCache có thể giảm các lần đọc lặp lại cho danh mục sản phẩm. Khi chốt đơn, ứng dụng vẫn cần xác nhận lại giá và số lượng tồn ở nguồn dữ liệu chính vì bản sao trong cache có thể đã cũ.
    - Nếu người dùng xóa nhầm dữ liệu, thao tác xóa cũng có thể được sao chép. Khi đó cần một bản sao lưu hoặc điểm khôi phục phù hợp trước thời điểm xóa.
