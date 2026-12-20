---
title: "Worklog Tuần 2"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2

- Hiểu lợi ích của điện toán đám mây và mô hình trách nhiệm chung.
- Theo dõi chi phí, phân quyền truy cập và thực hành khởi tạo máy EC2.
- Phân biệt quyền đăng nhập của người quản trị với quyền ứng dụng cần khi chạy trên EC2.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | --- | :---: | :---: | --- |
| 2 | - Bắt đầu AWS Cloud Practitioner Essentials trên Skill Builder.<br>&emsp;+ Module 1 · Introduction to the Cloud.<br>&emsp;+ Lợi ích của cloud và trách nhiệm của khách hàng.<br>- Xác định các module trọng tâm cho bài kiểm tra tập huấn. | 05/10/2026 | 05/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Cloud advantages](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html)<br>[Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)<br>[AWS Support](https://docs.aws.amazon.com/awssupport/latest/user/aws-support-plans.html) |
| 3 | - Học Billing & Cost Management theo lịch Head in the Cloud.<br>&emsp;+ Thực hành đặt ngưỡng AWS Budgets qua email.<br>&emsp;+ Xem dấu hiệu chi tiêu bất thường và kênh hỗ trợ khi gặp sự cố. | 06/10/2026 | 06/10/2026 | [Head in the Cloud · HCMUTE](https://docs.google.com/spreadsheets/d/1dEtP3sYTaaOk0xDScSW3qLZTFD5DSaxsFkm8utMNKKQ/edit?gid=0#gid=0)<br>[FCAJ · AWS Budgets](https://000007.awsfcaj.com/)<br>[Video · Cost budget](https://www.youtube.com/watch?v=sd_KCcZOou0&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=16)<br>[AWS Cost Explorer](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/)<br>[Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html) |
| 4 | - Tìm hiểu IAM user, group, role và policy.<br>&emsp;+ Đọc một policy theo hành động, tài nguyên, điều kiện và hiệu lực.<br>&emsp;+ Tìm hiểu cách một ứng dụng nhận quyền tạm thời qua role.<br>&emsp;+ Liên hệ cách cấp quyền cho ứng dụng gọi mô hình trên Bedrock. | 07/10/2026 | 07/10/2026 | [FCAJ · IAM](https://000002.awsfcaj.com/)<br>[Video · Check permissions](https://www.youtube.com/watch?v=b3K5T69ZddE&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=204)<br>[IAM · Least Privilege](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)<br>[IAM evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)<br>[AWS STS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)<br>[Bedrock IAM](https://docs.aws.amazon.com/bedrock/latest/userguide/security-iam.html) |
| 5 | - Học Module 2 · Compute in the Cloud.<br>&emsp;+ Chọn AMI và loại máy EC2.<br>&emsp;+ So sánh chi phí chạy theo giờ, cam kết sử dụng và Spot.<br>&emsp;+ Xác định dữ liệu nào có thể mất khi dừng máy. | 08/10/2026 | 08/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Video · EC2 types](https://www.youtube.com/watch?v=e7XeKdOVq40&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=73)<br>[EC2 pricing](https://aws.amazon.com/ec2/pricing/)<br>[Video · Instance store](https://www.youtube.com/watch?v=6IHNDJ85aoQ&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=76) |
| 6 | - Thực hành theo lab EC2 với key pair, Security Group, SSH, EBS và IAM role.<br>&emsp;+ So sánh Stop với Terminate.<br>&emsp;+ Tìm hiểu thêm cách quản trị máy qua Session Manager. | 09/10/2026 | 09/10/2026 | [FCAJ · EC2](https://000004.awsfcaj.com/)<br>[FCAJ · IAM Role for EC2](https://000048.awsfcaj.com/)<br>[Video · EBS](https://www.youtube.com/watch?v=hKr_TfGP7NY&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=75)<br>[Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |

### Kết quả đạt được tuần 2

- Bắt đầu ôn các module **1–7, 9 và 11** theo hướng dẫn của chương trình. Khi luyện câu hỏi, em thử thay đổi một điều kiện trong đề rồi giải thích vì sao phương án ban đầu còn phù hợp hoặc cần thay đổi.

- Ngày 06/10, em thực hành đặt cảnh báo chi phí qua email trong **AWS Budgets**. Điều dễ nhầm là đặt ngân sách xong thì tài nguyên sẽ tự dừng khi chạm ngưỡng. Với cảnh báo em cấu hình, email chỉ giúp em biết lúc nào cần kiểm tra chi phí.

- Với chi phí một buổi lab tăng đột ngột, em dùng **Cost Explorer** để tìm dịch vụ và Region liên quan. **AWS Budgets** theo dõi ngưỡng em đặt trước. **AWS Cost Anomaly Detection** giúp phát hiện mức chi khác với xu hướng trước đó, kể cả khi tổng chi còn dưới ngân sách.

- Khi trao đổi với ChatGPT về chi phí của một máy chủ chỉ chạy vài giờ mỗi tuần, em nhận ra cần tính riêng thời gian chạy máy và thời gian giữ ổ đĩa. Sau khi dừng máy, ổ EBS vẫn có thể phát sinh phí. Khi chấm dứt máy, em cần kiểm tra tùy chọn xóa của từng ổ.

- Câu hỏi em dùng để hiểu **IAM role** là làm sao để EC2 đọc được ảnh trong S3 mà không phải chép khóa cá nhân lên máy.

    - Trust policy xác định ai được phép sử dụng role. Chính sách quyền xác định role được làm gì. Với EC2, instance profile gắn role với máy. SDK có thể sử dụng thông tin xác thực tạm thời do AWS STS cấp.
    - Nếu ứng dụng chỉ đọc ảnh trong một thư mục logic, em sẽ giới hạn `s3:GetObject` theo tiền tố của các đối tượng cần đọc. Em không cấp quyền xóa ảnh hay quản trị bucket chỉ để giải quyết lỗi truy cập.

- Khi gặp `AccessDenied`, em kiểm tra danh tính đang gọi, hành động, tài nguyên và điều kiện áp dụng. Một lệnh từ chối rõ ràng trong chính sách có hiệu lực vẫn chặn yêu cầu dù có chính sách khác cho phép. Điều này giúp em thu hẹp nguyên nhân trước khi đề xuất bổ sung quyền.

- Biết cách chọn cấu hình EC2 từ yêu cầu của ứng dụng.

    - AMI xác định hệ điều hành và phần mềm ban đầu. Instance type quyết định CPU và bộ nhớ. EBS cung cấp ổ lưu trữ khối. Với tác vụ nặng tính toán, em xem xét nhóm máy tối ưu CPU. Với bộ dữ liệu lớn cần giữ trong RAM, em ưu tiên dung lượng bộ nhớ.
    - AWS vận hành hạ tầng bên dưới. Với EC2, em vẫn phải quản lý hệ điều hành khách, cập nhật phần mềm và giới hạn kết nối đến máy.

- Với bài lab dùng SSH, em kiểm tra cổng và nguồn được phép kết nối. Trong môi trường đã cấu hình **Systems Manager Session Manager**, em có thể mở phiên quản trị qua IAM mà không cần mở cổng SSH từ Internet. Điều kiện cần kiểm tra gồm SSM Agent, quyền của máy và đường kết nối đến các điểm cuối dịch vụ.

- Cách chọn phương án trả phí phụ thuộc vào phần tải có thể dự đoán trước.

    - On-Demand phù hợp với buổi lab ngắn. Spot phù hợp hơn với công việc có thể chạy lại sau gián đoạn. Với tải nền ổn định, em mới so sánh mức cam kết của Savings Plans với điều kiện áp dụng của Reserved Instances.
    - Dữ liệu trên instance store có thể mất khi dừng máy. Nếu cần giữ kết quả, em sẽ chuyển dữ liệu sang nơi lưu bền vững trước khi dừng.
