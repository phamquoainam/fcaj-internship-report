---
title: "Blog 2"
date: 2026-12-16
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Frontend chạy được nhưng vì sao API lại trả về HTML?

**Người đăng** Khánh Duy · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2364832274281731/)

Trang React vẫn mở bình thường. Đến khi xem chi tiết một sản phẩm, trình duyệt báo `Unexpected token '<'` ở dòng `response.json()`. Mở tab **Network** thì yêu cầu `GET /prod/products/123` lại có trạng thái `200 OK`.

Trong ví dụ của nhóm em, manh mối nằm ở ký tự `<`. Mở tab **Response**, dòng đầu tiên là `<!doctype html>`. Trình duyệt vừa nhận được trang React trong khi đoạn mã đang chờ dữ liệu sản phẩm.

## Một tên miền, hai origin

Giả sử nhóm triển khai giao diện React lên Amazon S3 và dùng Amazon API Gateway để nhận yêu cầu cho backend. Cả hai dùng chung một tên miền qua một CloudFront distribution. CloudFront chọn nơi nhận yêu cầu (origin) theo quy tắc khớp đường dẫn (cache behavior).

| Đường dẫn | Behavior | Origin | Nội dung mong đợi |
| --- | --- | --- | --- |
| `/prod/products/123` | `/prod/*` | API Gateway | Dữ liệu sản phẩm hoặc thông báo lỗi dạng JSON |
| `/assets/main.js` | Mặc định (`*`) | S3 | Mã JavaScript |
| `/index.html` | Mặc định (`*`) | S3 | Trang HTML của ứng dụng React |

CloudFront xét các behavior theo thứ tự và chọn quy tắc đầu tiên khớp với đường dẫn. Nếu không có quy tắc nào khớp, yêu cầu đi theo behavior mặc định. Trong ví dụ này, yêu cầu xem sản phẩm có thể đến đúng API Gateway mà trình duyệt vẫn nhận về HTML.

![Sơ đồ CloudFront chuyển đường dẫn /prod/* đến API Gateway và các đường dẫn còn lại đến S3. Cấu hình lỗi chung có thể biến phản hồi 404 dạng JSON thành 200 kèm index.html.]({{< asset "images/3-BlogsPosted/cloudfront-api-html.png" >}})

*Hình 1. Cách một quy tắc xử lý lỗi chung có thể thay đổi phản hồi từ API Gateway. [Mở ảnh gốc của nhóm]({{< asset "images/3-BlogsPosted/cloudfront-api-html.png" >}}).*

## Từ lỗi 404 của API đến 200 OK trên trình duyệt

Khi người dùng tải lại trang `/products/123`, S3 có thể trả về `403` hoặc `404` vì không có tệp tương ứng. Một cách thường gặp khi triển khai React là cấu hình **Custom error response** để CloudFront trả về `/index.html` với mã `200`. React Router sẽ xử lý đường dẫn sau khi ứng dụng được tải.

Điểm dễ bỏ sót là quy tắc này áp dụng cho **toàn bộ distribution**. Giả sử khách xem một sản phẩm không tồn tại. API trả về phản hồi sau.

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{"message":"Product not found"}
```

Nếu CloudFront được cấu hình thay lỗi `404` bằng `/index.html`, nó sẽ tìm behavior khớp với đường dẫn trang lỗi. Trong bảng trên, `/index.html` thuộc behavior mặc định. Khi lấy được tệp từ S3, CloudFront có thể gửi về trình duyệt phản hồi sau.

```http
HTTP/1.1 200 OK
Content-Type: text/html

<!doctype html>
<html>...</html>
```

Lúc này `response.ok` là `true`. Đến khi gọi `response.json()`, trình duyệt gặp dấu `<` ngay đầu nội dung và báo lỗi. Thông báo “không tìm thấy sản phẩm” ban đầu đã bị thay mất.

## 1. Giữ nguyên phản hồi lỗi của API

Với distribution dùng chung, nhóm em tránh chuyển mọi lỗi `403` và `404` về `/index.html`. Cách xử lý khi tải lại trang phụ thuộc vào kiểu đường dẫn của giao diện.

- **Đường dẫn có dấu #** như `/#/products/123`. Trình duyệt chỉ gửi `/` đến CloudFront và tự xử lý phần sau dấu `#`. Nếu trang gốc đã mở được ứng dụng React, đường dẫn này không cần quy tắc thay trang lỗi.
- **Đường dẫn thông thường** như `/products/123`. Có thể dùng CloudFront Function ở bước *Viewer request* của behavior dành cho giao diện để viết lại các đường dẫn React đã xác định về `/index.html`. Giữ nguyên đường dẫn API và tệp tĩnh, kể cả khi tệp đó không tồn tại.

## 2. Tách cấu hình cache của giao diện và API

Các tệp JavaScript, CSS và hình ảnh có thể được lưu trong bộ nhớ đệm. Với API trả dữ liệu theo người đăng nhập, nhóm em đề xuất bắt đầu với cấu hình sau cho behavior `/prod/*`.

| Thiết lập | Giá trị đề xuất | Lý do |
| --- | --- | --- |
| Cache policy | `CachingDisabled` | Mỗi yêu cầu lấy dữ liệu mới từ API. |
| Origin request policy | `AllViewerExceptHostHeader` | CloudFront chuyển tiếp thông tin yêu cầu và thay `Host` của trình duyệt bằng tên miền của API Gateway. |
| Allowed HTTP methods | `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE` | Chọn nhóm này khi cần `POST` hoặc `PATCH`. API Gateway và backend vẫn kiểm soát phương thức được phép trên từng đường dẫn. |
| Origin protocol policy | `HTTPS only` | CloudFront kết nối tới API Gateway qua HTTPS. |
| Origin path | Để trống trong ví dụ này | Đường dẫn gửi lên đã có tên stage `/prod`. Thêm lần nữa sẽ tạo thành `/prod/prod/products/123`. |

**Tắt cache có xử lý được lỗi trên không?** Với `CachingDisabled`, CloudFront không lưu phản hồi `404` hay trang lỗi tùy chỉnh tương ứng vào cache. Tuy vậy, quy tắc thay phản hồi vẫn có thể áp dụng cho từng yêu cầu. Nếu dùng chính sách cho phép cache, cần kiểm tra thêm *Error Caching Minimum TTL* và các header như `Cache-Control` từ origin.

## Kiểm tra lại bằng Developer Tools

1. Mở **Network**, chọn yêu cầu bị lỗi và kiểm tra **Request URL**. Chú ý đường dẫn có thiếu hoặc lặp `/prod` hay không.
2. Trong **Headers**, đọc cả **Status Code** và **Content-Type**. Mở **Response** để xem nội dung thực tế.
3. Nếu thấy HTML, kiểm tra behavior nào khớp với URL, origin nhận yêu cầu và cấu hình **Error pages** của distribution.
4. Sau khi cập nhật cấu hình, thử lại các trường hợp dưới đây.

| Tình huống | Kết quả mong đợi |
| --- | --- |
| Gọi API với mã sản phẩm có thật | `200` và dữ liệu sản phẩm dạng JSON |
| Gọi cùng API với mã sản phẩm không tồn tại | `404` và thông báo lỗi dạng JSON |
| Tải lại trang chi tiết trên giao diện | React mở đúng trang sản phẩm |
| Yêu cầu một tệp JavaScript không tồn tại | Giữ mã lỗi từ origin, không trả về trang React với mã `200` |

## Điều em rút ra

Khi kiểm tra API danh sách hội thoại, em muốn biết yêu cầu đi qua đâu và phản hồi có còn đúng định dạng khi xảy ra lỗi. Nhóm đã thử cùng đường dẫn `/prod/conversations` theo ba cách tại Sydney.

| Phép thử | Kết quả ghi nhận | Điều em kiểm tra |
| --- | --- | --- |
| E02 · Qua CloudFront, có token hợp lệ | `200`, JSON | Yêu cầu đến đúng REST API. |
| E05 · Qua CloudFront, thiếu token | `401`, JSON | Giao diện nhận được lỗi xác thực để xử lý đăng nhập. |
| E04 · Gọi thẳng API origin, có token nhưng thiếu header xác minh origin | `403`, JSON | Token hợp lệ vẫn chưa đủ để bỏ qua CloudFront. |

Nếu cả ba lần đều hiện `200`, em sẽ mở **Response** để tìm dấu hiệu của `index.html` rồi đối chiếu [cấu hình CloudFront ở mục 5.3.6](../../5-workshop/3-manual-deployment/6-s3-cloudfront-waf/) với [ảnh kiểm thử E02, E04 và E05 ở mục 5.4.2](../../5-workshop/4-testing-demo/2-auth-access-security/).

## Tài liệu tham khảo

- [AWS – Thay đổi mã phản hồi CloudFront trả về](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/custom-error-pages-response-code.html)
- [AWS – Cách CloudFront xử lý lỗi HTTP 4xx và 5xx từ origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HTTPStatusCodes.html)
- [AWS – Cấu hình cache behavior và thứ tự khớp đường dẫn](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html)
- [AWS – Chính sách chuyển tiếp yêu cầu đến origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-origin-request-policies.html)
- [AWS – Cấu hình origin và Origin path](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesOrigin.html)
- [AWS – Viết lại URL của yêu cầu bằng CloudFront Functions](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/example_cloudfront_functions_url_rewrite_single_page_apps_section.html)
