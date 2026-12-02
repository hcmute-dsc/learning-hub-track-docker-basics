---
uid: e4abb2a9-31c9-4e93-9a0b-a3c204571764
slug: umami-postgres
title: "Trang web + Umami + Postgres"
estimatedMinutes: 30
objectives:
  - "Chạy ba service cùng nhau: trang web, Umami và Postgres"
  - "Thấy các service gọi nhau bằng tên service, và volume giữ dữ liệu qua down/up"
  - "Hiểu depends_on dạng ngắn và restart: on-failure làm gì"
  - "Gắn mã theo dõi Umami vào trang web và xem lượt truy cập"
prerequisites:
  - docker-basics/compose/compose-basics
authors: [github:TienNHM]
terms: [Umami, depends_on, restart policy]
---

# Trang web + Umami + Postgres

[**Umami**](https://umami.is) là công cụ thống kê lượt xem trang web, mã nguồn mở, lưu dữ liệu vào Postgres. Không viết dòng code backend nào, bạn vẫn có một hệ thống **ba container** như nhiều ứng dụng thật: web, ứng dụng, database.

```mermaid
flowchart LR
  B["Trình duyệt<br/>trên máy bạn"] -- "localhost:8080" --> W["web<br/>nginx + trang của bạn"]
  B -- "localhost:3000" --> U["umami<br/>thống kê"]
  U -- "db:5432<br/>(trong network)" --> D["db<br/>postgres"]
  D --- V[("volume<br/>umami-db")]
```

## 1. compose.yaml ba service

Thay nội dung `my-site/compose.yaml`:

```yaml
services:
  web:
    build: .
    ports:
      - "8080:80"

  umami:
    image: ghcr.io/umami-software/umami:3.5.0
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://umami:matkhau-hoc-tap@db:5432/umami
      APP_SECRET: chuoi-bi-mat-de-hoc
    depends_on:
      - db
    restart: on-failure

  db:
    image: postgres:18-alpine
    environment:
      POSTGRES_DB: umami
      POSTGRES_USER: umami
      POSTGRES_PASSWORD: matkhau-hoc-tap
    volumes:
      - umami-db:/var/lib/postgresql

volumes:
  umami-db:
```

**Mật khẩu đang nằm thẳng trong file**: chỉ chấp nhận được khi học trên máy, với mật khẩu giả. [Chương 6](../../06-compose-in-practice/lessons/01-env-files.md) chuyển chúng ra file `.env` ngoài Git.

## 2. Đọc hiểu

**`umami`:**

- `image`: image có sẵn trên registry GHCR, tag phiên bản cụ thể.
- `environment`: như nhiều `-e`. `DATABASE_URL` có dạng `postgresql://<user>:<mật khẩu>@<máy>:<cổng>/<database>`. **Máy là `db`**, tên service, không phải `localhost` ([chương 4](../../04-volumes-networks/lessons/02-networks.md#5-localhost-trong-container-là-chính-nó): `localhost` trong container là chính nó). `APP_SECRET` là chuỗi bí mật Umami dùng để ký phiên đăng nhập.
- `depends_on: [db]` (*phụ thuộc vào*): khởi động `db` **trước** `umami`.
- `restart: on-failure`: một **restart policy** (*chính sách khởi động lại*): container thoát vì lỗi thì Docker tự chạy lại nó.

**`db`:**

- `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`: lần đầu khởi tạo, Postgres tạo database và user này. Phải **khớp** với `DATABASE_URL`.
- **Không có `ports`**: chỉ Umami cần gọi nó, qua network nội bộ.
- `volumes`: gắn named volume vào thư mục dữ liệu, như `-v` ở [chương 4](../../04-volumes-networks/lessons/01-volumes.md). Khối `volumes:` cuối file khai báo volume đó; tên thật là `my-site_umami-db`.

## 3. Chạy

```bash
docker compose up -d
```

Lần đầu mất một lúc để tải image. Chờ khoảng 30 giây rồi:

```bash
docker compose ps
```

```text
NAME              IMAGE                                SERVICE   STATUS          PORTS
my-site-db-1      postgres:18-alpine                   db        Up 25 seconds   5432/tcp
my-site-umami-1   ghcr.io/umami-software/umami:3.5.0   umami     Up 24 seconds   0.0.0.0:3000->3000/tcp
my-site-web-1     my-site-web                          web       Up 25 seconds   0.0.0.0:8080->80/tcp
```

**Đọc hiểu:** cột `PORTS` của `db` **không có** mũi tên `->`: cổng chỉ mở trong network. Kiểm tra Umami:

```powershell os=windows
curl.exe http://localhost:3000/api/heartbeat
```

```bash os=macos,linux
curl http://localhost:3000/api/heartbeat
```

```text
{"ok":true}
```

`/api/heartbeat` (*nhịp tim*) là đường dẫn Umami dùng để báo "tôi còn sống".

## 4. Thứ tự khởi động

`docker compose logs umami` rất có thể có một dòng `Can't reach database server`, rồi sau đó `Database connection successful`. Lý do: `depends_on` dạng ngắn chỉ chờ **container** `db` chạy, không chờ Postgres **sẵn sàng nhận kết nối**; Umami gõ cửa quá sớm, thoát vì lỗi, rồi `restart: on-failure` chạy lại nó và lần sau thành công. Chạy được nhưng chưa đẹp; [chương 6](../../06-compose-in-practice/lessons/02-healthcheck.md) dùng `healthcheck` để Umami chờ đúng lúc.

## 5. Gọi nhau bằng tên service

Từ trong container `web`, gọi Umami:

```bash
docker compose exec web wget -qO- http://umami:3000/api/heartbeat
```

**Đọc hiểu:** `docker compose exec web …` giống `docker exec`, gọi theo tên service. `wget -qO-` tải trang và in ra màn hình. In ra `{"ok":true}` nghĩa là từ trong `web`, tên `umami` dẫn tới đúng container Umami.

## 6. Gắn Umami vào trang web

1. Mở <http://localhost:3000>, đăng nhập `admin` / `umami`. **Đổi mật khẩu ngay** (Settings → Profile).
2. **Settings → Websites → Add website**: tên `My site`, domain `localhost`.
3. Mở website vừa tạo, tìm **Tracking code** (mã theo dõi). Tên nút có thể khác một chút giữa các phiên bản.
4. Dán dòng đó vào trong `<head>` của `site/index.html`, rồi `docker compose up -d --build`.
5. Mở <http://localhost:8080> vài lần, xem trang thống kê trong Umami: số lượt xem tăng.

Mã theo dõi có dạng:

```html
<script defer src="http://localhost:3000/script.js" data-website-id="<id-website-của-bạn>"></script>
```

**Đọc hiểu:** trình duyệt tải `script.js` từ Umami, script gửi một lượt xem về Umami. Vì địa chỉ là `localhost:3000`, chỉ đếm được khi xem trên **chính máy bạn**.

## 7. Dừng và dữ liệu

```bash
docker compose down
docker compose up -d
```

**Đọc hiểu:** `down` xóa container và network, **giữ volume**. `up` lại: mật khẩu mới, website và lượt xem vẫn còn. `docker compose down -v` thì xóa **luôn volume**, mất hết dữ liệu Umami.

## 8. Sai lầm thường gặp

- `DATABASE_URL` dùng `localhost:5432` → `Can't reach database server` mãi. Dùng tên service `db`.
- Mật khẩu trong `DATABASE_URL` khác `POSTGRES_PASSWORD` → `password authentication failed`.
- `down -v` khi chỉ muốn tắt → mất hết dữ liệu. Dùng `down`.

## 9. Ngoài thực tế

"Ứng dụng + database + volume" trong một `compose.yaml` là cấu trúc của hầu hết dự án, chỉ khác Umami được thay bằng API Node, Java hay Python. Vào nhóm mới, việc đầu tiên thường là đọc `compose.yaml` để biết hệ thống có những phần nào.

## 10. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `umami` ở trạng thái `Restarting` mãi | `docker compose logs umami`; so `DATABASE_URL` với service `db` |
| `password authentication failed for user "umami"` | Mật khẩu đổi sau khi volume đã tạo: đặt lại mật khẩu cũ, hoặc `docker compose down -v` rồi `up -d` |
| `port is already allocated` cho 3000 hoặc 8080 | Đổi số bên trái trong `ports`, ví dụ `"3001:3000"` |
| Lỗi khác, hoặc chưa hiểu vì sao | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Một `compose.yaml` mô tả ba service; `docker compose up -d` dựng cả hệ thống.
- Service gọi nhau bằng tên service (`db:5432`); database không cần `ports`.
- `depends_on` dạng ngắn không chờ ứng dụng sẵn sàng; `restart: on-failure` chạy lại khi lỗi.
