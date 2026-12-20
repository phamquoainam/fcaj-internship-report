---
title: "Các bài blog đã đăng"
date: 2026-12-16
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Bốn bài viết này do nhóm OmniInbox chia sẻ trên AWS Study Group VN. Trong bài đầu, em tìm hiểu cách CloudFront xử lý hàng nghìn yêu cầu cùng tải một phần của trò chơi. Khi đối chiếu với backend OmniInbox, em thấy một câu hỏi tương tự xuất hiện ở hàng đợi SQS. Nếu hệ thống nhận hai lần cùng một tin nhắn, làm sao để nhân viên chỉ thấy một tin trong hộp thư?

Hai bài tiếp theo của Khánh Duy và Trường Vĩ giúp em kiểm tra hai vấn đề khác khi triển khai hệ thống. API có trả đúng dữ liệu mà giao diện cần không? Khoản chi nào đáng tối ưu trước? Bài thứ tư của Trung Nam đưa em trở lại bài toán gửi trùng, lần này với email báo cáo định kỳ. Cuối mỗi bài, em liên hệ ví dụ với cấu hình hoặc kết quả kiểm thử trong Workshop.

### [Blog 1 – CloudFront giảm tải cho máy chủ gốc như thế nào khi phát hành GTA VI?](3.1-blog1/)

Khi nhiều người cùng tải một trò chơi dung lượng lớn, mỗi lượt tải có cần truy xuất máy chủ gốc? Bài viết giải thích cách CloudFront tái sử dụng dữ liệu qua nhiều tầng bộ nhớ đệm và gộp các yêu cầu trùng nhau.

**Người đăng** Phạm Hoài Nam · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2348790899219202/)

### [Blog 2 – Vì sao API trả về HTML dù giao diện vẫn hoạt động?](3.2-blog2/)

Một yêu cầu tìm sản phẩm có thể nhận mã 200 kèm trang giao diện, dù API đã trả lỗi 404. Bài viết chỉ ra cách lần theo phản hồi khi Amazon S3 và API Gateway dùng chung một tên miền qua CloudFront.

**Người đăng** Khánh Duy · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2364832274281731/)

### [Blog 3 – Tối ưu chi phí backend serverless với 3 triệu yêu cầu mỗi tháng](3.3-blog3/)

Với cùng số lượt gọi, hai cấu hình cho ra dự toán 62,26 USD và 12,73 USD mỗi tháng. Tác giả phân tích bốn khoản giảm nhiều nhất và lý do chi phí DynamoDB lại tăng nhẹ.

**Người đăng** Nguyễn Đoàn Trường Vĩ · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2360273931404232/)

### [Blog 4 – Chuyển tác vụ định kỳ từ crontab trên EC2 sang EventBridge Scheduler và AWS Lambda](3.4-blog4/)

Một báo cáo cần gửi lúc 8 giờ sáng lại xuất hiện ba lần trong hộp thư. Bài viết phân tích cách tách lịch khỏi máy EC2 và cách nhận diện một lần gửi lại khi Lambda hết thời gian chạy.

**Người đăng** Dương Trung Nam · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2376039456494346/)
