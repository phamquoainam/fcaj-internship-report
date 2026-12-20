---
title: "Worklog Tuần 1"
date: 2026-10-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1

- Làm quen với chương trình First Cloud AI Journey và cách học qua các bài lab của AWS Study Group.
- Biết cách bảo vệ tài khoản, tìm dịch vụ và kiểm tra chi phí trước khi thực hành.
- Đọc được một sơ đồ đơn giản và giải thích người dùng truy cập ứng dụng bằng cách nào.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | --- | :---: | :---: | --- |
| 5 | - Tìm hiểu yêu cầu thực tập, cách ghi nhật ký và hướng dẫn tạo tài khoản AWS.<br>- Học Compute & Networking trong chương trình Head in the Cloud của AWS Student Builder Group HCMUTE.<br>&emsp;+ Phân biệt mô hình dịch vụ và trách nhiệm quản lý.<br>&emsp;+ Đọc ký hiệu AWS trên sơ đồ mẫu. | 01/10/2026 | 01/10/2026 | [First Cloud Journey Kick off 2024](https://www.youtube.com/watch?v=AQlsd0nWdZk&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i)<br>[Head in the Cloud · HCMUTE](https://docs.google.com/spreadsheets/d/1dEtP3sYTaaOk0xDScSW3qLZTFD5DSaxsFkm8utMNKKQ/edit?gid=0#gid=0)<br>[FCAJ · AWS account](https://000001.awsfcaj.com/)<br>[Cloud models](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/types-of-cloud-computing.html)<br>[AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| 6 | - Làm quen với AWS Management Console, kiểm tra tài khoản và Region.<br>&emsp;+ Xem MFA, Credits, Billing và cảnh báo ngân sách.<br>&emsp;+ Tìm hiểu cách gắn thẻ tài nguyên theo bài lab để kiểm tra sau buổi học.<br>- Xem tổng quan Amazon Bedrock qua ví dụ tóm tắt phản hồi khách hàng. | 02/10/2026 | 02/10/2026 | [Video · AWS tools](https://www.youtube.com/watch?v=2PQYqH_HkXw&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=8)<br>[Video · MFA](https://www.youtube.com/watch?v=1dG5xutGbr4&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=12)<br>[FCAJ · AWS Budgets](https://000007.awsfcaj.com/)<br>[Video · Cost & support](https://www.youtube.com/watch?v=IY61YlmXQe8&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=9)<br>[Tag Editor](https://docs.aws.amazon.com/tag-editor/latest/userguide/tag-editor.html)<br>[Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) |

### Kết quả đạt được tuần 1

- Trong buổi **Compute & Networking ngày 01/10** của HCMUTE, em tập đọc sơ đồ một trang web. Từ lúc em nhập địa chỉ đến lúc trình duyệt hiển thị trang, yêu cầu đi qua những đâu?

- Em lần theo đường đi từ trình duyệt đến nơi tiếp nhận yêu cầu, máy xử lý và nơi lưu dữ liệu.

    - Em phân biệt khung AWS Cloud, Region, VPC và Availability Zone với biểu tượng dịch vụ. Một đường nối cần cho thấy bên nào bắt đầu yêu cầu và dữ liệu nào được chuyển đi.
    - Khi đọc sơ đồ mẫu bằng draw.io, em đối chiếu tên dịch vụ với bộ AWS Architecture Icons. Nếu chưa giải thích được một mũi tên, em ghi lại câu hỏi để tìm hiểu trong bài lab tiếp theo.

- Phân biệt được **tài khoản gốc** và **danh tính dùng hằng ngày**.

    - Tài khoản gốc dành cho những thao tác quản trị đặc biệt. MFA bổ sung một bước xác minh khi đăng nhập.
    - Khi thực hành, em cần sử dụng danh tính có quyền phù hợp với công việc.

- Biết cách đọc thông tin trong **Billing**.

    - Credits cho biết khoản tín dụng còn có thể áp dụng cho chi phí đủ điều kiện.
    - Để biết một bài lab đã phát sinh những khoản nào, em cần xem chi phí theo dịch vụ và kỳ sử dụng.

- Để tránh bỏ sót tài nguyên sau mỗi buổi học, em có thể dùng thẻ như `Project` và `Environment`. AWS Resource Groups Tag Editor giúp tìm các tài nguyên được hỗ trợ theo thẻ và Region. Với tài nguyên chưa gắn thẻ, em vẫn phải kiểm tra trực tiếp trong dịch vụ tương ứng.

- Sau mỗi video của AWS Study Group, em làm theo bài lab rồi hỏi thêm ChatGPT về những chỗ còn vướng. Em thường thay đổi một yêu cầu để xem lựa chọn dịch vụ có thay đổi theo không. Ví dụ, nếu chỉ cần phục vụ vài tệp HTML và ảnh, em sẽ xem xét lưu trữ tĩnh trước khi quyết định duy trì một máy chủ chạy liên tục.
