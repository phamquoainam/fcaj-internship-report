# FCAJ Internship Report · OmniInbox

[English](https://phamquoainam.github.io/fcaj-internship-report/) · [Tiếng Việt](https://phamquoainam.github.io/fcaj-internship-report/vi/)

## Cập nhật báo cáo

Chỉnh bản tiếng Anh trong `_index.md` và bản tiếng Việt trong `_index.vi.md`. Giữ trường `weight` để duy trì thứ tự menu.

- `content/_index*` chứa hồ sơ mẫu. Thay thông tin và `static/images/avatar.png` trước khi nộp.
- `content/1-Worklog` giữ 12 tuần. Các mục 4, 6 và 7 dành cho sự kiện, tự đánh giá và góp ý cá nhân.
- Các mục 2, 3 và 5 theo [bản chung của Trường Vĩ](https://truongvi-ute.github.io/fcaj-workshop-report/). Giữ tên người đăng trên từng bài blog. Ảnh nhóm nằm trong `static/images/` theo từng mục, dữ liệu kiểm thử nằm trong `static/evidence/`.
- Theme Learn được lưu trực tiếp trong `themes/`. Ưu tiên tùy chỉnh tại `layouts/` và `static/`.

## Chạy thử và xuất bản

Dùng Hugo 0.145.0. Chạy `hugo server --buildFuture` để xem trước hoặc `hugo --minify --buildFuture` để tạo `public/`. GitHub Actions tự xuất bản khi đẩy lên `main`. Không commit thư mục `public/`.

Dùng đường dẫn tương đối viết thường giữa các trang. Giữ nguyên chữ hoa, chữ thường trong tên tệp ảnh. Ví dụ chèn ảnh bằng `![Mô tả](/images/avatar.png)`.
