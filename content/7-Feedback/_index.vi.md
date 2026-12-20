---
title: "Chia sẻ và góp ý"
date: 2026-12-20
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

Có hai bài thực hành trong [AWS Cloud Quest](../1-worklog/1.3-week3/) mà em vẫn nhớ vì chúng khiến em suy nghĩ theo hai hướng khác nhau. Với trang thông tin sóng biển, chỉ cần lưu và phục vụ vài tệp tĩnh là đã đáp ứng được nhu cầu. Sang bài thay thế máy chủ gặp sự cố, em lại phải nghĩ xem ai sẽ phát hiện máy hỏng và người dùng sẽ được chuyển sang máy nào.

Từ những bài tập nhỏ ấy, em hay nghĩ đến các đồ án mình từng làm ở trường. Nếu ngày mai có khách hàng thật sử dụng ứng dụng mỗi ngày, em sẽ phải thay đổi những gì? Đó cũng là lý do em đặc biệt quan tâm đến cách các doanh nghiệp lớn chuyển đổi và vận hành hệ thống trên AWS.

### Từ câu chuyện của doanh nghiệp đến cách em làm đồ án

Ngay trước kỳ thực tập, tại [AWS Cloud and AI Day](../4-eventparticipated/4.1-event1/), em được nghe về quá trình chuyển đổi của Techcombank và cách TCBS đưa AI vào quy trình phát triển phần mềm. Em chú ý đến một chi tiết khá gần với việc làm đồ án nhóm. Khi một người tiếp nhận công việc của người khác, họ có thể tìm lại yêu cầu ban đầu, những quyết định đã thống nhất và phần việc còn dang dở ở đâu?

Em thử áp dụng cách viết đặc tả được giới thiệu trong phần trình bày về Kiro, trước hết ở dự án cá nhân, sau đó trong đồ án ở trường. Em ghi lại yêu cầu và một ví dụ về kết quả mong đợi trước khi viết code. Vài ngày sau quay lại, em vẫn nhớ vì sao mình chọn cách làm ấy. Khi làm chung, các bạn cũng có thể góp ý ngay trên cùng một ví dụ trước khi cả nhóm bắt tay vào triển khai.

### Những điều em học được khi trao đổi với mọi người

Trong 10 buổi lên văn phòng, em có dịp trao đổi với các anh chị mentor và các bạn ở những trường khác về cách tự học AWS và chia việc khi làm dự án. Những lần trao đổi ấy giúp em nhìn lại cách mình sắp xếp thời gian. Khi tự học, em có thể dành cả buổi để thử một dịch vụ vì tò mò. Khi làm chung, em cần biết bạn nào đang chờ kết quả của mình để ưu tiên phần đó trước.

Sau phiên về SQS tại [FCAJ Community Day](../4-eventparticipated/4.2-event2/), em thử giải thích vì sao khách có thể đặt hàng thành công mà vẫn chưa nhận được email xác nhận. Từ đó, khi đọc sơ đồ, em tập dừng ở từng bước để hỏi việc gì đã hoàn tất và việc gì còn đang chờ. Hôm ấy em cũng thích nghe chị Khang kể về những lần nhóm phải sửa thiết kế game thẻ bài trước khi có được kiến trúc cuối cùng.

Đến buổi [Cloud Mastery FPT](../4-eventparticipated/4.3-event3/), em nhớ một câu hỏi rất ngắn. Bốn tác vụ, mỗi tác vụ xử lý tối đa 100 yêu cầu mỗi giây, đang cùng phục vụ 300 yêu cầu mỗi giây. Nếu một tác vụ dừng thì sao? Ba tác vụ còn lại vừa đủ sức xử lý, nhưng hệ thống đã hết công suất dự phòng. Từ đó, khi thấy hai Availability Zone trên một sơ đồ AWS, em muốn biết nếu mất một AZ, AZ còn lại có đủ sức gánh toàn bộ lưu lượng vào giờ cao điểm hay không.

### Mức độ hài lòng và góp ý cho chương trình

Em **rất hài lòng** với kỳ thực tập tại FCAJ. Điều em trân trọng nhất là sau ba tháng, em đã có cách tự học để tiếp tục theo đuổi mảng hạ tầng đám mây. Từ một vấn đề gặp trong đồ án, em biết tìm tài liệu, dựng một bài thử nhỏ rồi viết lại điều mình hiểu. Có những chỗ em tưởng đã nắm khá chắc, đến khi viết [bài đầu tiên để chia sẻ với cộng đồng](../3-blogsposted/3.1-blog1/) mới thấy mình cần đọc kỹ hơn.

Nếu có thể bổ sung một hoạt động cho khóa sau, em mong có **một buổi cùng mentor phân tích kiến trúc trước và sau khi một doanh nghiệp chuyển sang AWS**. Chỉ cần một tình huống đã ẩn thông tin nội bộ, nêu rõ vấn đề của hệ thống cũ, lượng truy cập và giới hạn ngân sách. Em muốn các nhóm được thử đề xuất phương án trước, sau đó nghe anh chị giải thích doanh nghiệp đã chọn gì, vì sao và kết quả sau khi vận hành có đúng như dự kiến hay không.

Em cũng có ba góp ý nhỏ từ quá trình tự học và chuẩn bị báo cáo.

- **Ghép bài học với bài thực hành.** Mỗi chủ đề nên có một bài đọc, một bài lab đã ghi ngày cập nhật và một câu hỏi để người học tự kiểm tra.
- **Tập hợp các mốc quan trọng vào một lịch chung.** Khi lịch lập nhóm, nộp Proposal, hoàn thành Workshop hay nộp báo cáo thay đổi, các nhóm sẽ dễ sắp xếp lại công việc.
- **Minh họa yêu cầu báo cáo ngay từ đầu.** Một ngày Worklog có trích dẫn, một minh chứng sự kiện hợp lệ và hướng dẫn phần nào làm chung, phần nào làm riêng sẽ giúp sinh viên biết cần lưu lại những gì.

### Em có giới thiệu FCAJ cho bạn bè không?

**Có.** Em sẽ giới thiệu FCAJ cho những bạn đã làm đồ án và muốn hiểu sâu hơn về hạ tầng phía sau ứng dụng của mình. Em nghĩ một cách bắt đầu rất hay là mang theo sơ đồ của chính đồ án cũ. Sau ba tháng, hãy mở lại sơ đồ ấy và thử giải thích phần nào mình sẽ giữ, phần nào mình muốn thay đổi và dựa vào đâu để biết phương án mới tốt hơn.

Em cảm ơn các anh chị trong ban tổ chức, các anh chị mentor và những người bạn đã cùng em học tập trong suốt kỳ thực tập.
