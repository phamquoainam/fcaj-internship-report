---
title: "Tự đánh giá"
date: 2026-12-20
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Khi bắt đầu kỳ thực tập tại AWS, em muốn học cách đọc sơ đồ hạ tầng của một doanh nghiệp và giải thích vì sao đội ngũ kỹ thuật lại chọn cách thiết kế ấy. Xa hơn, em muốn biết khi nào nên giữ nguyên hệ thống, khi nào cần cải tiến và mỗi thay đổi sẽ ảnh hưởng thế nào đến chi phí cũng như trải nghiệm của người dùng.

Ở [tuần đầu tiên](../1-worklog/1.1-week1/), em còn phải dừng ở từng mũi tên trên sơ đồ một trang web để xem yêu cầu đi từ đâu đến đâu. Đến [tuần 8](../1-worklog/1.8-week8/), em thử dùng sáu trụ cột của AWS Well-Architected để đánh giá kiến trúc một cửa hàng trực tuyến. Em bắt đầu bằng tình huống khách đã đặt hàng nhưng màn hình vẫn báo “Đang xử lý”.

Lúc ấy, em đã biết phân biệt thời điểm hệ thống nhận yêu cầu với thời điểm đơn hàng được lưu. Để tìm nguyên nhân đơn bị chậm, em biết cần xem cả thời gian chờ trong hàng đợi lẫn thời gian xử lý của ứng dụng. Qua bài tập này, em bắt đầu hiểu các dịch vụ mình từng học riêng lẻ phối hợp với nhau như thế nào.

### Tự đánh giá sau 12 tuần

| Tiêu chí | Mức tự đánh giá | Nhận xét của em |
| --- | :---: | --- |
| **Kiến thức chuyên môn** | Khá | Qua [bài tập về cơ sở dữ liệu](../1-worklog/1.5-week5/), em học cách chọn dịch vụ dựa trên nhu cầu của cửa hàng. Để duy trì hoạt động khi máy chính gặp sự cố, em cân nhắc RDS Multi-AZ với một bản dự phòng. Nếu trang danh mục chậm vì quá nhiều lượt đọc, em xem xét bản sao chỉ đọc và độ trễ sao chép.<br>Em tự chấm Khá vì vẫn cần thêm kinh nghiệm dùng số liệu vận hành để so sánh chi phí và hiệu quả của từng phương án. |
| **Khả năng tự học và nghiên cứu** | Tốt | Em kết hợp các bài học trên AWS Skill Builder với video thực hành của AWS Study Group và đã hoàn thành [12 nhiệm vụ Cloud Quest](../1-worklog/1.3-week3/). Sau mỗi bài, em thường thay đổi một giả định để kiểm tra cách hiểu của mình.<br>Với [máy EC2 chỉ chạy vài giờ mỗi tuần](../1-worklog/1.2-week2/), em tìm hiểu thêm về chi phí khi dừng máy. Sau khi trao đổi với ChatGPT và đối chiếu với tài liệu AWS, em nhận ra cần tính riêng chi phí lưu trữ EBS vì khoản này vẫn có thể phát sinh khi máy đã dừng. |
| **Tính chủ động trong công việc** | Tốt | Khi chuẩn bị [bài viết về CloudFront và GTA VI](../3-blogsposted/3.1-blog1/), em muốn biết có thể dùng con số 122 Tbps để mô tả riêng đợt tải game này hay không. Đọc kỹ bài của AWS, em thấy số liệu này bao gồm cả lưu lượng tải game và phát video.<br>Em còn tìm thêm phân tích của RIPE Labs về những mạng phân phối nội dung mà người chơi sử dụng. Trong bài đăng, em ghi rõ phạm vi của từng số liệu để người đọc tránh nhầm lẫn. |
| **Kỷ luật và tuân thủ quy định** | Tốt | Em tham gia 10 buổi tại văn phòng và duy trì lịch tự học trong thời gian làm dự án. Trong [nhật ký 12 tuần](../1-worklog/), em ghi công việc theo ngày, dẫn nguồn tài liệu và tổng hợp kết quả từng tuần. Em cũng lưu ảnh check-in và ghi lại nội dung của [ba sự kiện đã tham dự](../4-eventparticipated/).<br>Khi tổng hợp báo cáo, em phải ước tính một số ngày làm lab và đã ghi chú rõ. Lần sau em sẽ ghi ngày vào tên tệp ngay khi lưu kết quả. |
| **Kỹ năng giao tiếp** | Tốt | Khi trao đổi với các anh chị mentor và các bạn, em tập nói rõ mình đã thử cách nào và còn vướng ở đâu. Em cũng học được cách làm cho một yêu cầu bớt mơ hồ.<br>Sau [buổi chia sẻ về Kiro](../4-eventparticipated/4.1-event1/), em áp dụng vào đồ án ở trường bằng cách mô tả thao tác của người dùng và kết quả mong đợi trước khi viết code. Dựa trên ví dụ đó, cả nhóm dễ thống nhất khi nào có thể xem một tính năng là hoàn thành. |
| **Làm việc nhóm** | Tốt | Ở [tuần 9](../1-worklog/1.9-week9/), em cùng Duy thống nhất cách kết nối WebSocket. Em phụ trách cấp vé qua REST API, còn Duy xử lý kết nối.<br>Đến [tuần 12](../1-worklog/1.12-week12/), em chuẩn bị hướng dẫn tạo, kiểm tra và thu hồi dữ liệu thử cho Nhật Anh và Trung Nam. Khi Nhật Anh thử gửi lại một tin bị lỗi trên Portal, em đối chiếu với dữ liệu phía máy chủ. Nhóm xác nhận trạng thái chuyển từ `FAILED` sang `SENT`, mã tin giữ nguyên và lịch sử không có thêm bản ghi. |
| **Năng lực giải quyết vấn đề** | Tốt | Trong [bài thực hành mạng](../1-worklog/1.3-week3/), em tập khoanh vùng nguyên nhân khi đã mở cổng mà vẫn chưa truy cập được máy chủ. Em kiểm tra địa chỉ máy, bảng định tuyến và quy tắc mạng ở cả hai chiều.<br>Nếu đã nhận được phản hồi `403` từ đúng dịch vụ, em chuyển sang kiểm tra danh tính và quyền truy cập. Qua đó, em biết dựa vào kết quả của từng bước để quyết định nên kiểm tra gì tiếp theo, tránh thay đổi nhiều cấu hình cùng lúc. |
| **Đóng góp cho Workshop** | Tốt | Em phụ trách phần tiếp nhận, lưu tin nhắn và REST API của OmniInbox. Em đã [sửa lỗi đặt nhầm số tin chưa đọc về 0](../5-workshop/#gap-c) khi có tin mới đến trong lúc nhân viên trả lời. Sau khi em bổ sung điều kiện kiểm tra phiên bản hội thoại, kết quả kiểm thử cục bộ tăng từ 4/5 lên 5/5 ca đạt.<br>Trong [hướng dẫn phục hồi tin lỗi](../5-workshop/4-testing-demo/3-deduplication-retry-dlq/), em cũng chỉ rõ cách đối chiếu mã tin trước và sau khi xử lý lại để người làm lab tự xác nhận kết quả. |

### Từ việc đọc kiến trúc đến đề xuất cải tiến

Khi đọc [bài của Vĩ về tối ưu chi phí](../3-blogsposted/3.3-blog3/), em học được cách so sánh từng khoản để biết nên bắt đầu từ đâu. Trong [dự toán của nhóm](../5-workshop/5-cost-optimization/), CloudFront và WAF chiếm 7,18 USD trên tổng số 8,45 USD mỗi tháng. Thoạt nhìn, đổi gói là lựa chọn hấp dẫn. Nhưng trước khi đề xuất, em còn phải kiểm tra xem gói mới có hỗ trợ các quy tắc bảo vệ đang dùng và ghi lại đủ thông tin để nhóm tìm lỗi hay không.

**Sau 12 tuần, em đã đạt được phần đầu của mục tiêu.** Với những hệ thống có quy mô tương tự các đồ án đã làm, em có thể giải thích cách các thành phần phối hợp, so sánh một số phương án và chỉ ra điểm nên cải thiện. Điều em còn thiếu là kinh nghiệm dùng số liệu vận hành thực tế để đánh giá liệu một thay đổi có đáng với chi phí và rủi ro mà doanh nghiệp phải chịu hay không.

Trong các đồ án ở trường và dự án cá nhân sắp tới, em sẽ ghi lại những phương án đã cân nhắc và lý do mình lựa chọn. Khi ứng dụng đi vào hoạt động, em muốn đối chiếu kết quả thực tế với dự tính ban đầu để rút kinh nghiệm cho lần thiết kế sau.
