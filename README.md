# FCAJ Internship Report · OmniInbox

[English](https://phamquoainam.github.io/fcaj-internship-report/) · [Tiếng Việt](https://phamquoainam.github.io/fcaj-internship-report/vi/)

## Cập nhật báo cáo

Chỉnh bản tiếng Anh trong `_index.md` và bản tiếng Việt trong `_index.vi.md`. Giữ trường `weight` để duy trì thứ tự menu.

- Trang chủ dùng thông tin chung trong `data/student.toml`, tên tác giả trong `config.toml` và nội dung song ngữ trong `content/_index*.md`. Hugo tạo ảnh hiển thị từ `assets/pham-hoai-nam.jpg` và tự sắp xếp mục lục theo `weight` trong `layouts/index.html`.
- `content/1-Worklog` giữ 12 tuần. Mục 6 và 7 dành cho tự đánh giá và góp ý cá nhân.
- `content/4-EventParticipated` gồm ba bài thu hoạch song ngữ. Ảnh dùng chung nằm trong `static/images/4-EventParticipated/` theo từng sự kiện.
- Mục 2 và 5 dùng nguồn nhóm trong `OmniInbox/docs/report/`. Chỉ đồng bộ các trang đã hoàn thiện từ 5.1 đến 5.6 cùng ảnh và CSV được liên kết trong `static/`.
- Ba bài đầu của mục 3 giữ thứ tự và tác giả theo [trang của Trường Vĩ](https://truongvi-ute.github.io/fcaj-workshop-report/3-blogsposted/), dùng bản phân tích chi tiết của Nhật Anh theo thứ tự 3, 2, 1. Bài 4 dựa trên [bài và sơ đồ của Dương Trung Nam](https://trungnam05.github.io/fcaj-workshop-report/vi/3-blogsposted/3.4-blog4/), kèm phân tích đối chiếu HN-19. Ảnh nhóm nằm trong `static/images/` theo từng mục, dữ liệu kiểm thử nằm trong `static/evidence/`.
- Theme Learn được lưu trực tiếp trong `themes/`. Ưu tiên tùy chỉnh tại `layouts/` và `static/`.

## Chạy thử và xuất bản

Dùng Hugo 0.145.0. Chạy `hugo server --buildFuture` để xem trước hoặc `hugo --minify --buildFuture` để tạo `public/`. GitHub Actions tự xuất bản khi đẩy lên `main`. Không commit thư mục `public/`.

Dùng đường dẫn tương đối viết thường giữa các trang. Giữ nguyên chữ hoa, chữ thường trong tên tệp ảnh. Ví dụ chèn ảnh bằng `![Kiến trúc OmniInbox](/images/2-Proposal/omniinbox-architecture.png)`.
