---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Cloud Mastery FPT – Vận hành hệ thống trên AWS

| Thông tin | Chi tiết |
| --- | --- |
| Thời gian | Thứ Bảy, 12/12/2026, từ 09:00 đến 12:00 |
| Địa điểm | Văn phòng AWS, TP.HCM |
| Hình thức | Trực tiếp |
| Vai trò | Người tham dự |

![Em check-in tại phòng tổ chức Cloud Mastery FPT](/images/4-EventParticipated/4.3-Event3/check-in.jpg)

*Em tại buổi Cloud Mastery FPT ngày 12/12/2026.*

### Mục đích của sự kiện

Buổi chia sẻ xoay quanh công việc vận hành hệ thống trên AWS. Lúc này em vừa trải qua một tuần tích hợp backend nên đặc biệt quan tâm đến hai việc. Làm sao đưa một phiên bản mới lên mà ít ảnh hưởng đến người dùng nhất? Nếu một thành phần gặp sự cố, dựa vào đâu để biết phần còn lại vẫn phục vụ được khách hàng?

### Chương trình và diễn giả

| Phiên | Nội dung |
| --- | --- |
| 1 | CloudOps và các cách triển khai phiên bản mới an toàn |
| 2 | Beyond Traditional CloudOps on AWS – Build, Break, Heal |
| 3 | VPC Peering & Transit Gateway – Connecting the Sky, do **Nguyen Van Duy Khiem** (STYL Solutions) và **Le Tan Luc** (LPC Corporation) trình bày |
| 4 | **Sập hay Sống?** – Minigame về tính sẵn sàng cao trên AWS do anh **Đỗ Hoàng Hiếu** dẫn dắt |

### Nội dung nổi bật

#### Phiên 1 · Đã triển khai thì có cần mở tính năng ngay?

Trước đây em thường gộp việc đưa code lên môi trường chạy thật và việc cho người dùng sử dụng tính năng mới thành một bước. Phần phân biệt *deploy* và *release* giúp em thấy hai việc này có thể diễn ra ở hai thời điểm khác nhau. Với **feature flag**, nhóm có thể triển khai code trước, mở cho một nhóm nhỏ dùng thử rồi mới quyết định có mở rộng hay không.

![Slide so sánh ba cách triển khai Rolling, Blue/Green và Canary](/images/4-EventParticipated/4.3-Event3/deployment.jpg)

*Ba cách triển khai được trình bày trong phiên CloudOps.*

- **Rolling** thay lần lượt từng nhóm máy hoặc tác vụ. Trong thời gian chuyển đổi, hai phiên bản có thể cùng hoạt động nên cần kiểm tra khả năng tương thích.
- **Blue/Green** chuẩn bị sẵn môi trường mới bên cạnh môi trường đang chạy. Nhóm có thể kiểm tra trước khi chuyển lưu lượng và giữ môi trường cũ để chuyển về khi cần.
- **Canary** đưa một phần nhỏ lưu lượng sang phiên bản mới. Em chú ý đến ví dụ tăng từ 10% lên 40% rồi mới đến 100%. Điều em muốn xác định trước mỗi lần tăng là tỷ lệ lỗi hoặc độ trễ ở mức nào thì phải dừng.

#### Phiên 2 · Build, Break, Heal

![Slide chương trình Build, Break, Heal và phần tổng quan](/images/4-EventParticipated/4.3-Event3/build-break-heal.jpg)

*Ba bước em ghi lại từ phiên Beyond Traditional CloudOps on AWS.*

Với **Build**, em thích ý tưởng tạo một môi trường riêng cho từng thay đổi rồi dọn đi sau khi kiểm thử. Trong đồ án nhóm, nếu hai bạn cùng thử hai phiên bản API trên một môi trường chung, chỉ riêng việc xác định mình đang gọi phiên bản nào cũng có thể mất thời gian.

Đến **Break**, điều em thấy hay là phải dự đoán trước hệ thống sẽ phản ứng ra sao. Chẳng hạn, khi dừng một tác vụ đang chạy, nhóm kỳ vọng những tác vụ còn lại vẫn xử lý được lượng yêu cầu hiện tại. Trước khi thử trong môi trường kiểm thử, cần biết mức tải bình thường, chỉ số nào cần theo dõi và khi nào phải dừng thử nghiệm.

Ở bước **Heal**, em ghi lại bốn việc *phát hiện, quyết định, hành động và xác minh*. Bước cuối dễ bị bỏ quên nhất. Một tiến trình đã khởi động lại thành công nhưng hàng đợi vẫn tiếp tục dài ra thì vấn đề của người dùng vẫn còn đó.

#### Phiên 3 · Kết nối mạng riêng giữa các VPC

![Hai diễn giả giới thiệu VPC Peering và Transit Gateway](/images/4-EventParticipated/4.3-Event3/network.jpg)

*Phiên Connecting the Sky với ví dụ kết nối ứng dụng di động và dịch vụ thanh toán.*

Ví dụ trên slide đặt ứng dụng di động và dịch vụ thanh toán trong hai VPC thuộc hai tài khoản AWS. Với **VPC Peering**, hai bên có thể liên lạc qua địa chỉ IP riêng. Khi đọc sơ đồ, em cần kiểm tra dải địa chỉ có chồng lấn không, đường đi và đường về trong bảng định tuyến, cùng các quy tắc cho phép kết nối.

Phần em nhớ nhất là nếu A đã kết nối với B, B đã kết nối với C, thì A vẫn chưa thể đi qua B để đến C bằng hai kết nối peering đó. Khi nhiều VPC cần liên lạc, **Transit Gateway** cho phép quản lý các tuyến qua một điểm trung tâm. Từ đó, em có thể tách nhóm mạng nào được phép liên lạc với nhau bằng các bảng định tuyến phù hợp.

#### Phiên 4 · Sập hay Sống?

![Anh Đỗ Hoàng Hiếu đặt câu hỏi về khả năng chịu lỗi khi mất một Availability Zone](/images/4-EventParticipated/4.3-Event3/availability.jpg)

*Đề bài của phiên cuối là dự đoán hệ thống có tiếp tục hoạt động khi mất một vùng sẵn sàng (AZ) hay không.*

Trước đây khi nhìn thấy hai AZ trên sơ đồ, em thường chú ý xem dịch vụ nào đã có dự phòng. Sau phiên này, em muốn biết thêm mỗi AZ đang gánh bao nhiêu tải. Nếu tổng lưu lượng là 300 yêu cầu mỗi giây và hai AZ đang chia đều, khi mất một AZ thì bên còn lại phải xử lý đủ 300 yêu cầu mỗi giây trong lúc hệ thống phục hồi.

### Những gì em học được

Em thấy canary và kiểm thử khả năng phục hồi có một điểm chung. Trước khi thay đổi bất cứ thứ gì, mình phải biết thế nào là hệ thống đang chạy ổn. Nếu chỉ nhìn thấy các máy vẫn hoạt động mà không biết khách hàng đang chờ bao lâu hoặc có bao nhiêu yêu cầu bị lỗi, em rất khó quyết định nên tiếp tục hay quay lại phiên bản cũ.

### Ứng dụng vào công việc

Với các bài lab dùng SQS và Lambda, em có thể áp dụng ngay bước xác minh sau khi khắc phục lỗi. Ngoài việc xem Lambda còn báo lỗi hay không, em cần theo dõi tuổi của tin cũ nhất trong hàng đợi và đối chiếu xem tin đó đã được lưu chưa. Nếu chỉ nhìn số lần chạy thành công, em có thể bỏ sót những tin đang chờ xử lý lại.

### Tài liệu tham khảo

- [AWS · Deployment strategies](https://docs.aws.amazon.com/whitepapers/latest/overview-deployment-options/deployment-strategies.html)
- [AWS AppConfig · Feature flags](https://docs.aws.amazon.com/appconfig/latest/userguide/appconfig-creating-configuration-and-profile-feature-flags.html)
- [AWS Fault Injection Service · Stop conditions](https://docs.aws.amazon.com/fis/latest/userguide/stop-conditions.html)
- [Amazon VPC · Peering](https://docs.aws.amazon.com/vpc/latest/peering/invalid-peering-configurations.html)
- [AWS Transit Gateway · Routing](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html)
- [Amazon Builders’ Library · Static stability using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)

### Trải nghiệm tại sự kiện

![Câu hỏi minigame về bốn tác vụ cùng xử lý 300 yêu cầu mỗi giây](/images/4-EventParticipated/4.3-Event3/game.jpg)

*Một câu hỏi trong minigame về dịch vụ thanh toán có bốn tác vụ, mỗi tác vụ xử lý tối đa 100 yêu cầu mỗi giây.*

Em nhớ nhất câu hỏi trên màn hình này. Khi cả bốn tác vụ cùng chạy và chia đều tải, mỗi tác vụ xử lý 75 yêu cầu mỗi giây. Nếu một tác vụ dừng, ba tác vụ còn lại vừa đủ gánh 300 yêu cầu. Hệ thống vẫn chạy, nhưng chỉ cần lượng truy cập tăng thêm một chút thì đã quá tải.

![Bảng xếp hạng cuối minigame với TRUNGNAM ở vị trí thứ năm](/images/4-EventParticipated/4.3-Event3/top5.jpg)

*Trung Nam đứng thứ 5 với 18/19 câu đúng.*

Phần em tiếc nhất cũng là phần vui nhất hôm đó. Em quét mã QR mãi mà không vào được minigame nên đành theo dõi các câu hỏi trên màn hình. Bạn em là Trung Nam thì quét được, chơi đến cuối và còn lọt vào **top 5** để nhận giải. Thấy tên bạn mình trên bảng xếp hạng, em vừa mừng cho Nam vừa tiếc vì không được thi cùng.
