## Đóng góp cá nhân của Phạm Hoài Nam {#hoai-nam}

Em phụ trách phần backend tiếp nhận tin nhắn và REST API của OmniInbox tại Sydney. Khi webhook trả về `QUEUED`, em mới biết SQS đã nhận tin. Để xác nhận nhân viên nhìn thấy đúng một tin trong hội thoại, em phải đối chiếu mã tin trong DynamoDB, lịch sử trả về từ API và nội dung trên Portal.

### Từ webhook đến lịch sử hội thoại

- **[Tuần 9](../1-worklog/1.9-week9/) và [tuần 10](../1-worklog/1.10-week10/).** Em xác định các thao tác đọc, ghi của Portal và thiết kế khóa cho [bốn bảng DynamoDB](3-manual-deployment/2-dynamodb-sqs-dlq/). Hai cuộc trò chuyện Telegram có thể cùng có tin số 15. Em dùng khóa `telegram#chatId#msgId` để phân biệt hai tin và nhận ra lần gửi lại của cùng một tin.
- **[Tuần 11](../1-worklog/1.11-week11/).** Em tích hợp [ba hàm Lambda](3-manual-deployment/3-lambda-rest-api/). `omni-webhook-ingest` xác thực và đưa tin vào SQS, `omni-message-normalizer` chuẩn hóa và lưu tin, còn `omni-api-handler` phục vụ Portal. Khi một bản ghi trong lô bị lỗi, em trả về `messageId` của bản ghi SQS trong `batchItemFailures`. Khóa Telegram ở bước trước vẫn dùng để chống ghi trùng.
- **[Tuần 12](../1-worklog/1.12-week12/).** Khi tìm theo chuỗi UUID không thấy log, em chuyển sang lọc trường JSON `requestId`. Em tìm được một bản ghi cho mỗi yêu cầu và đối chiếu [cùng một lần đọc lịch sử qua hai đường truy cập](4-testing-demo/2-auth-access-security/). Qua CloudFront, API trả `200`. Gọi trực tiếp API gốc với cùng thông tin đăng nhập nhưng thiếu header xác minh origin, API trả `403`.

### Phần mã em trực tiếp thay đổi {#commits}

| Commit | Phần việc của em |
| --- | --- |
| [`1b2dcd0`](https://github.com/YuuuuBin2k5/fcaj-omniinbox-backend/commit/1b2dcd03ce91ea965e3496e271cdc0c2fdde22a1) | Đưa phần xử lý phiên bản hội thoại và bộ kiểm thử hồi quy từ bản làm việc cục bộ vào Git. Em kiểm tra trường hợp yêu cầu cập nhật dùng phiên bản cũ, kể cả khi người phụ trách vẫn chưa đổi. |
| [`ecda630`](https://github.com/YuuuuBin2k5/fcaj-omniinbox-backend/commit/ecda6307176342c9849370b8649087e6ee3ac3e1) | Khi tích hợp với phần Outbound do Khánh Duy phụ trách, em sửa điều kiện ghi để bảo toàn số tin chưa đọc nếu có tin đến trong lúc gửi phản hồi. |
| [`e4a9401`](https://github.com/YuuuuBin2k5/fcaj-omniinbox-backend/commit/e4a94017e2b7dcbaae91ea94f8c4a66130ad0772) | Tách phần mô phỏng giao dịch DynamoDB và kiểm tra gói ZIP để các bài kiểm thử dùng chung, đồng thời giới hạn nơi ghi kết quả chẩn đoán cục bộ. |

### HN-19 · Hai nhân viên cùng nhận một hội thoại {#hn-19}

Ngày 17/12/2026, em kiểm tra điều gì xảy ra khi hai nhân viên cùng mở một phiên bản hội thoại. Portal gửi `expectedVersion` khi cập nhật. Nếu người khác đã ghi trước, API trả `409 Conflict` để Portal đọc lại trạng thái mới nhất.

| Phép thử | Kết quả tại Sydney |
| --- | --- |
| Hai nhân viên cùng nhận ca ở phiên bản 7 | Một yêu cầu trả `200`, yêu cầu còn lại trả `409`. Phiên bản tăng từ 7 lên 8. |
| Hai yêu cầu đổi trạng thái ở phiên bản 8 | Một yêu cầu trả `200`, yêu cầu còn lại trả `409`. Phiên bản tăng từ 8 lên 9. |

#### Đối chiếu lần gửi đầu và lần gửi lại

Trong ca WebChat mô phỏng **40e**, em dùng lại cùng `requestId`. Hai lần POST đều trả `200 SENT`. Để biết có phát sinh tin thứ tư hay không, em đọc lại lịch sử sau mỗi lần gửi.

| Mốc ngày 17/12 (UTC) | Phiên bản theo POST | Đối chiếu bằng GET |
| --- | --- | --- |
| Gửi lúc 11:32:35 | 10 → 11 | 11:33:49 · 3 tin, 1 tin đi |
| Gửi lại lúc 11:39:35 | 11 → 11 | 11:40:46 · Vẫn 3 tin theo cùng thứ tự, 1 tin đi |

![Kết quả 40e trên WebChat mô phỏng với bảy phép kiểm tra đạt, phiên bản 11 và ba tin trước và sau khi gửi lại](/images/5-Workshop/personal/hn19-40e.png)

*Hình 1. Ảnh nghiệm thu 40e. Mục III cho biết phiên bản từ POST. Mục IV đối chiếu số tin trước và sau khi gửi lại. [Xem dữ liệu đã lược bỏ định danh](../../evidence/hn-19-sydney.json).*

Kết quả xác nhận lần gửi lại này không tạo thêm bản ghi trong lịch sử. Em chưa thể suy ra mọi kênh bên ngoài đều giao tin đúng một lần.

### GAP C · Tin đến trong lúc nhân viên đang trả lời {#gap-c}

**Tình huống.** Outbound đọc hội thoại trước khi gửi. Trong lúc chờ, Normalizer lưu thêm một tin của khách. Nếu Outbound đặt số tin chưa đọc về 0 theo dữ liệu cũ, nhân viên có thể bỏ sót tin mới. Kiểm tra nội dung xem trước là chưa đủ vì một tin đến muộn có thể tăng số chưa đọc mà không đổi phần xem trước.

**Cách em sửa.** Em chỉ cho phép xóa số chưa đọc khi phiên bản hội thoại vẫn khớp với phiên bản ở đầu thao tác. Nếu DynamoDB từ chối giao dịch, Outbound đọc lại dữ liệu và giữ số chưa đọc hiện tại khi thử ghi lại. Bước này chỉ thử lại giao dịch lưu kết quả, không gửi lại phản hồi cho khách.

- **Tại máy, 15/12.** Em dùng [bộ kiểm thử tái hiện năm tình huống](https://github.com/YuuuuBin2k5/fcaj-omniinbox-backend/blob/ceb1ff48cca2bf57d7a8d7014c8b706f1d4187aa/diagnostics/hn19-reproduction.test.mjs) để kiểm soát thứ tự đọc và ghi. Trước khi sửa, GAP C là ca duy nhất thất bại. Sau khi sửa, kết quả tăng từ **4/5 lên 5/5**.
- **DynamoDB tại Sydney, 19/12.** Nhóm chủ động chèn tin thứ hai trong một hội thoại thử, tắt phát WebSocket. Sau khi nhận ca, Outbound có phiên bản 2 và một tin chưa đọc. Normalizer ghi tin mới, đưa phiên bản lên 3 và số chưa đọc lên 2. Giao dịch đầu của Outbound bị từ chối. Sau khi đọc lại và ghi thành công, phản hồi trả về **phiên bản 4, vẫn còn 2 tin chưa đọc**. [Xem trình tự giao dịch theo UTC](../../evidence/5-4-gap-c-sydney-2026-12-19.csv).

### HN-20 · Đo thời gian xử lý của Normalizer {#hn-20}

Ngày 14/12/2026, trước đợt triển khai 39d, em gọi trực tiếp Lambda Normalizer **5 lần, mỗi lần 5 bản ghi**. Hàm lưu thành công **25/25 bản ghi**. Lần khởi động lạnh có thời gian chạy dài nhất, **1.260,30 ms**. Bốn lần còn lại nằm trong khoảng **390,31–450,25 ms**.

Em lấy thời gian chạy từ cột `DurationMs` trong báo cáo Lambda. Phép đo này bỏ qua hàng đợi SQS và giao diện. Để đánh giá thời gian từ lúc gửi đến lúc Portal nhận tin, em dùng [hai lượt đo WebChat R1809 và R1810 của nhóm](4-testing-demo/4-performance-demo-video/).

Từ [năm mẫu gốc](../../evidence/5-4-3-manual-2026-12-14-lambda.csv), em tính được thời gian trung bình của bốn lượt sau là **420,42 ms**. Lượt đầu dài gần **3 lần** mức đó và dùng **25,2%** giới hạn 5.000 ms. Bốn lượt sau được ghi là `WARM_CANDIDATE`, nên em chưa thể khẳng định Lambda đã dùng lại cùng môi trường. Năm mẫu cũng chưa đủ để dự báo độ trễ khi nhiều lô đến cùng lúc.

### Bài học và hướng phát triển {#lessons}

**Bài học.** Khi gặp lỗi ghi có điều kiện, em cần biết điều gì đã thay đổi. Nếu tin đã được lưu, ghi lại có thể làm tăng số chưa đọc lần thứ hai. Nếu phiên bản hội thoại đã thay đổi vì có tin mới, bỏ qua lần ghi có thể làm mất cập nhật. Vì vậy, em kiểm tra định danh tin để phát hiện gửi lặp và kiểm tra phiên bản để xử lý cập nhật đồng thời.

**Hai việc em muốn làm tiếp theo**

1. Đưa năm ca tái hiện HN-19 vào quy trình kiểm thử trước khi đóng gói Lambda. Với GAP C, kiểm tra cả số chưa đọc và số lần gửi ra ngoài để phát hiện lỗi hồi quy dù API vẫn trả `200`.
2. Chạy lại HN-20 qua SQS với nhiều mức tải. Dùng cùng mã đối chiếu từ lúc nhận tin đến lúc hiển thị trên Portal để tách thời gian chờ hàng đợi, thời gian xử lý và thời gian chuyển tới giao diện. So sánh p50, p95 và số tin trùng ở từng mức tải.
