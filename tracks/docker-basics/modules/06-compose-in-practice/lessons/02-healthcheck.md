---
uid: 6569d1a5-5dd1-4c0c-9380-d58fe298efef
slug: healthcheck
title: "Healthcheck: chờ đúng lúc database sẵn sàng"
estimatedMinutes: 20
objectives:
  - "Phân biệt container đang chạy và ứng dụng sẵn sàng"
  - "Viết healthcheck cho web, Umami và Postgres"
  - "Dùng depends_on với condition: service_healthy và docker compose up --wait"
prerequisites:
  - docker-basics/compose-in-practice/env-files
authors: [github:TienNHM]
terms: [healthcheck, healthy, start_period, which]
---

# Healthcheck: chờ đúng lúc database sẵn sàng

[Chương 5](../../05-compose/lessons/02-umami-postgres.md#4-thứ-tự-khởi-động) thấy Umami gõ cửa Postgres quá sớm, thất bại, rồi nhờ `restart: on-failure` mà thử lại được. Bài này làm đúng cách: **hỏi thăm sức khỏe** Postgres, chỉ khi nó sẵn sàng mới cho Umami khởi động.

## 1. "Đang chạy" khác "sẵn sàng"

| Câu hỏi | Ai trả lời | Ví dụ Postgres |
| --- | --- | --- |
| Container **đang chạy** chưa? | Docker, nhìn tiến trình | Có, từ giây thứ 0 |
| Ứng dụng **sẵn sàng** nhận việc chưa? | Chỉ ứng dụng biết | Chưa, vài giây sau mới nhận kết nối |

Ví von: nhà hàng **mở cửa** (container chạy) chưa có nghĩa bếp đã **sẵn sàng nấu** (ứng dụng sẵn sàng). `depends_on` dạng ngắn chỉ chờ "mở cửa".

## 2. Healthcheck

**Healthcheck** (*khám sức khỏe*) là một lệnh Docker chạy **định kỳ bên trong container** để hỏi ứng dụng "ổn chưa?". Lệnh trả về mã thoát `0` là ổn, khác `0` là chưa. Container có thêm một trạng thái sức khỏe:

| Trạng thái | Nghĩa |
| --- | --- |
| `starting` | Đang chờ, chưa có kết luận |
| `healthy` | Lệnh kiểm tra thành công: **sẵn sàng** |
| `unhealthy` | Lệnh kiểm tra thất bại liên tiếp nhiều lần |

Mỗi ứng dụng có cách hỏi riêng: Postgres có công cụ `pg_isready` (*is ready*, sẵn sàng chưa); Umami có `/api/heartbeat`; nginx thì tải thử trang chủ.

## 3. compose.yaml có healthcheck

```yaml
services:
  web:
    build: .
    ports:
      - "${WEB_PORT:-8080}:80"
    healthcheck:
      test: ["CMD-SHELL", "wget -qO /dev/null http://localhost/ || exit 1"]
      interval: 5s
      timeout: 3s
      retries: 5

  umami:
    image: ghcr.io/umami-software/umami:3.5.0
    ports:
      - "3000:3000"
    env_file: .env
    environment:
      DATABASE_URL: postgresql://umami:${POSTGRES_PASSWORD}@db:5432/umami
    depends_on:
      db:
        condition: service_healthy
    restart: on-failure
    healthcheck:
      test: ["CMD-SHELL", "curl -fs http://localhost:3000/api/heartbeat || exit 1"]
      interval: 5s
      timeout: 5s
      retries: 20
      start_period: 30s

  db:
    image: postgres:18-alpine
    environment:
      POSTGRES_DB: umami
      POSTGRES_USER: umami
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - umami-db:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U umami -d umami"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  umami-db:
```

**Đọc hiểu** khối `healthcheck`:

- `test`: lệnh kiểm tra. `CMD-SHELL` = chạy chuỗi phía sau bằng shell trong container.
  - `web`: tải trang chủ, bỏ nội dung đi (`/dev/null` là "thùng rác" của Linux), lỗi thì `exit 1`. `localhost` ở đây là **chính container `web`**.
  - `umami`: `curl -fs` (`-f` = *fail*, báo lỗi khi HTTP lỗi; `-s` = *silent*).
  - `db`: `pg_isready` hỏi database `umami` đã nhận kết nối chưa.
- `interval: 5s`, `retries`: cứ 5 giây hỏi một lần; thất bại liên tiếp `retries` lần thì thành `unhealthy`. `start_period: 30s` cho Umami 30 giây đầu "miễn tính" vì lần đầu phải tạo bảng.
- Lệnh kiểm tra phải **có sẵn trong image**: nginx Alpine có `wget`, Umami có `curl`, Postgres có `pg_isready`.

`depends_on` dạng đầy đủ với `condition: service_healthy` (*điều kiện: service đã khỏe*): Compose chỉ khởi động `umami` khi `db` đã **healthy**.

## 4. Chạy với --wait

```bash
docker compose up -d --wait
```

**Đọc hiểu:** `--wait` bảo Compose **chờ tới khi mọi service healthy** rồi mới trả lại terminal. Service nào `unhealthy` hoặc thoát thì lệnh báo lỗi. Lệnh xong mà không lỗi nghĩa là cả hệ thống **thật sự** dùng được.

```bash
docker compose ps
```

```text
SERVICE   STATUS
db        Up 21 seconds (healthy)
umami     Up 16 seconds (healthy)
web       Up 21 seconds (healthy)
```

(Đã bỏ bớt cột.) `umami` bắt đầu **sau** `db` khoảng 5 giây: đúng lúc `db` healthy. `docker compose logs umami` không còn dòng `Can't reach database server`.

![Dòng thời gian khởi động. Ở giây 0, db và web cùng khởi động ở trạng thái starting, còn umami đang chờ db. Khoảng giây 5, db chuyển healthy nhờ pg_isready, lúc đó Compose mới khởi động umami. Umami ở trạng thái starting trong lúc lần đầu tạo bảng, rồi chuyển healthy; khi cả ba đều healthy thì docker compose up --wait kết thúc. Chú thích: không có healthcheck thì umami khởi động ở giây 0 và gõ cửa db quá sớm.](../../../assets/healthcheck-startup.png)

Một service mãi không healthy? Xem các lần kiểm tra gần nhất, đọc phần `Output`:

```bash
docker inspect --format "{{json .State.Health}}" my-site-db-1
```

## 5. Sai lầm thường gặp

- Healthcheck dùng lệnh không có trong image → mãi `unhealthy`. Kiểm tra bằng `docker compose exec web which wget`: `which` (*cái nào*) in đường dẫn chương trình nếu có.
- Healthcheck gọi cổng bên ngoài (`localhost:8080` trong `web`) → mãi `unhealthy`. Gọi cổng ứng dụng nghe **bên trong** (nginx: 80).
- Có healthcheck nhưng `depends_on` vẫn dạng ngắn → vẫn khởi động sớm. Thêm `condition: service_healthy`.

## 6. Ngoài thực tế

Máy chủ thật dùng đúng ý tưởng này: chỉ gửi người dùng tới container đã healthy, và tự thay container `unhealthy`. Trong CI, `docker compose up --wait` là cách phổ biến để "dựng cả hệ thống, chắc chắn nó chạy, rồi mới chạy test".

> **Học tiếp ở track [Docker nâng cao](https://learn.hcmute-dsc.io.vn/tracks/docker-intermediate):** chỉnh `interval`, `timeout`, `retries`, `start_period` và đọc lịch sử Health.

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `container my-site-web-1 is unhealthy` | `docker inspect --format "{{json .State.Health}}" my-site-web-1`, đọc `Output` |
| `dependency failed to start: container my-site-db-1 is unhealthy` | `docker compose logs db`; thường thiếu `POSTGRES_PASSWORD` trong `.env` |
| Lỗi khác, hoặc chưa hiểu vì sao | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Container chạy chưa chắc ứng dụng đã sẵn sàng; healthcheck hỏi chính ứng dụng.
- `depends_on` + `condition: service_healthy` chờ service kia **healthy**.
- `docker compose up -d --wait` chỉ xong khi mọi service healthy.
