---
title: "Tự đánh giá"
date: 2026-12-20
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong tám tuần đầu của First Cloud AI Journey, em học các dịch vụ AWS qua AWS Skill Builder, video của AWS Study Group và các bài thực hành trên Cloud Quest. Từ [tuần 9](../1-worklog/1.9-week9/), em phụ trách tiếp nhận tin nhắn, xử lý dữ liệu và xây dựng REST API cho Portal của **OmniInbox**.

Có một câu hỏi em theo đuổi đến cuối kỳ. Khi hệ thống trả về `QUEUED`, làm sao em biết tin của khách đã được lưu và Portal của nhân viên đã nhận được tin? Đến [tuần 12](../1-worklog/1.12-week12/), trong lượt đo R1810, nhóm em đã đối chiếu đủ 20 mã tin trong lịch sử với 20 tin Portal nhận được. Em thấy mình tiến bộ nhất ở việc biết cần tìm bằng chứng ở đâu để trả lời một câu hỏi như vậy.

### Tự đánh giá đến ngày 20/12/2026

| Tiêu chí | Mức tự đánh giá | Nhận xét của em |
| --- | :---: | --- |
| **Kiến thức chuyên môn** | Khá | Em có thể lần theo đường đi của một tin qua API Gateway, Lambda, SQS và DynamoDB để tìm bước cần kiểm tra. Với một kiến trúc lạ, em vẫn lúng túng khi phải cân nhắc giữa chỉnh cấu hình và thay dịch vụ, nhất là khi cần tính cả chi phí. |
| **Khả năng tự học và nghiên cứu** | Tốt | Ở [tuần 2](../1-worklog/1.2-week2/), em trao đổi với ChatGPT về chi phí khi dừng máy EC2 rồi đối chiếu với tài liệu AWS. Em học được cách tính riêng chi phí lưu trữ EBS và kiểm tra ổ nào sẽ bị xóa khi chấm dứt máy. |
| **Tính chủ động trong công việc** | Tốt | Trước khi chọn khóa cho bảng dữ liệu, em đã đặt ra tình huống tin đến muộn. Em dùng tình huống này để đặt ra yêu cầu cho Portal. Tin đến muộn phải xuất hiện trong lịch sử nhưng không được thay thế tin mới nhất ở phần xem trước. |
| **Kỷ luật và tuân thủ quy định** | Tốt | Em theo sát các mốc của FCAJ và tổng hợp [nhật ký 12 tuần](../1-worklog/) kèm nguồn tham khảo. Khi rà lại, em phải ước tính một số ngày và đã ghi chú rõ. Lần sau em sẽ ghi ngày vào tên tệp ngay khi lưu minh chứng. |
| **Kỹ năng giao tiếp** | Tốt | Khi chuẩn bị kiểm thử, em gửi cho các bạn mã hội thoại, các thao tác cần làm và kết quả mong đợi. Nhờ có đủ thông tin, các bạn có thể tự chạy lại từng ca mà không cần chờ em hướng dẫn trực tiếp. |
| **Làm việc nhóm** | Tốt | Em cùng Duy thống nhất cách cấp vé kết nối WebSocket qua REST và chuẩn bị dữ liệu thử với Trung Nam. Ở [ca MF-06](../5-workshop/4-testing-demo/1-message-flow/#mf-06-chỉ-gửi-lại-khi-đã-xác-nhận-thất-bại), Nhật Anh thử lại tin gửi lỗi từ Portal. Em đối chiếu Portal, sự kiện WebSocket và bản tổng hợp DynamoDB để xác nhận tin chuyển từ `FAILED` sang `SENT` và giữ nguyên mã. |
| **Năng lực giải quyết vấn đề** | Tốt | Trong [lần thử 40e của HN-19](../5-workshop/#hn-19), hai yêu cầu cùng `requestId` đều trả về `SENT`. Em đọc lại lịch sử WebChat mô phỏng sau mỗi lần gửi để kiểm tra trùng lặp. Cả hai lần đều có ba tin, chỉ một tin đi. Phiên bản hội thoại trả về vẫn là 11. |
| **Đóng góp cho Workshop** | Tốt | Em phụ trách [DynamoDB và hàng đợi](../5-workshop/3-manual-deployment/2-dynamodb-sqs-dlq/), [Lambda và REST API](../5-workshop/3-manual-deployment/3-lambda-rest-api/) cùng [chống trùng, thử lại và phục hồi tin lỗi](../5-workshop/4-testing-demo/3-deduplication-retry-dlq/). Em hướng dẫn người làm lab đối chiếu mã tin trước và sau khi đưa tin từ hàng đợi lỗi về hàng đợi chính. |

### Hai việc em muốn làm tốt hơn

**Đánh giá chi phí trước khi đề xuất thay đổi.** Khi xem [dự toán OmniInbox](../2-proposal/), em khá bất ngờ vì riêng AWS WAF đã chiếm 7,01 USD trong tổng số 8,45 USD mỗi tháng. Em giải thích được vì sao nhóm cần WAF nhưng chưa đủ tự tin để đề xuất đổi gói. Em muốn kiểm tra xem [gói CloudFront Free](../5-workshop/5-cost-optimization/) có đáp ứng cả hai quy tắc WAF đang dùng hay không, rồi so sánh gói này với phương án trả theo mức sử dụng. Em sẽ tính chi phí ở mức lưu lượng hiện tại và khi số yêu cầu tăng gấp đôi.

**Tìm nguyên nhân tin đến chậm.** Trong [lượt đo R1810](../5-workshop/4-testing-demo/4-performance-demo-video/), hai tin chậm nhất trùng thời điểm hàm Lambda xử lý tin khởi động lạnh. Em chưa biết bước này chiếm bao nhiêu trong tổng thời gian chờ. Lần tới, em muốn cho nhiều khách gửi tin cùng lúc, dùng mã của từng tin để đối chiếu thời gian chờ trong SQS, thời gian chạy Lambda và thời điểm Portal nhận tin.
