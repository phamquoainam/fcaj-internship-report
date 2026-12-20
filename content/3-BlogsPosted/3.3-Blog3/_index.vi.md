---
title: "Blog 3"
date: 2026-12-16
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Backend serverless xử lý 3 triệu yêu cầu mỗi tháng – Từ 62,26 xuống 12,73 USD

**Người đăng** Nguyễn Đoàn Trường Vĩ · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2360273931404232/)

Nếu mỗi lần khách xem một sản phẩm, Lambda lại đọc khóa API thanh toán một lần thì cuối tháng cửa hàng phải trả bao nhiêu cho thao tác đó? Với 3 triệu lượt gọi, riêng phí đọc khóa trong ví dụ của nhóm đã là **15 USD**. Con số này còn cao hơn cả chi phí chạy Lambda trong cấu hình ban đầu.

Nhóm em dùng AWS Pricing Calculator để so sánh hai cấu hình cho một website bán hàng. Sau khi thay đổi cách ghi log, đọc khóa API, cấu hình Lambda và chọn loại API Gateway, tổng dự toán giảm **49,53 USD/tháng**, tương đương **79,55%**. Đây là mức tiết kiệm ước tính, chưa được đối chiếu với hóa đơn thực tế.

## Hai cấu hình được so sánh như thế nào?

Website nhận khoảng 3 triệu yêu cầu mỗi tháng, tập trung vào buổi trưa và buổi tối. Từ 0 giờ đến 6 giờ, lượng truy cập thấp. Nhóm chọn Region Singapore (`ap-southeast-1`) và tính theo giá ngoài Free Tier.

Để dễ so sánh, nhóm giữ thời gian chạy Lambda ở mức **250 ms mỗi lượt** và dung lượng DynamoDB ở mức **5 GB** cho cả hai cấu hình. Đây là giả định khi lập dự toán. Thời gian chạy thực tế cần được đo lại sau khi đổi bộ nhớ và kiến trúc bộ xử lý.

| Hạng mục | Trước (USD/tháng) | Sau (USD/tháng) | Chênh lệch (USD) |
| --- | ---: | ---: | ---: |
| Amazon CloudWatch Logs | 17,61 | 2,11 | −15,50 |
| Lưu và đọc khóa API | 15,40 | 0,00 | −15,40 |
| AWS Lambda | 13,10 | 3,10 | −10,00 |
| Amazon API Gateway | 12,75 | 3,75 | −9,00 |
| Amazon DynamoDB | 3,40 | 3,77 | +0,37 |
| **Tổng dự toán** | **62,26** | **12,73** | **−49,53** |

![AWS Pricing Calculator trước khi tối ưu, dự toán 62,26 USD mỗi tháng]({{< asset "images/3-BlogsPosted/serverless-before.png" >}})

*Hình 1. Cấu hình ban đầu, ước tính 747,12 USD cho 12 tháng. [Mở ảnh gốc]({{< asset "images/3-BlogsPosted/serverless-before.png" >}}).*

![AWS Pricing Calculator sau khi tối ưu, dự toán 12,73 USD mỗi tháng]({{< asset "images/3-BlogsPosted/serverless-after.png" >}})

*Hình 2. Cấu hình sau khi điều chỉnh, ước tính 152,76 USD cho 12 tháng. [Mở ảnh gốc]({{< asset "images/3-BlogsPosted/serverless-after.png" >}}).*

## Bốn thay đổi giúp giảm chi phí

### 1. CloudWatch Logs – Giảm từ 25 GB xuống 3 GB log mỗi tháng

Khi kiểm tra lỗi, việc ghi lại toàn bộ thông tin sản phẩm cho mỗi yêu cầu có vẻ tiện. Nhưng với 3 triệu lượt gọi, phần dữ liệu lặp lại đó khiến CloudWatch Logs trở thành khoản tốn nhất trong bảng đầu tiên.

Trong cấu hình thứ hai, nhóm chỉ giữ những thông tin cần để tra lỗi như mã yêu cầu, mã trạng thái, thời gian xử lý và các sự kiện quan trọng. Với lượng log giả định còn 3 GB, chi phí giảm **15,50 USD/tháng**.

Nhóm cũng đề xuất đặt thời gian lưu log từ 7 đến 14 ngày cho môi trường thử nghiệm. Hai dự toán chỉ tính xấp xỉ một tháng lưu trữ nên phần lớn khoản tiết kiệm trên đến từ việc giảm lượng log ghi vào CloudWatch.

### 2. Khóa API thanh toán – Kiểm tra số lần đọc khóa

Ở cấu hình đầu, nhóm giả sử Lambda gọi AWS Secrets Manager trong mọi yêu cầu. Một khóa có phí lưu trữ 0,40 USD/tháng. Phí gọi API là **3.000.000 ÷ 10.000 × 0,05 = 15 USD**. Như vậy, phần lớn chi phí nằm ở số lần đọc.

Với khóa ít thay đổi, nhóm chọn tham số Standard kiểu `SecureString` trong AWS Systems Manager Parameter Store. Lambda có thể lưu tạm giá trị bên ngoài hàm xử lý để dùng lại khi môi trường thực thi còn hoạt động. Cần đặt thời hạn làm mới để tránh dùng khóa cũ sau khi thay đổi.

Mức **0,00 USD** trong bảng áp dụng cho Parameter Store ở mức thông lượng tiêu chuẩn. Hai ảnh chưa tính riêng các lượt giải mã bằng AWS KMS. Nếu cần tự động xoay vòng thông tin đăng nhập, nhóm sẽ cân nhắc giữ Secrets Manager và áp dụng bộ nhớ đệm.

### 3. Lambda – Giảm bộ nhớ và thử arm64

Nhóm đổi từ **1.024 MB trên x86_64** sang **256 MB trên arm64**. Với cùng 250 ms mỗi lượt, dự toán giảm từ 13,10 xuống 3,10 USD/tháng.

Trước khi áp dụng, nhóm cần kiểm tra các thư viện có hỗ trợ arm64 hay không, sau đó chạy cùng một tập yêu cầu ở nhiều mức bộ nhớ. Nếu hàm chạy lâu hơn khi giảm RAM, khoản tiết kiệm thực tế sẽ thay đổi. Có thể dùng AWS Lambda Power Tuning để so sánh chi phí và thời gian chạy.

### 4. API Gateway – Chọn HTTP API cho luồng xử lý đơn giản

Trong ví dụ này, API chỉ cần xác thực JWT và chuyển yêu cầu đến Lambda. Với 3 triệu lượt gọi, chuyển từ REST API sang HTTP API giúp giảm **9 USD/tháng**. Nếu cần quản lý API key theo đối tác hoặc gắn AWS WAF trực tiếp vào API Gateway, nhóm sẽ giữ REST API.

## Vì sao nhóm chấp nhận trả thêm 0,37 USD cho DynamoDB?

Cấu hình Provisioned ban đầu cấp 1 RCU và 2 WCU cho đọc và ghi, tăng lên 5 RCU và 10 WCU trong 120 giờ cao điểm mỗi tháng. Với On-Demand, nhóm tính theo 3 triệu lượt đọc và 3 triệu lượt ghi mỗi tháng.

Hai cấu hình có khả năng phục vụ tải khác nhau. Nếu giờ cao điểm thay đổi theo các đợt khuyến mãi, On-Demand giúp nhóm bớt phải điều chỉnh công suất theo lịch. Với lượng truy cập đều và dễ dự đoán, nhóm sẽ so sánh lại với Provisioned kết hợp Auto Scaling.

Với dữ liệu tạm như giỏ hàng bỏ quên, nhóm có thể dùng DynamoDB TTL để dọn các bản ghi hết hạn. Việc xóa có thể mất vài ngày nên ứng dụng vẫn phải tự kiểm tra thời hạn của các dữ liệu như mã OTP.

## Điều em rút ra

Trong ví dụ website bán hàng tại Singapore, giảm lượng log và số lượt đọc khóa API giúp dự toán giảm tổng cộng **30,90 USD/tháng**. Khi áp dụng cách phân tích này vào OmniInbox, em bắt đầu bằng việc xếp các khoản chi theo giá trị.

Theo [dự toán tại Sydney](../../2-proposal/), với 6.000 tin nhắn mỗi tháng, Lambda chỉ chiếm **0,01 USD** trong tổng **8,45 USD**. Ngay cả khi chi phí Lambda giảm một nửa, mức tiết kiệm theo bảng giá đã làm tròn cũng chỉ khoảng nửa cent mỗi tháng. Trong khi đó, WAF và CloudFront cộng lại là **7,18 USD**, gần 85% tổng dự toán.

Vì vậy, em sẽ kiểm tra hạn mức và các quy tắc WAF được hỗ trợ trước khi đề xuất đổi gói CloudFront. Mức **1,27 USD/tháng** trong [Workshop 5.5](../../5-workshop/5-cost-optimization/) là dự toán nếu chuyển gói thành công. Nhóm chưa ghi nhận mức này trên hóa đơn thực tế.

## Tài liệu tham khảo

- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS Well-Architected – Ghi và lưu trữ log](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/logging-ingestion-and-storage.html)
- [AWS Well-Architected – Tối ưu chi phí và hiệu năng Lambda](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/cost-and-performance-optimization.html)
- [Amazon API Gateway – So sánh REST API và HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
- [Giá AWS Secrets Manager](https://aws.amazon.com/secrets-manager/pricing/), [Parameter Store](https://aws.amazon.com/systems-manager/pricing/) và [AWS KMS](https://aws.amazon.com/kms/pricing/)
- [Amazon DynamoDB – Cách TTL xử lý dữ liệu hết hạn](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)
