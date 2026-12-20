---
title: "Chia sẻ và góp ý"
date: 2026-12-20
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

Sau ba tháng ở FCAJ, em hiểu rõ hơn vì sao mình muốn theo đuổi lĩnh vực hạ tầng đám mây. Trước đây, khi làm đồ án ở trường, em thường dành phần lớn thời gian để hoàn thiện các chức năng. Bây giờ, mỗi khi mở lại một đồ án cũ, em còn nghĩ đến việc giữ cho ứng dụng hoạt động ổn định nếu có khách hàng sử dụng hằng ngày.

Em bắt đầu nghĩ đến điều đó từ những bài thực hành nhỏ trong [AWS Cloud Quest](../1-worklog/1.3-week3/). Với trang thông tin sóng biển, em chỉ cần tìm cách lưu và phục vụ vài tệp tĩnh. Sang bài thay thế máy chủ gặp sự cố, em phải tính đến cách phát hiện lỗi và chuyển người dùng sang một máy khác. Em tò mò muốn biết các doanh nghiệp lớn giải quyết những việc ấy ra sao khi chuyển một hệ thống đang phục vụ khách hàng lên AWS.

### Từ câu chuyện của doanh nghiệp đến cách em làm đồ án

Ngay trước kỳ thực tập, tại [AWS Cloud and AI Day](../4-eventparticipated/4.1-event1/), em được nghe về quá trình chuyển đổi của Techcombank và cách TCBS đưa AI vào quy trình phát triển phần mềm. Em nhớ nhất ý tưởng dùng một không gian làm việc chung để người tiếp nhận có thể tìm lại yêu cầu, các quyết định thiết kế và phần việc còn dang dở.

Em thử đặt mình vào vị trí người tiếp nhận một cửa hàng trực tuyến đang chuyển lên AWS. Ngoài sơ đồ kiến trúc, em cần biết phần nào có thể chuyển trước mà khách vẫn đặt hàng được. Em cũng cần biết cách nhận ra khi khách gặp trục trặc và lúc nào nên quay lại hệ thống cũ. Chỉ riêng việc có thể phải vận hành song song hai hệ thống trong một thời gian đã khiến em hiểu vì sao kế hoạch chuyển đổi và dự toán chi phí cần đi cùng nhau.

Điều em áp dụng được ngay là cách viết đặc tả được giới thiệu trong phần trình bày về Kiro. Em thử trước ở dự án cá nhân, sau đó trong đồ án ở trường. Trước khi viết code, em ghi lại yêu cầu và một ví dụ về kết quả mong đợi. Vài ngày sau quay lại, em vẫn nhớ vì sao mình chọn cách làm ấy. Khi làm chung, các bạn cũng có thể góp ý trên cùng một ví dụ ngay từ đầu.

### Những điều em học được khi trao đổi với mọi người

Trong 10 buổi lên văn phòng, em có dịp trao đổi với các anh chị mentor và các bạn ở những trường khác về cách học AWS và chia việc trong nhóm. Khi tự học, em thường dành nhiều thời gian tìm hiểu cách làm đầu tiên mình thấy hợp lý. Nghe thêm cách các bạn tiếp cận cùng một vấn đề, em tập giải thích vì sao mình chọn phương án đó và trong hoàn cảnh nào em sẽ chọn cách khác.

Sau phiên về SQS tại [FCAJ Community Day](../4-eventparticipated/4.2-event2/), em tập dừng ở mỗi bước trên sơ đồ để xem việc gì đã xong, việc gì còn đang chờ. Em cũng thích nghe chị Khang kể vì sao nhóm phải sửa thiết kế game thẻ bài. Chỉ nhìn sơ đồ cuối cùng thì em khó hình dung được những lần cả nhóm phải cân nhắc lại.

Ở [Cloud Mastery FPT](../4-eventparticipated/4.3-event3/), em nhớ bài toán chia 300 yêu cầu mỗi giây cho bốn tác vụ, mỗi tác vụ xử lý tối đa 100 yêu cầu mỗi giây. Khi một tác vụ dừng, ba tác vụ còn lại vừa đủ sức xử lý nhưng hệ thống đã hết công suất dự phòng. Từ đó, khi thấy hai vùng sẵn sàng (Availability Zone) trên sơ đồ AWS, em muốn biết một vùng có đủ sức gánh toàn bộ lưu lượng vào giờ cao điểm nếu vùng kia gặp sự cố hay không.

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
