# Hướng dẫn sử dụng repo

Repo này dùng để trình bày dự án homelab trong CV và trên GitHub. README chính viết bằng tiếng Anh, có sơ đồ kiến trúc, thông tin kiểm chứng, cấu hình Compose và liên kết tới SCMS / AI Study Hub.

## Đường dẫn đưa vào CV

Repository riêng của dự án: [itsntnthien/personal-homelab](https://github.com/itsntnthien/personal-homelab).

Đặt liên kết này dưới tên dự án **Personal Homelab Infrastructure** trong CV. Đây là repo homelab; mã nguồn SCMS và AI Study Hub vẫn nằm ở các repo riêng. Xem [docs/publishing.md](docs/publishing.md) khi cần clone hoặc cập nhật nội dung.

## Những gì có trong repo

- 10 bộ cấu hình Docker Compose, mỗi bộ có `.env.example`.
- Mẫu systemd cho backend, worker và tác vụ kiểm tra sức khỏe định kỳ.
- Tài liệu kiến trúc, vận hành, triển khai, phạm vi đã kiểm chứng và kết quả kiểm tra cú pháp.
- Liên kết repo nhóm SCMS và AI Study Hub; không sao chép mã nguồn của hai dự án.

Đây là bản cấu hình tham khảo đã bỏ thông tin riêng tư, không phải bản backup đầy đủ của server. Không có token, mật khẩu thực, database, nhạc, code bot riêng hoặc lịch sử Git của server.

## Nếu muốn chạy thử

Đọc [docs/setup.md](docs/setup.md) và thử trên máy/VM riêng. Các cấu hình mẫu dùng tên volume/network mới, giao diện quản trị chỉ nghe trên localhost, và AdGuard có cách kết nối mạng khác với server hiện tại. Không áp dụng trực tiếp lên hệ thống đang chạy để tránh xung đột cổng hoặc tạo volume rỗng ngoài ý muốn.

Các file Compose đã được kiểm tra cú pháp bằng Docker Compose, chưa được triển khai thử. Mẫu bot cần image của bạn; các mẫu systemd cần mã nguồn/artifact và môi trường ứng dụng thật.
