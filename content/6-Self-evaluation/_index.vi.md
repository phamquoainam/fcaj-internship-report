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
| **Kiến thức chuyên môn** | Khá | Em đã phân biệt được [hai nhu cầu của một cửa hàng](../1-worklog/1.5-week5/). Bản dự phòng giúp khôi phục dịch vụ khi gặp sự cố, còn bản sao chỉ đọc giúp chia tải khi nhiều khách cùng xem sản phẩm. Em còn thiếu kinh nghiệm đánh giá chi phí của từng phương án ở quy mô lớn. |
| **Khả năng tự học và nghiên cứu** | Tốt | Em học trên AWS Skill Builder, làm lab theo video AWS Study Group và hoàn thành [12 nhiệm vụ Cloud Quest](../1-worklog/1.3-week3/). Khi dùng ChatGPT để tìm hiểu thêm, em đối chiếu câu trả lời với tài liệu AWS và thử thay đổi một điều kiện trong bài để kiểm tra cách hiểu của mình. |
| **Tính chủ động trong công việc** | Tốt | Khi viết [bài blog về CloudFront và GTA VI](../3-blogsposted/3.1-blog1/), em tìm thêm nguồn để kiểm tra số liệu. Nhờ vậy em phân biệt được lưu lượng của cả nhóm dịch vụ trò chơi và video với lưu lượng tải riêng một trò chơi. |
| **Kỷ luật và tuân thủ quy định** | Tốt | Em sắp xếp thời gian tự học, tham gia 10 buổi tại văn phòng và hoàn thành [nhật ký 12 tuần](../1-worklog/). Khi tổng hợp, em phải ước tính một số ngày làm lab. Em cần ghi lại ngày thực hiện ngay khi lưu kết quả. |
| **Kỹ năng giao tiếp** | Tốt | Khi trao đổi với mentor và các bạn, em tập trình bày cách mình đang hiểu vấn đề trước khi đặt câu hỏi. Viết bài cho AWS Study Group VN cũng giúp em học cách giải thích một khái niệm kỹ thuật bằng ví dụ quen thuộc với người đọc. |
| **Làm việc nhóm** | Tốt | Em cùng Duy thống nhất cách cấp vé kết nối WebSocket. Khi chuẩn bị kiểm thử với Nhật Anh và Trung Nam, em gửi dữ liệu mẫu, các bước thực hiện và kết quả mong đợi để các bạn có thể tự kiểm tra. |
| **Năng lực giải quyết vấn đề** | Tốt | Từ câu hỏi [vì sao đã mở cổng mà vẫn không kết nối được](../1-worklog/1.3-week3/), em học cách kiểm tra địa chỉ máy và lần theo cả đường đi lẫn đường về của dữ liệu trước khi quyết định sửa cấu hình. |
| **Đóng góp cho Workshop** | Tốt | Em phụ trách tiếp nhận, lưu tin nhắn và REST API của OmniInbox. Em đã ghi lại [cách xử lý lỗi khiến nhân viên có thể bỏ sót tin mới](../5-workshop/#gap-c), kèm kết quả kiểm thử trước và sau khi sửa. |

### Từ việc đọc kiến trúc đến đề xuất cải tiến

Khi đọc [bài của Vĩ về tối ưu chi phí](../3-blogsposted/3.3-blog3/), em học được cách so sánh từng khoản để biết nên bắt đầu từ đâu. Trong [dự toán của nhóm](../5-workshop/5-cost-optimization/), CloudFront và WAF chiếm 7,18 USD trên tổng số 8,45 USD mỗi tháng. Thoạt nhìn, đổi gói là lựa chọn hấp dẫn. Nhưng trước khi đề xuất, em còn phải kiểm tra xem gói mới có hỗ trợ các quy tắc bảo vệ đang dùng và ghi lại đủ thông tin để nhóm tìm lỗi hay không.

**Sau 12 tuần, em đã đạt được phần đầu của mục tiêu.** Với những hệ thống có quy mô tương tự các đồ án đã làm, em có thể giải thích cách các thành phần phối hợp, so sánh một số phương án và chỉ ra điểm nên cải thiện. Điều em còn thiếu là kinh nghiệm dùng số liệu vận hành thực tế để đánh giá liệu một thay đổi có đáng với chi phí và rủi ro mà doanh nghiệp phải chịu hay không.

Trong các đồ án ở trường và dự án cá nhân sắp tới, em sẽ ghi lại những phương án đã cân nhắc và lý do mình lựa chọn. Khi ứng dụng đi vào hoạt động, em muốn đối chiếu kết quả thực tế với dự tính ban đầu để rút kinh nghiệm cho lần thiết kế sau.
