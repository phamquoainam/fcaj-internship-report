---
title: "Worklog Tuần 3"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

- Chọn Region, phân chia subnet và xác định đường đi của lưu lượng trong VPC.
- Làm quen với AWS CLI trên CloudShell và vận dụng kiến thức trong Cloud Quest.
- Biết phân biệt lỗi định tuyến, lỗi quyền và lỗi của ứng dụng khi kiểm tra kết nối.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | --- | :---: | :---: | --- |
| 2 | - Học Module 4 · Going Global.<br>&emsp;+ Region, Availability Zone và Edge Location.<br>&emsp;+ Tiêu chí đặt ứng dụng gần người dùng.<br>&emsp;+ Phân biệt lúc phân giải tên miền và lúc trình duyệt tải nội dung.<br>&emsp;+ Đối chiếu mô hình Bedrock được hỗ trợ theo Region. | 12/10/2026 | 12/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Video · Global infrastructure](https://www.youtube.com/watch?v=pjr5a-HYAjI&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=7)<br>[Route 53 Resolver](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html)<br>[Foundation models](https://docs.aws.amazon.com/bedrock/latest/userguide/models-supported.html) |
| 3 | - Học Module 5 về VPC, CIDR, subnet, route table, Internet Gateway và NAT Gateway.<br>&emsp;+ So sánh gateway endpoint và interface endpoint cho lưu lượng đến dịch vụ AWS.<br>&emsp;+ Xem đường kết nối riêng từ ứng dụng đến Bedrock Runtime. | 13/10/2026 | 13/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Video · VPC](https://www.youtube.com/watch?v=O9Ac_vGHquM&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=25)<br>[Video · Subnets](https://www.youtube.com/watch?v=DHYgA94SefE&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=29)<br>[Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)<br>[PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)<br>[Bedrock PrivateLink](https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html) |
| 4 | - Thực hành tạo VPC, chia subnet, gắn Internet Gateway và liên kết bảng định tuyến.<br>&emsp;+ Kiểm tra đường truy cập EC2 và đường về qua peering.<br>&emsp;+ Tìm hiểu cách đọc kết quả phân tích đường đi. | 14/10/2026 | 14/10/2026 | [FCAJ · VPC](https://000003.awsfcaj.com/)<br>[Video · Create VPC](https://www.youtube.com/watch?v=I-5gTPDCOI8&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=36)<br>[Video · Routes](https://www.youtube.com/watch?v=_6t-LnZndb0&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=39)<br>[Video · VPC peering](https://www.youtube.com/watch?v=drKX_FnW9r8&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=61)<br>[Reachability Analyzer](https://docs.aws.amazon.com/vpc/latest/reachability/what-is-reachability-analyzer.html) |
| 5 | - So sánh Security Group và Network ACL trên hai chiều kết nối.<br>&emsp;+ Đọc ý nghĩa ACCEPT và REJECT trong VPC Flow Logs.<br>- So sánh VPN, Direct Connect, VPC Peering và Transit Gateway. | 15/10/2026 | 15/10/2026 | [Video · VPC security](https://www.youtube.com/watch?v=BPuD1l2hEQ4&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=26)<br>[Video · Network ACL](https://www.youtube.com/watch?v=GVDsDu9dOFY&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=34)<br>[Video · Connectivity](https://www.youtube.com/watch?v=CXU8D3kyxIc&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=27)<br>[Video · Transit Gateway](https://www.youtube.com/watch?v=ybLa49z7FFg&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=65)<br>[VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) |
| 6 | - Làm quen AWS CLI trong CloudShell.<br>&emsp;+ Kiểm tra danh tính hiện tại, liệt kê EC2 và S3.<br>- Ôn lại câu hỏi tình huống trong bài tập huấn. | 16/10/2026 | 16/10/2026 | [FCAJ · AWS CLI](https://000011.awsfcaj.com/)<br>[CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html)<br>[AWS CLI · identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)<br>[AWS SDKs](https://docs.aws.amazon.com/sdkref/latest/guide/overview.html) |
| CN | - Hoàn tất lộ trình 12 nhiệm vụ AWS Cloud Quest – Cloud Practitioner. | 18/10/2026 | 18/10/2026 | [Cloud Quest · Cloud Practitioner](https://skillbuilder.aws/learn/FU5WCYVGKY/aws-cloud-quest-cloud-practitioner/JF9TKU68GT)<br>[Credly · Nam Pham](https://www.credly.com/badges/11f7037c-3fe5-45c2-9129-d1726ea5aeb0/public_url) |

### Kết quả đạt được tuần 3

- Khi làm lab VPC, em phải theo dõi cả địa chỉ mạng và bảng định tuyến của từng subnet. Đây là ví dụ em dùng để kiểm tra bốn dải địa chỉ trong mạng **10.20.0.0/16** ở hai AZ.

    | Vị trí | Subnet công khai | Subnet riêng |
    | --- | --- | --- |
    | AZ thứ nhất | 10.20.1.0/24 | 10.20.11.0/24 |
    | AZ thứ hai | 10.20.2.0/24 | 10.20.12.0/24 |

- Hiểu vì sao EC2 đang chạy vẫn có thể không kết nối được.

    - Với truy cập IPv4 trực tiếp từ Internet, em kiểm tra địa chỉ công cộng, tuyến đến Internet Gateway và quy tắc mạng.
    - Security Group có trạng thái, tự cho phép lưu lượng phản hồi. Network ACL xét từng chiều nên cần kiểm tra cả đường về.
    - Máy trong subnet riêng có thể dùng NAT Gateway để chủ động tải bản cập nhật mà không cần nhận kết nối trực tiếp từ Internet.

- Điều em rút ra từ câu hỏi “đã mở cổng rồi, tại sao vẫn không vào được?” là phải kiểm tra từng lớp.

    - **Reachability Analyzer** phân tích cấu hình trên đường đi giữa nguồn và đích được hỗ trợ. **VPC Flow Logs** cung cấp bản ghi lưu lượng tại giao diện mạng. Một kết quả `ACCEPT` vẫn chưa chứng minh ứng dụng đã trả lời đúng.
    - Nếu máy khách nhận phản hồi HTTP 403 từ đúng dịch vụ, em sẽ chuyển sang kiểm tra danh tính, chính sách và quyền trên tài nguyên. Mở thêm cổng trong Security Group sẽ không giải quyết lỗi phân quyền đó.

- Khi đọc sơ đồ mạng, em thử đặt **một máy chủ ứng dụng trong subnet riêng**. Nếu máy này chỉ cần gọi S3 và DynamoDB trong cùng Region, em kiểm tra gateway endpoint và bảng định tuyến trước khi tính đến NAT Gateway. Với dịch vụ hỗ trợ interface endpoint qua AWS PrivateLink, em còn phải xét địa chỉ IP riêng, DNS, Security Group của endpoint và chi phí theo thời gian sử dụng.

- Trong CloudShell, em dùng `aws sts get-caller-identity` để kiểm tra danh tính trước khi thao tác. Em dùng Console để xem cấu hình, CLI cho thao tác lặp lại và AWS SDK khi cần gọi dịch vụ từ mã ứng dụng. Nếu danh sách máy EC2 trên CLI khác với Console, em kiểm tra lại tài khoản và Region trước.

- **Ngày 18/10, em hoàn thành AWS Cloud Quest – Cloud Practitioner.** Trong 12 nhiệm vụ, em nhớ nhất bài làm trang thông tin sóng biển. Với nội dung tĩnh, S3 đã đáp ứng nhu cầu lưu và phục vụ tệp. Đến bài thay máy lỗi, em phải nghĩ thêm về cách phát hiện máy không còn hoạt động và chuyển lưu lượng sang máy khác.

    [Huy hiệu AWS Cloud Quest – Cloud Practitioner của em trên Credly (Nam Pham)](https://www.credly.com/badges/11f7037c-3fe5-45c2-9129-d1726ea5aeb0/public_url)

- Qua bài kiểm tra tập huấn, em tập đọc kỹ điều kiện trong đề. Nếu một câu hỏi cho nhiều phương án đều chạy được, em xem đề ưu tiên chi phí, khả năng phục hồi hay thời gian quản trị rồi mới chọn đáp án.

![Ảnh minh họa AWS Cloud Quest – Cloud Practitioner](/images/1-Worklog/CloudQuest.webp)
