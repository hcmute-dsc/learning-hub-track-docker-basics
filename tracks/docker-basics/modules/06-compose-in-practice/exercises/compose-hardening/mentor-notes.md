## Khi review bài này

Làm theo thứ tự, ghi chú cho từng tiêu chí của rubric:

1. **Clone mới, làm theo README:** `cp .env.example .env`, `docker compose up -d --wait`, `docker compose ps`. Cả ba service phải healthy. Mở `localhost:8080`, `localhost:3000`. Xong thì `docker compose down -v`. README thiếu bước tạo `.env` thì nhắc, nhưng chỉ trừ điểm nếu bạn không chạy được khi làm đúng theo README.
2. **Lịch sử `.env`:** trong thư mục đã clone, `git log --all --oneline -- .env` phải không in gì. Nếu có, hướng dẫn thành viên đổi mọi mật khẩu từng nằm trong đó; xóa file ở commit mới không đủ. Góp ý **riêng tư** (DM), không nêu mật khẩu trong nhận xét công khai.
3. **Đọc `compose.yaml`:** tìm chuỗi giống mật khẩu; `depends_on` có `condition: service_healthy`; mỗi service có `healthcheck`.

## Lỗi hay gặp

- Healthcheck tự viết gọi sai cổng hoặc dùng lệnh không có trong image, nên `up --wait` báo `is unhealthy`. Gợi ý `docker inspect --format "{{json .State.Health}}" <container>`.
- `.env.example` chứa đúng mật khẩu thành viên dùng thật. Nhắc đó cũng là lộ mật khẩu.
- `.env` tạo bằng `echo >` trong Windows PowerShell 5.1 (mã hóa UTF-16), Compose báo `unexpected character`. Chỉ cần tạo lại bằng VS Code.
- Mã theo dõi Umami trỏ `localhost:3000`: đúng như bài học, không trừ điểm.

## Góp ý nên tránh

- Đòi đưa lên máy chủ thật, dùng Kubernetes, reverse proxy hay HTTPS: ngoài phạm vi track.
- Đòi multi-stage cho trang tĩnh: không cần.
- Đòi thêm những thứ ngoài rubric (`WEB_PORT`, mục Gỡ lỗi trong README): để dành cho dự án cuối, hoặc chỉ gợi ý.
