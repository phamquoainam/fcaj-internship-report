## Đóng góp cá nhân của Phạm Hoài Nam {#hoai-nam}

Em phụ trách phần backend tiếp nhận tin nhắn và REST API của OmniInbox tại Sydney. Khi webhook trả về `QUEUED`, em mới biết SQS đã nhận tin. Để xác nhận nhân viên nhìn thấy đúng một tin trong hội thoại, em phải đối chiếu mã tin trong DynamoDB, lịch sử trả về từ API và nội dung trên Portal.

### Từ webhook đến lịch sử hội thoại

- **[Tuần 9](../1-worklog/1.9-week9/) và [tuần 10](../1-worklog/1.10-week10/).** Em xác định các thao tác đọc, ghi của Portal và thiết kế khóa cho [bốn bảng DynamoDB](3-manual-deployment/2-dynamodb-sqs-dlq/). Hai cuộc trò chuyện Telegram có thể cùng có tin số 15. Em dùng khóa `telegram#chatId#msgId` để phân biệt hai tin và nhận ra lần gửi lại của cùng một tin.
- **[Tuần 11](../1-worklog/1.11-week11/).** Em tích hợp [ba hàm Lambda](3-manual-deployment/3-lambda-rest-api/). `omni-webhook-ingest` xác thực và đưa tin vào SQS, `omni-message-normalizer` chuẩn hóa và lưu tin, còn `omni-api-handler` phục vụ Portal. Khi một bản ghi trong lô bị lỗi, em trả về `messageId` của bản ghi SQS trong `batchItemFailures`. Khóa Telegram ở bước trước vẫn dùng để chống ghi trùng.
- **[Tuần 12](../1-worklog/1.12-week12/).** Khi tìm theo chuỗi UUID không thấy log, em chuyển sang lọc trường JSON `requestId`. Em tìm được một bản ghi cho mỗi yêu cầu và đối chiếu [cùng một lần đọc lịch sử qua hai đường truy cập](4-testing-demo/2-auth-access-security/). Qua CloudFront, API trả `200`. Gọi trực tiếp API gốc với cùng thông tin đăng nhập nhưng thiếu header xác minh origin, API trả `403`.

### HN-19 · Hai nhân viên cùng nhận một hội thoại {#hn-19}

Ngày 17/12/2026, em kiểm tra điều gì xảy ra khi hai nhân viên cùng mở một phiên bản hội thoại. Portal gửi `expectedVersion` khi cập nhật. Nếu người khác đã ghi trước, API trả `409 Conflict` để Portal đọc lại trạng thái mới nhất.

| Phép thử | Kết quả tại Sydney |
| --- | --- |
| Hai nhân viên cùng nhận ca ở phiên bản 7 | Một yêu cầu trả `200`, yêu cầu còn lại trả `409`. Phiên bản tăng từ 7 lên 8. |
| Hai yêu cầu đổi trạng thái ở phiên bản 8 | Một yêu cầu trả `200`, yêu cầu còn lại trả `409`. Phiên bản tăng từ 8 lên 9. |
| Gửi lại cùng một phản hồi trong lượt kiểm thử tích hợp | Cả hai lần đều trả `SENT` với cùng `messageId`. Phiên bản giữ ở 11 sau lần gửi lại và lịch sử vẫn có ba tin. |

Ở lượt gửi lại, em kiểm tra cả phiên bản lẫn [lịch sử hội thoại](4-testing-demo/). Chỉ nhìn trạng thái `SENT` thì chưa thể biết hệ thống có tạo thêm một tin hay không.

### HN-20 · Đo thời gian xử lý của Normalizer {#hn-20}

Ngày 14/12/2026, trước đợt triển khai 39d, em gọi trực tiếp Lambda Normalizer **5 lần, mỗi lần 5 bản ghi**. Hàm lưu thành công **25/25 bản ghi**. Lần khởi động lạnh có thời gian chạy dài nhất, **1.260,30 ms**. Bốn lần còn lại nằm trong khoảng **390,31–450,25 ms**.

Em lấy thời gian chạy từ cột `DurationMs` trong báo cáo Lambda. Phép đo này bỏ qua hàng đợi SQS và giao diện. Để đánh giá thời gian từ lúc gửi đến lúc Portal nhận tin, em dùng [hai lượt đo WebChat R1809 và R1810 của nhóm](4-testing-demo/4-performance-demo-video/).
