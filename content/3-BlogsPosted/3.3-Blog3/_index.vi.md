---
title: "Blog 3"
date: 2026-12-16
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## Tối ưu chi phí backend serverless với 3 triệu yêu cầu mỗi tháng

**Người đăng** Nguyễn Đoàn Trường Vĩ · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2360273931404232/)

Em dùng AWS Pricing Calculator để ước tính chi phí cho một website bán hàng tại Singapore (ap-southeast-1). Website nhận khoảng **3 triệu yêu cầu mỗi tháng**, tập trung vào buổi trưa và buổi tối. Cả hai phương án đều giả định Lambda chạy 250 ms mỗi lượt và áp dụng giá ngoài Free Tier.

### So sánh hai cấu hình

| Hạng mục | Trước (USD/tháng) | Sau (USD/tháng) |
| --- | ---: | ---: |
| Amazon CloudWatch Logs | 17,61 | 2,11 |
| Lưu trữ và truy xuất khóa API | 15,40 | 0,00 |
| AWS Lambda | 13,10 | 3,10 |
| Amazon API Gateway | 12,75 | 3,75 |
| Amazon DynamoDB | 3,40 | 3,77 |
| **Tổng dự toán** | **62,26** | **12,73** |

Chi phí ước tính giảm **49,53 USD/tháng**, tương đương **79,6%**. Riêng việc giảm lượng log và số lần đọc khóa API giúp giảm 30,90 USD/tháng theo mô hình này.

### Bốn thay đổi giúp giảm chi phí

1. **CloudWatch Logs.** Giữ lại lỗi và các sự kiện cần thiết thay vì ghi toàn bộ nội dung mỗi yêu cầu. Lượng log dự kiến giảm từ 25 GB xuống 3 GB mỗi tháng.
2. **Khóa API.** Cấu hình ban đầu gọi Secrets Manager ở cả 3 triệu lượt xử lý. Với khóa ít thay đổi, em chọn Parameter Store loại Standard, lưu dưới dạng SecureString và tái sử dụng giá trị đã đọc trong cùng môi trường thực thi Lambda.
3. **Lambda.** Chuyển từ 1.024 MB trên x86_64 sang 256 MB trên arm64. Cần đo lại thời gian chạy và kiểm tra khả năng tương thích của các thư viện trước khi áp dụng vì phép tính đang giữ nguyên thời gian 250 ms.
4. **API Gateway.** Chọn HTTP API cho nhu cầu chuyển tiếp yêu cầu tới Lambda và xác thực JWT, sau khi xem xét các tính năng ứng dụng cần dùng.

### Vì sao chi phí DynamoDB tăng?

Với 5 GB dữ liệu, phương án On-Demand được tính cho 3 triệu lượt đọc và 3 triệu lượt ghi mỗi tháng. Chi phí tăng **0,37 USD/tháng** so với cấu hình Provisioned trong ví dụ. Hai cấu hình có khả năng phục vụ tải khác nhau. Khi lưu lượng tập trung vào một vài khung giờ, em cần cân nhắc cả khả năng đáp ứng lúc cao điểm.

### Dự toán từ AWS Pricing Calculator

**Trước khi tối ưu · 62,26 USD/tháng**

![Dự toán trước khi tối ưu cho năm dịch vụ tại Singapore](/images/3-BlogsPosted/serverless-before.png)

**Sau khi tối ưu · 12,73 USD/tháng**

![Dự toán sau khi tối ưu với bốn dịch vụ phát sinh chi phí tại Singapore](/images/3-BlogsPosted/serverless-after.png)

Hai ảnh thể hiện chi phí ước tính theo các giả định trên. Chi phí thực tế còn phụ thuộc vào lượng truy cập, thời gian chạy và lượng log phát sinh.
