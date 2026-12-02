Hoàn thiện repo trang web của bạn để **người khác clone về là chạy được** cả trang web, Umami và Postgres, và không lộ mật khẩu nào.

Làm tiếp trên repo của [bài dự án chương 2](../../../02-dockerfile/exercises/dockerize-site/statement.md), dùng `compose.yaml` của bài [Healthcheck](../../lessons/02-healthcheck.md#3-composeyaml-có-healthcheck).

## Yêu cầu

1. Repo có:

   ```text
   my-site/
   ├── site/
   ├── Dockerfile
   ├── .dockerignore      # có .git và .env
   ├── compose.yaml       # không có mật khẩu
   ├── .env.example       # tên biến, giá trị giả
   ├── .gitignore         # có .env
   └── README.md          # mục "Chạy trên máy"
   ```

2. `compose.yaml`: mật khẩu lấy từ `.env` bằng `${...}` và `env_file`; healthcheck cho cả ba service; `umami` dùng `depends_on` với `condition: service_healthy`.
3. `.env` **chưa từng** được commit (kể cả ở commit cũ).
4. README có mục **Chạy trên máy**: các lệnh từ `git clone` tới `docker compose up -d --wait`, có bước `cp .env.example .env` (PowerShell: `Copy-Item .env.example .env`).

## Tự kiểm tra trước khi nộp

Làm trên một thư mục **mới clone**, để chắc chắn không phụ thuộc file chỉ có trên máy bạn:

```bash
git clone https://github.com/<tài-khoản>/<repo>.git kiem-tra
cd kiem-tra
cp .env.example .env
docker compose up -d --wait
docker compose ps
git log --all --oneline -- .env
docker compose down -v
```

`up -d --wait` phải xong không lỗi, `ps` thấy cả ba service `healthy`. Lệnh `git log --all --oneline -- .env` phải **không in gì**: chưa có commit nào từng chứa `.env`. Nếu có, nhắn mentor để được hướng dẫn: cần đổi mọi mật khẩu từng nằm trong đó.

## Nộp bài

Dán link repo GitHub public (hoặc link pull request). Ngại để repo public, hoặc lỡ commit mật khẩu và chưa biết xử lý: **nhắn riêng** mentor, không sao cả.

## Tiêu chí chấm

| Tiêu chí | Đạt khi |
| --- | --- |
| Chạy được (3) | Clone mới, làm theo README, `up -d --wait` là cả ba healthy |
| Bí mật (3) | `compose.yaml` không có mật khẩu; `.env` trong `.gitignore` và `.dockerignore`; lịch sử Git không có `.env` |
| Healthcheck và thứ tự (2) | Đủ healthcheck, `condition: service_healthy` |
