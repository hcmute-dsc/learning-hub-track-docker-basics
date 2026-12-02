---
uid: d72fb58b-0094-43c1-8758-1afbb01fdb31
slug: compose-basics
title: "compose.yaml đầu tiên"
estimatedMinutes: 30
objectives:
  - "Giải thích Docker Compose làm thay bạn những việc gì"
  - "Đọc và viết compose.yaml có một service build từ Dockerfile"
  - "Dùng docker compose up, ps, logs, down, và bind mount để sửa trang là thấy ngay"
prerequisites:
  - docker-basics/dockerfile/first-dockerfile
  - docker-basics/volumes-networks/networks
authors: [github:TienNHM]
terms: [Compose, compose.yaml, YAML, service, up, down]
---

# compose.yaml đầu tiên

[Chương 4](../../04-volumes-networks/lessons/02-networks.md) chạy hai container nói chuyện với nhau đã cần cả chục lệnh, phải gõ đúng thứ tự, đúng từng cờ. **Docker Compose** (*compose* = soạn, sắp xếp, như soạn nhạc cho cả dàn nhạc) gom hết vào một file.

## 1. Compose làm gì cho bạn

Compose **không làm được gì mà lệnh `docker` không làm được**. Nó đọc một file mô tả, rồi tự gõ thay bạn những lệnh của chương 1–4:

| Bạn viết trong `compose.yaml` | Compose tự làm thay |
| --- | --- |
| danh sách `services` | tạo **một network chung** (`docker network create`) |
| tên service (`web`, `db`) | dùng làm **tên máy** trong network (`--name`, `--network`) |
| `build: .` | build image (`docker build`) |
| `ports`, `environment`, `volumes` | `-p`, `-e`, `-v` |

Ví von: chương 1–4 bạn **tự gọi từng nhạc công** vào chơi. Với Compose, bạn viết **bản tổng phổ**, nhạc trưởng Compose đọc và điều khiển cả dàn.

![Bên trái là file compose.yaml khai báo ba service web, umami, db và volume umami-db. Mũi tên up dẫn sang một network my-site_default do Compose tự tạo, trong đó web mở localhost:8080, umami mở localhost:3000 và gọi db bằng tên db:5432, db không mở cổng và gắn volume umami-db. Mũi tên down quay lại: down xóa container và network nhưng volume vẫn còn, down -v xóa luôn volume.](../../../assets/compose-overview.png)

## 2. YAML trong 1 phút

`compose.yaml` viết bằng **YAML** (đọc là "dem-mồ"), một định dạng file cấu hình. Ba luật đủ dùng:

```yaml
ten: gia-tri            # cặp khóa: giá trị
cha:
  con: gia-tri          # thụt lề 2 dấu cách = nằm trong "cha"
danh-sach:
  - muc-mot             # gạch đầu dòng = một phần tử của danh sách
```

**Đọc hiểu:** sau dấu `:` phải có một dấu cách. Thụt lề **bằng dấu cách, không dùng phím Tab**, các dòng cùng cấp thụt bằng nhau. `#` mở đầu chú thích.

## 3. Một service

Ở thư mục `my-site` (cạnh `Dockerfile` của [chương 2](../../02-dockerfile/lessons/01-first-dockerfile.md)), tạo file `compose.yaml`:

```yaml
services:
  web:
    build: .
    ports:
      - "8080:80"
```

**Đọc hiểu:**

- `services`: các thành phần của ứng dụng. Mỗi mục là một **service** (*dịch vụ*), chạy thành một container. `web` là tên service, cũng là **tên máy** trong network.
- `build: .`: build image từ `Dockerfile` trong thư mục hiện tại. Dùng image có sẵn thì ghi `image: nginx:1.30-alpine` thay cho `build`.
- `ports`: giống `-p 8080:80`. Để trong **dấu nháy kép** cho YAML khỏi hiểu nhầm.

## 4. Các lệnh

```bash
docker compose up -d
```

**Đọc hiểu:** `up` (*dựng lên*): build image nếu chưa có, tạo network, tạo và chạy mọi service. `-d` chạy nền. Output:

```text
 Network my-site_default  Created
 Container my-site-web-1  Started
```

Tên đặt theo **tên thư mục** (`my-site`, gọi là tên project): network `my-site_default`, container `my-site-web-1`. Mở <http://localhost:8080>: trang của bạn.

```bash
docker compose ps
docker compose logs -f web
docker compose down
```

**Đọc hiểu:**

- `ps`, `logs`: như `docker ps`, `docker logs`, nhưng chỉ cho project này, gọi bằng **tên service**. `-f` theo dõi liên tục, Ctrl+C để thoát.
- `down` (*hạ xuống*): dừng và xóa **container và network**. Image và volume vẫn giữ.

Gặp `docker-compose` (có gạch nối) trên mạng: đó là bản cũ, ý nghĩa giống nhau.

## 5. Sửa code thì sao?

**Cách 1: build lại.** Sửa `site/index.html` rồi:

```bash
docker compose up -d --build
```

**Đọc hiểu:** `--build` build lại image rồi thay container cũ bằng container mới. Không có `--build`, Compose dùng lại image cũ và trang **không đổi**.

**Cách 2: bind mount, sửa là thấy ngay.** [Chương 4](../../04-volumes-networks/lessons/01-volumes.md#4-bind-mount-sửa-trang-web-thấy-ngay) đã gắn thư mục trang web vào nginx bằng bind mount. Trong Compose, viết cùng ý đó ở khóa `volumes`:

```yaml
services:
  web:
    build: .
    ports:
      - "8080:80"
    volumes:
      - ./site:/usr/share/nginx/html
```

```bash
docker compose up -d
```

**Đọc hiểu:** `./site:/usr/share/nginx/html` = thư mục `site` cạnh `compose.yaml` (bên trái) hiện ra ở thư mục trang web của nginx (bên phải). Giờ sửa `site/index.html`, lưu, F5 trình duyệt là thấy, **không cần build lại**.

Bind mount chỉ dùng khi code trên máy: file nằm trên máy bạn, **không** nằm trong image. Trước khi đưa image lên registry ([chương 7](../../07-registry/lessons/01-push-to-ghcr.md)) vẫn phải build lại. Các bài sau bỏ dòng `volumes` này cho gọn; muốn thì thêm lại.

> **Học tiếp:** Compose Watch (tự đồng bộ code vào container) ở track [Docker nâng cao](https://learn.hcmute-dsc.io.vn/tracks/docker-intermediate).

## 6. Sai lầm thường gặp

- Thụt lề bằng Tab hoặc lệch một dấu cách → lỗi `did not find expected key`. Dùng dấu cách, đều nhau.
- Sửa code, không có bind mount, quên `--build` → trang không đổi.
- Nghĩ `down` xóa dữ liệu → `down` giữ volume; chỉ `down -v` mới xóa.

## 7. Ngoài thực tế

Gần như mọi repo nhiều thành phần đều có `compose.yaml` ở gốc, được review trong pull request như code: người mới clone về, `docker compose up` là có cả hệ thống. Compose dùng chủ yếu trên một máy (dev, test); hệ thống nhiều máy chủ dùng công cụ khác như Kubernetes.

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `no configuration file provided: not found` | `cd` vào thư mục có `compose.yaml` |
| `did not find expected key` (kèm số dòng) | Xem dòng được báo; `docker compose config` kiểm tra file mà không chạy gì |
| `port is already allocated` | Container `my-site` của [chương 2](../../02-dockerfile/lessons/01-first-dockerfile.md) còn chạy: `docker rm -f my-site` |
| Lỗi khác, hoặc chưa hiểu vì sao | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Compose đọc `compose.yaml` và tự làm những việc bạn đã gõ tay ở chương 1–4.
- `up -d` dựng, `ps` xem, `logs` đọc log, `down` gỡ.
- Sửa code: `up -d --build`, hoặc bind mount `./site:/usr/share/nginx/html` để sửa là thấy ngay.
