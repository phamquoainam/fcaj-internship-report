---
title: "Worklog Tuần 4"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

- So sánh các cách chạy ứng dụng khi lưu lượng thay đổi.
- Thực hành với Lambda và chọn hình thức lưu trữ phù hợp cho từng loại dữ liệu.
- Chọn cách chạy ứng dụng web, tác vụ định kỳ và công việc xử lý theo lô.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | --- | :---: | :---: | --- |
| 2 | - Học tiếp Module 2 về khả năng mở rộng.<br>&emsp;+ EC2 Auto Scaling, kiểm tra trạng thái máy.<br>&emsp;+ Phân phối lưu lượng với Elastic Load Balancing. | 19/10/2026 | 19/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Video · Auto Scaling](https://www.youtube.com/watch?v=bbLcPitXJSY&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=79)<br>[ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html) |
| 3 | - Học Module 3 về EC2, Lambda và container.<br>&emsp;+ Phân biệt ECR, ECS, EKS và Fargate.<br>&emsp;+ So sánh phương án chạy một website nhỏ, một ứng dụng web và một lô tác vụ.<br>&emsp;+ Tìm hiểu cách Lambda gửi yêu cầu tóm tắt qua Converse API. | 20/10/2026 | 20/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Lambda basics](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html)<br>[AWS Containers](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/containers.html)<br>[Lambda practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)<br>[Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |
| 4 | - Thực hành dừng và khởi động EC2 bằng Lambda.<br>&emsp;+ Kiểm tra thẻ, quyền của hàm, log và trạng thái máy.<br>&emsp;+ Xem cách đặt lịch chạy tự động bằng EventBridge Scheduler. | 21/10/2026 | 21/10/2026 | [FCAJ · Lambda](https://000022.awsfcaj.com/)<br>[Video · Lambda role](https://www.youtube.com/watch?v=7_1A2Jxl7_c&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=166)<br>[Video · Check result](https://www.youtube.com/watch?v=lwTy-DeCuBY&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=169)<br>[EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)<br>[S3 event notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html) |
| 5 | - Học Module 6 về EBS, EFS, FSx và S3.<br>&emsp;+ Phân biệt ổ đĩa, tệp dùng chung và đối tượng.<br>&emsp;+ So sánh kết nối lưu trữ tại chỗ với việc chuyển một tập dữ liệu lên AWS. | 22/10/2026 | 22/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Video · Storage](https://www.youtube.com/watch?v=hsCfP0IxoaM&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=103)<br>[Amazon EFS](https://aws.amazon.com/efs/)<br>[AWS DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html) |
| 6 | - Thực hành tạo bucket và tải tệp lên S3.<br>&emsp;+ Kiểm tra object key và phiên bản tệp.<br>&emsp;+ Xem cách đặt vòng đời dữ liệu và dọn tài nguyên.<br>&emsp;+ So sánh thời gian lấy lại tệp và chi phí của từng lớp lưu trữ. | 23/10/2026 | 23/10/2026 | [FCAJ · S3](https://000057.awsfcaj.com/)<br>[Video · S3 bucket](https://www.youtube.com/watch?v=YPqB11Jhu8g&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=137)<br>[Video · Versioning](https://www.youtube.com/watch?v=85Q1Tgdey18&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=146)<br>[S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |

### Kết quả đạt được tuần 4

- Trong bài dùng **Lambda để dừng EC2**, em kiểm tra kết quả ở hai nơi.

    - Xem mã yêu cầu, thời gian chạy, bộ nhớ đã dùng và thông báo lỗi trong log.
    - Trong bài dừng EC2, em còn phải kiểm tra đúng mã máy và trạng thái sau khi gọi hàm. Hàm chạy xong vẫn có thể chưa chọn đúng máy cần dừng.

- Từ bài dừng EC2, em nghĩ đến trường hợp phòng lab chỉ mở vài giờ mỗi ngày. **EventBridge Scheduler** có thể gọi hàm theo lịch. Trước khi tự động hóa, em cần chọn đúng múi giờ, lọc máy theo thẻ và kiểm tra hàm sẽ làm gì nếu máy đã dừng. Máy dùng chung ngoài giờ phải được loại khỏi lịch.

- Từ bài Cloud Quest về thay máy lỗi, em hiểu cách phối hợp giữa bộ cân bằng tải và nhóm Auto Scaling.

    - Bộ cân bằng tải kiểm tra tình trạng các máy đích để phân phối yêu cầu.
    - Auto Scaling duy trì số máy mong muốn trong giới hạn tối thiểu và tối đa. Thay một máy hỏng có thể giữ nguyên số máy mong muốn.
    - ALB phù hợp khi cần định tuyến theo đường dẫn HTTP. NLB xử lý kết nối ở tầng vận chuyển. Gateway Load Balancer phục vụ các thiết bị mạng ảo.

- Biết chọn môi trường chạy ứng dụng theo phần việc cần kiểm soát.

    | Mô hình | Khi em cân nhắc sử dụng |
    | --- | --- |
    | EC2 | Cần cài phần mềm hoặc quản lý hệ điều hành của máy. |
    | Container | Cần đóng gói ứng dụng và thư viện để chạy nhất quán giữa các môi trường. |
    | Lambda | Xử lý tác vụ có thời gian giới hạn khi có sự kiện, chẳng hạn dừng các máy có thẻ phù hợp. |

- Em thử mô tả cách kết hợp **Lambda và Amazon Bedrock** cho một phản hồi dài. Lambda nhận phần văn bản cần xử lý và gửi yêu cầu qua `Converse`. Em muốn kết quả có ba ý ngắn, gồm vấn đề của khách, việc nhân viên đã làm và việc còn chờ. Nếu hội thoại chưa có kết luận, phần kết quả cần ghi rõ điều đó.

    - Tình huống em quan tâm là khi mô hình trả lời chậm. Nhân viên vẫn cần đọc được tin gốc và tiếp tục hỗ trợ khách. Vì vậy em sẽ tách thao tác tóm tắt khỏi bước lưu tin.

- Chọn được nơi lưu dữ liệu khi ứng dụng chạy trên nhiều máy.

    - EBS cung cấp ổ đĩa cho máy. EFS cho phép nhiều máy truy cập cùng hệ thống tệp. S3 lưu đối tượng theo bucket và key.
    - Khi hỏi thêm về trường hợp người dùng tải ảnh lên máy A rồi đọc từ máy B, em nhận ra ảnh cần nằm ở nơi cả hai máy có thể truy cập.
    - Với S3 đã bật versioning, em cần tính cả dung lượng của các phiên bản cũ khi ước tính chi phí.

- Trong bài S3, em đối chiếu object key và phiên bản của tệp đã tải lên. Điểm em cần nhớ lúc dọn lab là cùng một key có thể còn nhiều phiên bản. Chỉ nhìn danh sách tệp hiện tại rất dễ bỏ sót phần dung lượng đó.
