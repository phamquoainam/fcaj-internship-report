---
title: "Tự đánh giá"
date: 2026-12-20
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Khi bắt đầu kỳ thực tập tại AWS, em tự đặt cho mình một mục tiêu. Sau ba tháng, khi nhìn vào sơ đồ hạ tầng của một doanh nghiệp, em muốn giải thích được vì sao họ chọn cách thiết kế đó. Nếu doanh nghiệp muốn phục vụ thêm khách hàng hoặc giảm chi phí vận hành, em sẽ đề xuất thay đổi ở đâu? Em muốn có đủ kiến thức để trả lời câu hỏi ấy và hiểu cả những bất lợi mà đề xuất của mình có thể đem lại.

Nhìn lại [tuần đầu tiên](../1-worklog/1.1-week1/), em còn phải dừng ở từng mũi tên trên sơ đồ một trang web để xem yêu cầu đi từ đâu đến đâu. Đến [tuần 8](../1-worklog/1.8-week8/), em thử dùng sáu trụ cột của AWS Well-Architected để đánh giá một cửa hàng trực tuyến. Em bắt đầu từ một tình huống rất quen thuộc với người mua. Khách đã bấm đặt hàng mà màn hình vẫn báo “Đang xử lý”. Nếu được giao tìm nguyên nhân, em sẽ bắt đầu từ đâu?

Lần này, em đã biết tách thời điểm hệ thống nhận yêu cầu khỏi thời điểm đơn hàng được lưu. Em cũng biết chọn số liệu cần xem để phân biệt đơn đang chờ trong hàng đợi với trường hợp ứng dụng xử lý chậm. Đó là lúc em thấy những bài lab riêng lẻ về AWS bắt đầu liên kết với nhau.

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

Phần em còn phải rèn nhiều nhất là đưa ra khuyến nghị khi có nhiều phương án cùng đáp ứng yêu cầu. Khi đọc [bài của Vĩ về tối ưu chi phí](../3-blogsposted/3.3-blog3/), em học được cách tách từng khoản để xem thay đổi nào thực sự đáng làm. Áp dụng vào [dự toán của nhóm](../5-workshop/5-cost-optimization/), em thấy CloudFront và WAF chiếm 7,18 USD trong tổng số 8,45 USD mỗi tháng. Đổi gói có thể giảm đáng kể chi phí, nhưng em còn phải xem nhóm có giữ được các quy tắc bảo vệ và mức độ chi tiết của nhật ký cần cho việc tìm lỗi hay không.

Với những đồ án ở trường và dự án cá nhân sắp tới, em muốn tập viết một trang giải thích cho mỗi quyết định thiết kế quan trọng. Em sẽ ghi lại yêu cầu ban đầu, hai phương án đã cân nhắc và lý do chọn một trong hai. Khi ứng dụng chạy, em sẽ dùng số liệu thực tế để xem nhận định ban đầu của mình đúng đến đâu. Đó là cách em muốn tiếp tục rèn khả năng đánh giá hạ tầng trước khi đảm nhận những hệ thống lớn hơn.
