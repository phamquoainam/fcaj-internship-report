---
title: "Blog 2"
date: 2026-12-16
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## Vì sao API trả về HTML dù giao diện vẫn hoạt động?

**Người đăng** Khánh Duy · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2364832274281731/)

Trong ví dụ của Khánh Duy, trang React vẫn mở bình thường nhưng ứng dụng gặp lỗi khi đọc dữ liệu sản phẩm. Trình duyệt báo *Unexpected token '<'* vì ký tự đầu tiên trong phản hồi là dấu mở thẻ HTML, trong khi ứng dụng chờ dữ liệu JSON.

### Lỗi 404 đã biến thành 200 ở đâu?

CloudFront chuyển các yêu cầu có đường dẫn bắt đầu bằng **/prod/** đến API Gateway. Các yêu cầu còn lại được chuyển đến S3 để tải giao diện. Để người dùng có thể tải lại một trang React, người triển khai đã cấu hình CloudFront trả về **/index.html** với mã 200 khi gặp lỗi 403 hoặc 404.

Quy tắc xử lý lỗi này áp dụng cho toàn bộ bản phân phối CloudFront, nên nó cũng có thể thay đổi phản hồi của API.

| Điểm kiểm tra | Mã HTTP | Nội dung phản hồi |
| --- | --- | --- |
| API Gateway khi không tìm thấy sản phẩm | 404 Not Found | JSON thông báo sản phẩm không tồn tại |
| Trình duyệt sau khi CloudFront thay trang lỗi | 200 OK | Nội dung HTML của trang React |

### Cách kiểm tra và xử lý

1. Mở thẻ **Network** trong công cụ dành cho nhà phát triển của trình duyệt. Chọn yêu cầu bị lỗi và kiểm tra URL, mã HTTP, trường *Content-Type* cùng nội dung trong thẻ **Response**.
2. Kiểm tra quy tắc định tuyến và đường dẫn gửi đến API Gateway. Nếu yêu cầu đã chứa **/prod**, việc thêm tiền tố này lần nữa có thể tạo ra đường dẫn **/prod/prod/products**.
3. Chỉ chuyển các đường dẫn của giao diện về **/index.html**. Giữ nguyên mã trạng thái và nội dung lỗi của API, sau đó kiểm thử lại cả trường hợp thành công lẫn thất bại.
