---
title: "Blog 4"
date: 2026-12-19
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

# Chuyển tác vụ định kỳ từ crontab trên EC2 sang EventBridge Scheduler và AWS Lambda

**Người đăng** Dương Trung Nam · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2376039456494346/)

Một cửa hàng muốn nhận báo cáo doanh thu lúc **8 giờ sáng mỗi ngày**. Hôm qua quản lý nhận một email. Sáng nay, sau khi Auto Scaling tăng số máy chủ để phục vụ đợt khuyến mãi, quản lý nhận ba email giống nhau. Số liệu trong cả ba bản đều đúng. Vậy lỗi nằm ở đâu?

## Khi mỗi máy chủ giữ một bản lịch

Giả sử các máy EC2 dùng cùng ảnh máy và đều có dòng sau trong crontab. Máy chủ dùng giờ Việt Nam, không có cơ chế chạy bù hay khóa dùng chung.

```bash
0 8 * * * /opt/reports/send-daily-report
```

| Tình trạng lúc 8 giờ | Số lần chạy dự kiến | Hệ quả nếu mỗi lần chạy gửi một email |
| --- | ---: | --- |
| Một máy đang hoạt động | 1 | Quản lý nhận một bản. |
| Máy duy nhất khởi động lại đến 8 giờ 05 | 0 | Báo cáo bị bỏ lỡ. |
| Ba máy cùng hoạt động | 3 | Cả ba đều gửi báo cáo. |

Mỗi máy đều làm đúng theo lịch cục bộ. Vấn đề nằm ở chỗ số lần gửi phụ thuộc vào số máy đang chạy, trong khi cửa hàng chỉ cần một báo cáo cho mỗi ngày kinh doanh.

## Đặt lịch theo giờ của cửa hàng

Trong phương án của Trung Nam, **Amazon EventBridge Scheduler** giữ lịch chung và gọi **AWS Lambda** để tổng hợp dữ liệu. Khi chuyển sang lịch mới, cần tắt dòng cron cũ trên các máy và trong cấu hình khởi tạo máy mới. Nếu bỏ sót bước này, cả hai cơ chế vẫn có thể chạy cùng lúc.

![Scheduler gọi Lambda qua IAM role. Lỗi gọi đích được chuyển sang SQS DLQ. CloudWatch theo dõi lỗi và gửi cảnh báo qua SNS.]({{< asset "images/3-BlogsPosted/so-do-eventbridge-lambda.png" >}})

*Hình 1. [Sơ đồ của Dương Trung Nam](https://trungnam05.github.io/fcaj-workshop-report/vi/3-blogsposted/3.4-blog4/). Nhánh SNS gửi cảnh báo vận hành. Lambda xử lý báo cáo ở nhánh phía trên. [Mở ảnh gốc]({{< asset "images/3-BlogsPosted/so-do-eventbridge-lambda.png" >}}).*

| Thiết lập | Giá trị trong ví dụ | Lý do |
| --- | --- | --- |
| Schedule expression | `cron(0 8 * * ? *)` | Chạy mỗi ngày lúc 8 giờ theo cú pháp của Scheduler. |
| Time zone | `Asia/Ho_Chi_Minh` | Dùng ngày kinh doanh của cửa hàng, kể cả khi tài nguyên ở Singapore như trong hình. |
| Flexible time window | `OFF` | Không chủ động giãn thời điểm gọi sang một khoảng rộng hơn. |
| Target | Lambda tổng hợp báo cáo | Vai trò thực thi của Scheduler chỉ cần quyền gọi hàm đích cho bước này. |

Đây là giờ **bắt đầu xử lý**. Nếu quản lý cần có báo cáo trong hộp thư trước 8 giờ, nhóm cần đo thêm thời gian tổng hợp và chuyển email để chọn giờ bắt đầu sớm hơn.

## Một lịch vẫn có thể tạo hai email

Giả sử Lambda gọi dịch vụ email và dịch vụ đã nhận yêu cầu. Trước khi lưu kết quả, Lambda hết thời gian chạy. Lần chạy tiếp theo chỉ thấy báo cáo chưa được đánh dấu hoàn thành. Nếu gửi lại ngay, người nhận có thể nhận thêm một bản.

Em sẽ phân biệt hai nơi có thể xảy ra lỗi theo [cách Scheduler gọi Lambda bất đồng bộ](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html).

| Dấu hiệu | Nơi kiểm tra | Cách xử lý |
| --- | --- | --- |
| Scheduler không chuyển được sự kiện cho Lambda | Quyền gọi hàm, chính sách thử lại và DLQ của Scheduler | Sau khi hết lượt thử, kiểm tra sự kiện trong hàng đợi SQS nếu đã cấu hình DLQ. |
| Lambda đã nhận sự kiện nhưng hàm bị timeout | Log của Lambda và cấu hình xử lý lỗi bất đồng bộ | Kiểm tra trạng thái gửi ở dịch vụ email trước khi chạy lại. |

DLQ của Scheduler chỉ phản ánh lỗi chuyển sự kiện đến đích. Hàng đợi trống chưa đủ để kết luận quản lý đã nhận báo cáo.

## Chọn khóa để nhận diện đúng lần gửi

Ví dụ dưới đây dùng [thời điểm đã lên lịch](https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule-context-attributes.html) trong dữ liệu đầu vào của Lambda.

```json
{
  "store": "shop-01",
  "report": "daily-sales",
  "recipient": "manager-01",
  "scheduledTime": "<aws.scheduler.scheduled-time>"
}
```

Giả sử lịch chạy lúc 8 giờ ngày 19/12/2026 và báo cáo tổng hợp doanh thu **ngày hôm trước**. Sau khi đổi thời điểm đã lên lịch sang giờ Việt Nam, hàm tạo khóa `shop-01#daily-sales#2026-12-18#manager-01`.

- **Chạy lại sau nửa đêm.** Hàm vẫn lấy kỳ báo cáo từ lịch ban đầu nên khóa không đổi.
- **Gửi cho quản lý thứ hai.** Thay mã người nhận để hai email hợp lệ không bị gộp.
- **Chưa rõ lần gửi đầu thành công hay chưa.** Nếu nhà cung cấp hỗ trợ khóa chống trùng, dùng lại khóa trong thời hạn họ lưu kết quả. Nếu không, lưu trạng thái chờ đối chiếu và kiểm tra lịch sử gửi trước khi quyết định gửi lại.

## Điều em rút ra khi áp dụng vào OmniInbox

Trong [ca HN-19, lần thử 40e](../../5-workshop/#hn-19), em dùng lại cùng `requestId` cho một phản hồi WebChat. Cả hai lần đều trả `SENT`. Em phải đọc lại lịch sử để xác nhận vẫn chỉ có **ba tin, trong đó có một tin đi**. Phiên bản hội thoại giữ ở 11 sau lần gửi lại.

Với báo cáo hằng ngày, em cũng sẽ đối chiếu kết quả ở phía nhận. Trong môi trường thử, em sẽ cho hàm dừng sau khi dịch vụ email nhận yêu cầu, chạy lại cùng kỳ báo cáo rồi kiểm tra số thư thực nhận. Sau đó em sẽ đổi người nhận để chắc chắn khóa không chặn nhầm một lần gửi hợp lệ. Đây là cách kiểm thử em đề xuất từ bài của Trung Nam. Ca 40e chỉ kiểm chứng luồng WebChat của OmniInbox.

## Tài liệu tham khảo

- [Dương Trung Nam – Bài viết và sơ đồ gốc](https://trungnam05.github.io/fcaj-workshop-report/vi/3-blogsposted/3.4-blog4/)
- [AWS – Các loại lịch và múi giờ trong EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)
- [AWS – Cấu hình hàng đợi DLQ cho Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/configuring-schedule-dlq.html)
- [AWS – Cách Lambda xử lý lỗi và thử lại khi gọi bất đồng bộ](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html)
