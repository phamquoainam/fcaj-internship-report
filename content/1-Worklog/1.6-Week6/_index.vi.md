---
title: "Worklog Tuần 6"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

- Phân biệt bảo vệ dữ liệu, quyền của dịch vụ và xác thực người dùng.
- Biết tra cứu danh tính và thao tác đã làm thay đổi tài nguyên AWS.
- Biết cách kiểm tra quyền của người được phép sử dụng chức năng và xác nhận hệ thống từ chối người thiếu quyền.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | --- | :---: | :---: | --- |
| 2 | - Ôn Module 9 về bảo mật và trách nhiệm chung.<br>&emsp;+ Phân biệt TLS với mã hóa dữ liệu lưu trên S3 bằng KMS.<br>&emsp;+ Đọc nguyên tắc bảo vệ dữ liệu và giới hạn quyền theo từng lớp. | 02/11/2026 | 02/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[FCAJ · KMS](https://000033.awsfcaj.com/)<br>[Video · KMS key](https://www.youtube.com/watch?v=XdUKBuwEEr8&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=193)<br>[Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/design-principles.html) |
| 3 | - So sánh Systems Manager Parameter Store và Secrets Manager.<br>&emsp;+ Phân loại cấu hình, khóa API, mật khẩu và token.<br>&emsp;+ Xem cách cấp quyền đọc bí mật cho đúng role và cách xử lý khi khóa bị lộ. | 03/11/2026 | 03/11/2026 | [Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)<br>[SecureString & KMS](https://docs.aws.amazon.com/systems-manager/latest/userguide/secure-string-parameter-kms-encryption.html)<br>[Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)<br>[Secrets Manager practices](https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html)<br>[AWS access keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html) |
| 4 | - Tìm hiểu Cognito User Pool, App Client và Identity Pool.<br>&emsp;+ Phân biệt tài khoản người dùng ứng dụng với danh tính nhân viên.<br>&emsp;+ Xem cách phát hiện tài nguyên có quyền truy cập từ bên ngoài. | 04/11/2026 | 04/11/2026 | [FCAJ · Cognito](https://000141.awsfcaj.com/)<br>[Cognito user pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html)<br>[Video · Cognito](https://www.youtube.com/watch?v=pZ2fgEFK3Vs&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=152)<br>[IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html) |
| 5 | - Phân biệt các loại token của Cognito và cách API Gateway xác thực yêu cầu.<br>&emsp;+ Phân tích tình huống truy cập đơn hàng của người khác.<br>&emsp;+ Xác định quyền cần thiết cho từng hàm backend.<br>&emsp;+ Xem cách hạn chế dữ liệu nhạy cảm trong đầu vào và đầu ra của mô hình. | 05/11/2026 | 05/11/2026 | [Cognito tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html)<br>[Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-enable-cognito-user-pool.html)<br>[JWT verification](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html)<br>[IAM · Least Privilege](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)<br>[Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html)<br>[Sensitive information](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-sensitive-filters.html) |
| 6 | - Tìm hiểu cách tra cứu CloudTrail Event History theo thời gian, danh tính và thao tác API.<br>&emsp;+ Đối chiếu nguồn cảnh báo bảo mật với lịch sử cấu hình.<br>&emsp;+ Tham khảo cách quản trị nhiều tài khoản AWS. | 06/11/2026 | 06/11/2026 | [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)<br>[Event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)<br>[Video · CloudTrail](https://www.youtube.com/watch?v=3G6RW9gpwM4&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=196)<br>[Video · Security Hub](https://www.youtube.com/watch?v=YnLo4MgOXyA&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=158)<br>[AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html) |

### Kết quả đạt được tuần 6

- Ví dụ em thấy rõ nhất về **xác thực và phân quyền** là hai khách hàng cùng đăng nhập thành công nhưng chỉ được xem đơn của mình.

    - API cần kiểm tra chữ ký, nơi phát hành, thời hạn và loại token. Tùy loại token, còn phải đối chiếu ứng dụng nhận token hoặc phạm vi quyền. Backend lấy danh tính đã được xác thực để kiểm tra chủ sở hữu bản ghi.
    - Với dữ liệu thử, em sẽ so sánh ba trường hợp. Chủ đơn đọc được dữ liệu của mình. Người khác có token hợp lệ vẫn không xem được đơn đó. Yêu cầu thiếu token trên đường dẫn được bảo vệ bị từ chối. Em sẽ lưu mã phản hồi và mã yêu cầu, đồng thời che thông tin nhạy cảm.
    - Với nhân viên quản trị nhiều tài khoản, em xem xét IAM Identity Center. **IAM Access Analyzer** giúp rà lại các tài nguyên được hỗ trợ có thể bị chia sẻ ngoài phạm vi tin cậy và kiểm tra chính sách trước khi cấp quyền.

- Phân biệt được hai cách dùng Cognito. User Pool quản lý tài khoản và xác thực người dùng ứng dụng. Identity Pool có thể cấp thông tin xác thực AWS tạm thời theo vai trò.

- Hiểu cách ứng dụng duy trì phiên đăng nhập.

    - ID token cung cấp thông tin danh tính. Access token thể hiện quyền truy cập theo phạm vi được cấp. Refresh token giúp ứng dụng lấy token mới.
    - Khi đọc một JWT, em phân biệt phần tiêu đề, nội dung và chữ ký. Chỉ giải mã phần nội dung chưa đủ để xác nhận token hợp lệ.

- Biết cách phân loại cấu hình trước khi lưu trong **Parameter Store**.

    | Kiểu tham số | Ví dụ | Điểm cần lưu ý |
    | --- | --- | --- |
    | String | Tên môi trường | Phù hợp với cấu hình dạng văn bản thông thường. |
    | StringList | Danh sách các giá trị | Tách các phần tử bằng dấu phẩy. |
    | SecureString | Thông tin xác minh nguồn gửi | Giới hạn quyền đọc và giải mã. Nếu cần quản lý xoay vòng bí mật, em cân nhắc Secrets Manager. |

- Phân biệt được mã hóa dữ liệu trên đường truyền với mã hóa khi lưu trữ.

    - TLS bảo vệ dữ liệu đang truyền giữa các bên. Với tệp lưu trong S3, em xem phương thức mã hóa và quyền dùng khóa tương ứng.
    - Khi ứng dụng có quyền đọc tệp nhưng chưa giải mã được, em kiểm tra tiếp chính sách khóa KMS và quyền của role.

- Với một đoạn chat có số điện thoại và email, phần cần tóm tắt thường chỉ là yêu cầu của khách và cách xử lý. Em sẽ loại các trường nhận dạng không cần thiết trước khi gọi mô hình. **Amazon Bedrock Guardrails** có thể hỗ trợ chặn hoặc che các loại thông tin nhạy cảm đã cấu hình. Ứng dụng vẫn phải kiểm tra quyền đọc hội thoại trước khi lấy dữ liệu và tránh ghi nội dung riêng tư vào log.

- Nếu phát hiện một bucket bị mở quyền ngoài dự kiến, em sẽ lần theo từng câu hỏi.

    - **Ai đã thay đổi?** CloudTrail có thể ghi nhận lời gọi API quản trị cùng thời điểm và danh tính. Để tra cứu thao tác trên từng đối tượng S3, cần cấu hình ghi nhận data events phù hợp.
    - **Cấu hình nào đã thay đổi?** AWS Config có thể cung cấp lịch sử cấu hình của tài nguyên được theo dõi và kết quả đánh giá theo quy tắc.
    - **Có dấu hiệu rủi ro nào khác?** GuardDuty giúp phát hiện hoạt động đáng ngờ. Inspector đánh giá lỗ hổng trên các tài nguyên được hỗ trợ. Macie giúp phát hiện dữ liệu nhạy cảm trong S3. Security Hub tập hợp các phát hiện để ưu tiên xử lý.
