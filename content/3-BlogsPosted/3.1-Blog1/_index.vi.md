---
title: "Blog 1"
date: 2026-12-16
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## CloudFront giảm tải cho máy chủ gốc như thế nào khi phát hành GTA VI?

**Người đăng** Phạm Hoài Nam · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2348790899219202/)

Khi GTA VI mở tải trước, nhiều người chơi cùng yêu cầu các phần giống nhau của bộ cài. Nếu máy chủ gốc (origin) phải gửi lại dữ liệu cho từng người, lưu lượng tại nguồn sẽ tăng rất nhanh. Bài viết của Phạm Hoài Nam dùng tình huống này để giải thích cách một mạng phân phối nội dung (CDN) chia sẻ công việc giữa các điểm phân phối.

### Một triệu yêu cầu, bao nhiêu lượt truy xuất nguồn?

Giả sử một triệu yêu cầu đều có thể lưu vào bộ nhớ đệm (cache). Mỗi tầng chỉ chuyển tiếp những yêu cầu mà nó chưa đáp ứng được. Ví dụ trong bài sử dụng ba tỷ lệ giả định.

| Tầng bộ nhớ đệm | Yêu cầu nhận được | Tỷ lệ đáp ứng tại chỗ | Yêu cầu chuyển tiếp |
| --- | ---: | ---: | ---: |
| Edge Cache | 1.000.000 | 95% | 50.000 |
| Regional Edge Cache | 50.000 | 80% | 10.000 |
| Origin Shield | 10.000 | 90% | 1.000 |

Trong ví dụ này, chỉ **1.000 yêu cầu** đến máy chủ gốc. Nếu bỏ tầng Origin Shield và giữ nguyên các giả định khác, con số này là 10.000. Đây là phép tính minh họa. Số lượt truy xuất nguồn thực tế còn phụ thuộc vào cách CloudFront xử lý các yêu cầu đến cùng lúc.

### Khi nhiều người cùng yêu cầu một tệp mới

Giả sử nhiều người cùng tải một tệp khi bộ nhớ đệm còn trống. Với các yêu cầu đủ điều kiện và có cùng khóa bộ nhớ đệm (cache key), CloudFront có thể gộp chúng lại để dùng chung kết quả của lần truy xuất đầu tiên. Cơ chế này được gọi là *request collapsing*.
