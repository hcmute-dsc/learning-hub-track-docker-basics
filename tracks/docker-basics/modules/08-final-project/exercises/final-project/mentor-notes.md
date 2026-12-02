## Khi review bài này

Làm theo thứ tự, ghi điểm cho từng tiêu chí của rubric:

1. **Đọc README như người lạ.** Chỉ dùng những gì README ghi. Thiếu bước tạo `.env` hay sai lệnh là trừ ở tiêu chí README, kể cả khi bạn tự đoán ra được.
2. **Clone mới và chạy:** `cp .env.example .env`, `docker compose up -d --wait`, `docker compose ps`. Cả ba service `web`, `umami`, `db` phải healthy. Mở các trang trong README.
3. **Bí mật:** đọc `compose.yaml`, `.env.example` tìm chuỗi giống mật khẩu thật; `git log --all --oneline -- .env` không in gì.
4. **GHCR:** `docker logout ghcr.io` rồi `docker pull` image trong README, chạy thử với cổng ghi trong README. Gặp `no matching manifest for linux/amd64` thì thành viên dùng Mac chip Apple và chỉ push bản arm64: hướng dẫn build lại bằng `docker build --platform linux/amd64 -t <image>:<tag-mới> .` rồi push (hộp Mac chip Apple ở chương 7, bài [Phiên bản, digest và pull](../../../07-registry/lessons/02-versions-and-pull.md#3-pull-trên-một-máy-khác)). Mentor dùng Mac chip Apple thì kiểm tra ngược lại: `docker pull --platform linux/amd64 <image>` phải được.
5. **PR:** có review của bạn khác với nhận xét cụ thể, và thành viên đã trả lời hoặc sửa.
6. Xong thì `docker compose down -v` và xóa image đã pull.

## Điểm cộng

Có service `hello` (hello-go của [chương 3](../../../03-smaller-images/lessons/01-multi-stage.md#2-chuẩn-bị-ứng-dụng)): ghi nhận trong nhận xét nếu Dockerfile multi-stage và `docker compose exec hello whoami` in `app`. Không cộng vào rubric, không trừ điểm nếu thiếu. Nếu có, service này cũng nên có healthcheck, nhưng thiếu thì chỉ gợi ý.

## Lỗi hay gặp

- Thiếu file trong Git (thường là CSS, ảnh): chạy trên máy thành viên được, bản clone thì không. Gợi ý tự kiểm tra trên bản clone mới.
- Service mãi `unhealthy`: healthcheck gọi cổng bên ngoài thay vì cổng bên trong. Gợi ý `docker inspect --format "{{json .State.Health}}" <container>`.
- Package GHCR còn private nên `pull` báo `denied`.
- Push lại nhiều lần cùng một tag `1.0.0`, nên tag bị ghi đè. Nhắc tăng số theo semver.
- Mã theo dõi Umami trỏ `localhost:3000`: đúng như bài học, không trừ điểm.
- Lộ bí mật trong lịch sử: góp ý **riêng tư**, hướng dẫn đổi mọi mật khẩu, thu hồi token. Không nêu giá trị bí mật trong nhận xét công khai.

## Góp ý nên tránh

- Đòi deploy lên máy chủ thật, Kubernetes, reverse proxy, HTTPS, CI hay image nhiều nền tảng: ngoài phạm vi track (có ở track Docker nâng cao).
- Đòi multi-stage hay user không phải root cho image nginx của trang tĩnh: không cần.
- Chấm thiết kế giao diện.

## Khi nhận xét

Nêu ít nhất một điểm làm tốt và một điểm nên sửa, gắn với tiêu chí cụ thể. Bài chưa đạt: ghi rõ tiêu chí nào và cách kiểm tra lại, để thành viên sửa và nộp lại.
