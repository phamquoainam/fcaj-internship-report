---
title: "Blog 1"
date: 2026-12-16
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Cách Amazon CloudFront giảm tải cho máy chủ gốc khi phân phối GTA VI

**Người đăng** Phạm Hoài Nam · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2348790899219202/)

Giả sử 10.000 người cùng tải một phần của trò chơi trong một giây. Nếu phần đó đã có trong bộ nhớ đệm, CloudFront có thể gửi ngay cho người chơi. Nhưng nếu đây là giây đầu tiên mở tải và chưa nơi nào có bản sao, máy chủ gốc (origin) phải nhận bao nhiêu yêu cầu?

Đó là câu hỏi em quan tâm nhất khi đọc [phân tích của AWS về đợt phát hành Grand Theft Auto VI](https://aws.amazon.com/blogs/networking-and-content-delivery/how-amazon-cloudfront-helped-deliver-grand-theft-auto-vi-to-players/). Với một trò chơi hơn 200 GB, máy chơi game tải dữ liệu theo từng phần nhỏ gọi là *chunk*. Nhiều người có thể cùng cần một chunk vào đúng thời điểm bộ nhớ đệm còn trống.

![Thông báo cho phép tải trước GTA VI và ngày phát hành 19/11/2026 trên màn hình điện thoại]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-preload.png" >}})

*Hình 1. Người chơi có thể tải trước dữ liệu để chuẩn bị cho ngày mở game 19/11/2026. [Mở ảnh gốc]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-preload.png" >}}).*

## Lưu lượng tăng ở đâu và vào lúc nào?

Theo AWS, ngày 10/11/2026, lưu lượng tải game trên CloudFront đạt **3,6 lần** mức đỉnh thông thường trong ngày. Đến đợt mở game, con số này tăng lên **4,1 lần**. Game mở lúc nửa đêm theo giờ địa phương nên các khu vực lần lượt đón những đợt tải lớn.

Tại thời điểm cao nhất, CloudFront ghi nhận **122 Tbps** cho cả nhóm dịch vụ gaming, gồm tải game và video trên Twitch, Amazon IVS. Cùng phút đó, tổng lưu lượng của tất cả khách hàng trên CloudFront vượt 250 Tbps. Vì vậy, nếu dùng 122 Tbps để tính riêng băng thông tải GTA VI thì kết quả sẽ bị sai.

![Biểu đồ lưu lượng tải game ở Tây Ban Nha đạt 9,6 lần mức đỉnh thường ngày lúc 00:30]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-spain.png" >}})

*Hình 2. Tại Tây Ban Nha, đường màu hồng biểu diễn lưu lượng ở các edge location, đạt 9,6 lần mức đỉnh thông thường sau 30 phút mở tải trước. [Mở ảnh gốc]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-spain.png" >}}).*

![Một embedded POP ở São Paulo tăng từ 18% công suất lúc 23:59 lên 89% lúc 00:03]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-sao-paulo.png" >}})

*Hình 3. Tại São Paulo, biểu đồ tính toàn bộ lưu lượng CloudFront qua một điểm đặt trong mạng nhà cung cấp Internet (ISP). Mức sử dụng tăng từ 18% lên 89% công suất trong bốn phút. [Mở ảnh gốc]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-sao-paulo.png" >}}).*

Hai biểu đồ dùng hai thước đo khác nhau. Biểu đồ Tây Ban Nha cho biết nhu cầu tăng bao nhiêu lần so với ngày thường. Biểu đồ São Paulo cho biết một điểm phục vụ còn bao nhiêu công suất dự phòng. Khi lập kế hoạch cho một đợt truy cập đột biến (*flash crowd*), em cần xem cả thời điểm lẫn vị trí phát sinh tải.

## Chênh lệch 1,1 điểm phần trăm có đáng kể không?

CloudFront có các điểm phân phối ở gần người dùng (*edge location*). Tại một số nhà mạng, CloudFront còn đặt máy chủ ngay trong mạng ISP (*embedded POP*). Nếu chunk đã có ở đó, dữ liệu có thể đến người chơi mà không cần đi ra ngoài mạng của ISP.

Trong ngày đầu phát hành, AWS so sánh tỷ lệ yêu cầu được phục vụ từ cache (*cache hit ratio*) của hai loại điểm này. Nhóm em thử quy đổi các tỷ lệ đó về cùng **một triệu yêu cầu** để dễ hình dung.

| Điểm phục vụ | Tỷ lệ cache hit AWS ghi nhận | Số yêu cầu giả định không tìm thấy dữ liệu trong cache |
| --- | ---: | ---: |
| Edge location | 98,4% | 16.000 |
| Embedded POP | 99,5% | 5.000 |

Với cùng lượng yêu cầu, chênh lệch 1,1 điểm phần trăm giúp giảm 11.000 lượt *cache miss*, tương đương khoảng **68,8%** so với 16.000 lượt ban đầu. Một lượt miss ở đây vẫn có thể được phục vụ từ tầng cache tiếp theo.

AWS cũng ghi nhận thời gian trung vị đến byte đầu tiên (TTFB) tại embedded POP thấp hơn khoảng 18% và tỷ lệ lỗi vẫn ở mức thông thường. TTFB cho biết người chơi phải chờ bao lâu để bắt đầu nhận dữ liệu. Để biết tải xong cả game mất bao lâu, còn phải xét tốc độ truyền trong suốt quá trình tải.

## Theo đường đi của một chunk

![Sơ đồ tham chiếu từ máy chơi game qua embedded POP, edge location, regional edge cache và Origin Shield tới các bản sao trên Amazon S3]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-architecture.png" >}})

*Hình 4. Kiến trúc tham chiếu do AWS đề xuất cho một đợt phát hành game lớn. Cấu hình triển khai cụ thể của GTA VI có thể khác. [Mở ảnh gốc]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-architecture.png" >}}).*

### 1. Kiểm tra quyền tải

Người chơi có thể dùng URL có chữ ký (*signed URL*) hoặc cookie có chữ ký (*signed cookie*) để chứng minh quyền tải nội dung. Ở phía nguồn, Origin Access Control (OAC) cho phép CloudFront ký yêu cầu gửi đến Amazon S3. Hai bước này lần lượt kiểm soát ai được tải tệp và dịch vụ nào được đọc tệp từ bucket.

### 2. Tìm dữ liệu ở từng tầng cache

Khi edge location chưa có chunk, CloudFront có thể tìm ở *regional edge cache* dùng chung cho nhiều điểm phân phối. Nếu vẫn chưa có, yêu cầu có thể đi qua **Origin Shield**, một tầng cache tùy chọn đặt trước origin.

Giả sử một triệu yêu cầu có thể cache lần lượt đi qua ba tầng. Tỷ lệ hit tại mỗi tầng được tính trên số yêu cầu thực sự đến tầng đó.

| Tầng cache | Yêu cầu nhận vào | Tỷ lệ hit giả định | Yêu cầu chuyển tiếp |
| --- | ---: | ---: | ---: |
| Edge location | 1.000.000 | 95% | 50.000 |
| Regional edge cache | 50.000 | 80% | 10.000 |
| Origin Shield | 10.000 | 90% | 1.000 |

Trong phép tính này, origin nhận **1.000 yêu cầu**. Nếu bỏ Origin Shield và giữ nguyên hai tỷ lệ đầu, origin nhận 10.000 yêu cầu. Ví dụ chỉ xét cache hit và cache miss, chưa tính việc thử lại, xác thực lại bản đã lưu, bỏ qua tầng cache hoặc gộp yêu cầu đồng thời.

### 3. Gộp yêu cầu khi cache còn trống

Quay lại câu hỏi đầu bài. Khi nhiều người cùng yêu cầu một chunk có thể cache và dùng chung khóa cache (*cache key*), CloudFront có thể chuyển tiếp yêu cầu đầu tiên. Những yêu cầu đến trong lúc chờ dữ liệu sẽ dùng chung kết quả. Cơ chế này gọi là **request collapsing**.

![Ví dụ gộp 10.000 yêu cầu cho cùng một chunk thành 40, rồi 4 và cuối cùng một yêu cầu đến origin]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-request-collapsing.png" >}})

*Hình 5. AWS dùng số liệu minh họa cho trường hợp nhiều máy chơi game cùng yêu cầu một chunk chưa có trong cache. [Mở ảnh gốc]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-request-collapsing.png" >}}).*

Trong hình, 40 edge location chuyển tiếp tổng cộng 40 yêu cầu. Bốn regional edge cache tiếp tục gộp thành bốn yêu cầu gửi đến Origin Shield. Trong điều kiện minh họa, **chỉ một yêu cầu đến origin** để lấy chunk đó.

Nếu đưa mã theo dõi riêng của từng người vào cache key, cùng một tệp có thể được xem là nhiều bản khác nhau. Khi đó khả năng gộp yêu cầu sẽ giảm. Với tệp công khai, em sẽ kiểm tra kỹ tham số nào thực sự làm thay đổi nội dung trước khi đưa vào khóa cache.

### 4. Lấy dữ liệu từ nhiều AWS Region

Trong sơ đồ, S3 Multi-Region Access Points cung cấp một điểm truy cập chung cho các bucket ở nhiều Region. CloudFront Functions có thể chọn origin và Region của Origin Shield theo từng yêu cầu. Khi cần lấy chunk từ nguồn, điểm truy cập sẽ định tuyến đến một bucket khả dụng ở gần nơi gửi yêu cầu.

Nhóm triển khai vẫn cần cấu hình S3 Replication và kiểm tra phiên bản tệp ở từng Region trước khi mở tải. Một đường dẫn chung sẽ ít có ích nếu một bucket còn thiếu bản cập nhật mới nhất.

## Điều em rút ra khi áp dụng vào OmniInbox

Theo [phân tích của RIPE Labs](https://labs.ripe.net/author/emileaben/whos-delivering-gta-6-a-ripe-atlas-measurement-story/), các tên miền tải game của PlayStation và Xbox có thể dẫn đến nhiều CDN qua DNS. Số liệu CloudFront chỉ phản ánh một phần của hệ thống phân phối mà người chơi sử dụng.

Một tệp JavaScript của Agent Portal có thể được nhiều nhân viên tải cùng lúc. Nếu các yêu cầu có cùng khóa cache và đủ điều kiện gộp, CloudFront có thể dùng một lần lấy tệp từ origin để trả lời nhiều người. Trước khi đề xuất thêm Origin Shield, em sẽ đo số yêu cầu lặp thực sự đến S3 cho cùng một phiên bản tệp.

Ở phía backend, em quan tâm đến một trường hợp dễ nhầm với việc gộp yêu cầu. Khi SQS giao lại một tin Telegram, lần xử lý đầu tiên có thể đã kết thúc. Lúc này, việc cần kiểm tra là tin đó đã được lưu hay chưa. Trong [Workshop 5.4.3](../../5-workshop/4-testing-demo/3-deduplication-retry-dlq/), Lambda Normalizer dùng khóa `telegram#chatId#msgId` để nhận diện tin gốc. Hai cuộc trò chuyện có cùng `msgId` vẫn tạo hai khóa khác nhau.

Vì vậy, em dùng hai cách đo riêng. Với tệp tĩnh, em đếm số lần CloudFront phải gọi S3. Với tin nhắn, em đối chiếu số bản ghi trong DynamoDB theo định danh nguồn sau khi xử lý lại.

## Tài liệu tham khảo

- [AWS – Phân phối GTA VI qua Amazon CloudFront, 23/11/2026](https://aws.amazon.com/blogs/networking-and-content-delivery/how-amazon-cloudfront-helped-deliver-grand-theft-auto-vi-to-players/)
- [Wendell và Freedman – Going Viral: Flash Crowds in an Open CDN](https://doi.org/10.1145/2068816.2068867) · [Tóm tắt tại Đại học Princeton](https://collaborate.princeton.edu/en/publications/going-viral-flash-crowds-in-an-open-cdn/)
- [AWS – Cách CloudFront phân phối nội dung](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html)
- [AWS – Amazon CloudFront Origin Shield](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/origin-shield.html)
- [IETF – RFC 9111 về HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html)
- [AWS – Cách xác định cache key](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/understanding-the-cache-key.html)
- [AWS – Cấu hình sao chép dữ liệu cho S3 Multi-Region Access Points](https://docs.aws.amazon.com/AmazonS3/latest/userguide/MultiRegionAccessPointBucketReplication.html)
- [AWS – Phân phối nội dung riêng tư bằng signed URL và signed cookie](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html)
- [RIPE Labs – Đo lường mạng phân phối GTA VI bằng RIPE Atlas](https://labs.ripe.net/author/emileaben/whos-delivering-gta-6-a-ripe-atlas-measurement-story/)
