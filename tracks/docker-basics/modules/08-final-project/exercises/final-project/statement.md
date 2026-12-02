Đánh bóng repo trang web + Umami + Postgres của chương 5–7 để người lạ clone về là chạy được, đưa image trang web lên GHCR, và nộp qua pull request. Làm theo bài [Hướng dẫn dự án cuối](../../lessons/01-project-guide.md) và bài [Nộp qua pull request](../../lessons/02-review-workflow.md).

## Yêu cầu

Đủ mọi dòng trong bảng ở [mục 1 của bài "Hướng dẫn dự án cuối"](../../lessons/01-project-guide.md#1-bài-nộp-cần-có):

- `compose.yaml` chạy 3 service `web`, `umami`, `db`; mọi image có tag cụ thể;
- `db` có named volume, không mở `ports`;
- bí mật trong `.env` ngoài Git, có `.env.example`; `.dockerignore` có `.git` và `.env`;
- healthcheck cho `web`, `umami`, `db`; `umami` chờ `db` bằng `condition: service_healthy`;
- image trang web có trên GHCR, tag semver, package public, chạy được trên máy Intel/AMD (dùng Mac chip Apple thì build với `--platform linux/amd64`, xem hộp Mac chip Apple ở bài [Phiên bản, digest và pull](../../../07-registry/lessons/02-versions-and-pull.md#3-pull-trên-một-máy-khác));
- README đủ 5 mục.

**Điểm cộng (không bắt buộc, không trừ điểm nếu thiếu):** thêm service `hello` từ ứng dụng `hello-go` của [chương 3](../../../03-smaller-images/lessons/01-multi-stage.md#2-chuẩn-bị-ứng-dụng), Dockerfile multi-stage, chạy bằng user không phải root.

## Nộp bài

1. Làm trên nhánh `final-project`, mở pull request vào `main` của repo bạn.
2. Nhờ một bạn cùng track review (bài tập [Review dự án của bạn khác](../peer-review/statement.md)), và trả lời các góp ý.
3. Dán **link pull request** vào ô nộp bài.

Trong mô tả PR, thêm mục **Bằng chứng**:

- output `docker compose ps` trên bản clone mới, mọi service `healthy` (dán dạng text);
- link package trên GHCR;
- link tới bình luận review của bạn khác.

**Không dán token, mật khẩu hay nội dung `.env`** ở bất kỳ đâu. Ngại để repo public, chưa tìm được người review, hay lỡ commit bí mật: **nhắn riêng** mentor, sẽ có cách khác.

## Tiêu chí chấm

Mentor clone repo, làm đúng theo README, rồi chấm theo rubric 100 điểm:

| Tiêu chí | Điểm | Đạt khi |
| --- | --- | --- |
| Chạy được | 30 | Clone mới, tạo `.env` từ mẫu, `up -d --wait` là cả ba service healthy |
| Bí mật | 20 | Không có bí mật trong Git hay lịch sử Git |
| Compose | 15 | Healthcheck, `service_healthy`, named volume, database không mở cổng, tag cụ thể |
| Registry | 15 | Image public trên GHCR, tag semver, chạy được trên máy Intel/AMD khi chưa đăng nhập |
| README | 15 | Người lạ làm theo được, có sơ đồ và mục gỡ lỗi |
| Quy trình nhóm | 5 | Nộp bằng PR, có review của bạn khác, đã phản hồi |
