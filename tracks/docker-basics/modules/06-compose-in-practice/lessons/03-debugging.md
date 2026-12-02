---
uid: a3c07b46-4c6f-4cf7-80ca-d4062cb60ea8
slug: compose-debugging
title: "Gỡ lỗi Compose: trùng cổng, sai biến, crash loop"
estimatedMinutes: 20
objectives:
  - "Làm theo một quy trình 4 bước để tìm nguyên nhân khi stack không chạy"
  - "Nhận ra và sửa: trùng cổng, thiếu hoặc sai biến môi trường, crash loop do sai mật khẩu"
  - "Đọc trạng thái Exited, Restarting và exit code"
prerequisites:
  - docker-basics/compose-in-practice/healthcheck
authors: [github:TienNHM]
terms: [crash loop, exit code]
---

# Gỡ lỗi Compose: trùng cổng, sai biến, crash loop

Bài này **cố tình tạo ra** ba lỗi hay gặp để bạn thấy tận mắt, đọc thông báo, rồi sửa. Dùng `compose.yaml` có healthcheck của [bài trước](02-healthcheck.md#3-composeyaml-có-healthcheck).

## 1. Quy trình 4 bước

Khi stack không chạy, đừng sửa lung tung. Đi đúng thứ tự, mỗi lần **chỉ sửa một thứ** rồi chạy lại `docker compose up -d --wait`:

| Bước | Lệnh | Trả lời câu hỏi |
| --- | --- | --- |
| 1 | `docker compose ps -a` | **Cái gì** hỏng? (`-a` để thấy cả service đã thoát) |
| 2 | `docker compose logs <service>` | **Vì sao** hỏng? |
| 3 | `docker compose config` | Compose có hiểu **đúng** file và biến không? |
| 4 | `docker compose exec <service> sh` | Từ **bên trong**, mọi thứ trông thế nào? |

Đọc trạng thái trong cột `STATUS`:

| Trạng thái | Nghĩa |
| --- | --- |
| `Up 2 minutes (healthy)` | Chạy và sẵn sàng |
| `Up 3 minutes (unhealthy)` | Chạy nhưng healthcheck thất bại |
| `Exited (1) 5 seconds ago` | Đã thoát. Số trong ngoặc là **exit code** (*mã thoát*): `0` là bình thường, khác `0` là lỗi |
| `Restarting (1) 3 seconds ago` | Thoát rồi chạy lại liên tục: **crash loop** ([mục 4](#4-lỗi-3-crash-loop-vì-sai-mật-khẩu)) |

## 2. Lỗi 1: trùng cổng

Giả lập một chương trình khác đang giữ cổng 8080:

```bash
docker compose down
docker run -d --name chiem-cong -p 8080:80 nginx:1.30-alpine
docker compose up -d --wait
```

```text
Error response from daemon: failed to set up container networking: driver failed programming external connectivity on endpoint my-site-web-1 (…): Bind for 0.0.0.0:8080 failed: port is already allocated
```

**Đọc hiểu:** phần quan trọng ở **cuối**: `port is already allocated`, cổng 8080 đã có người dùng. Tìm ai đang giữ:

```bash
docker ps --filter publish=8080
```

**Đọc hiểu:** `--filter publish=8080` (*lọc*) chỉ hiện container đang mở cổng 8080: thấy `chiem-cong`. Không thấy gì thì đó là một chương trình trên máy bạn (tab **Chuẩn bị máy**, [mục 1](../../../docs/setup.md#1-chuẩn-bị-chung)).

**Sửa:** tắt thứ đang giữ cổng (`docker rm -f chiem-cong`), hoặc thêm `WEB_PORT=8081` vào `.env` ([bài 1](01-env-files.md)) rồi mở `localhost:8081`. Xong thì dọn: `docker rm -f chiem-cong`, bỏ dòng `WEB_PORT`, `docker compose up -d --wait`.

## 3. Lỗi 2: thiếu hoặc sai biến môi trường

Đổi tên `.env` thành `.env.bak` (trong VS Code, hoặc `mv .env .env.bak`), rồi:

```bash
docker compose up -d
```

```text
level=warning msg="The \"POSTGRES_PASSWORD\" variable is not set. Defaulting to a blank string."
env file …/my-site/.env not found: …
```

**Đọc hiểu:** dòng đầu chỉ là **cảnh báo** (warning): `${POSTGRES_PASSWORD}` bị thay bằng chuỗi rỗng. Dòng sau là **lỗi**: `env_file: .env` không tìm thấy file, Compose dừng.

Khó thấy hơn: `.env` có nhưng **gõ sai tên biến** (`POSTGRES_PASWORD`), chỉ có cảnh báo. Bước 3 bắt được ngay: `docker compose config` cho thấy `postgresql://umami:@db:5432/umami`, chỗ mật khẩu **trống**.

**Sửa:** đổi tên lại `.env`, kiểm tra tên biến khớp từng chữ giữa `.env` và `compose.yaml`.

## 4. Lỗi 3: crash loop vì sai mật khẩu

Đổi `POSTGRES_PASSWORD` trong `.env` sang giá trị khác, `docker compose up -d`, chờ khoảng 40 giây rồi `docker compose ps -a`: `db` vẫn `healthy`, còn `umami` là `Restarting (1)`. Log của Umami lặp đi lặp lại một dòng:

```text
umami-1  | Raw query failed. Code: `28P01`. Message: `password authentication failed for user "umami"`
```

**Đọc hiểu:** Umami kết nối, bị từ chối, thoát với exit code `1`, `restart: on-failure` chạy lại nó, lại bị từ chối… Đó là **crash loop** (*vòng lặp sập*); đọc **một** dòng lặp lại là biết nguyên nhân: volume vẫn giữ mật khẩu cũ (Postgres chỉ đặt mật khẩu lần đầu), còn Umami dùng mật khẩu mới.

**Sửa:** trả lại mật khẩu cũ trong `.env`; hoặc, nếu dữ liệu không quan trọng, `docker compose down -v` rồi `up -d --wait`.

## 5. Bảng tra nhanh

| Triệu chứng | Xem ở đâu | Nguyên nhân hay gặp |
| --- | --- | --- |
| `port is already allocated` | `docker ps --filter publish=<cổng>` | Container hoặc chương trình khác giữ cổng |
| `variable is not set` | `.env`, `docker compose config` | Thiếu `.env`, sai tên biến |
| `env file … not found` | thư mục project | Chưa `cp .env.example .env` |
| Service `Restarting (1)` | `docker compose logs <service>` | Crash loop: sai mật khẩu, sai `DATABASE_URL` |
| `unhealthy` | `docker inspect --format "{{json .State.Health}}" <container>` | Lệnh healthcheck sai, sai cổng bên trong |

## 6. Sai lầm thường gặp

- `docker compose down -v` mỗi khi có lỗi → mất sạch dữ liệu. Chỉ dùng khi đã hiểu lỗi do volume.
- Đọc log từ trên xuống, dừng ở cảnh báo đầu tiên → đọc từ **dưới lên**, tìm dòng `error`, `failed` cuối cùng.

## 7. Ngoài thực tế

Khi hỏi đồng nghiệp hay mở issue, người có kinh nghiệm luôn gửi kèm kết quả của quy trình 4 bước: trạng thái, vài chục dòng log cuối (đã che mật khẩu), phiên bản (`docker compose version`). Người nhận đọc là hiểu, không phải hỏi lại; hỏi mentor cũng nên như vậy.

> **Học tiếp ở track [Docker nâng cao](https://learn.hcmute-dsc.io.vn/tracks/docker-intermediate):** ca khó "healthy mà trình duyệt không vào được".

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| Làm xong các lỗi thử mà stack vẫn không lên | `docker rm -f chiem-cong`; so `.env` với `.env.example`. Không nhớ mật khẩu cũ: `docker compose down -v` rồi `up -d --wait` |
| Lỗi khác, hoặc chưa hiểu vì sao | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)), kèm `ps -a` và log **đã che mật khẩu** |

## Tóm tắt

- Quy trình: `ps -a` → `logs` → `config` → `exec`; mỗi lần sửa một thứ.
- `variable is not set` là cảnh báo dễ bỏ qua; `docker compose config` cho thấy giá trị thật.
- `Restarting (1)` là crash loop; đọc một dòng log lặp lại là ra nguyên nhân.
