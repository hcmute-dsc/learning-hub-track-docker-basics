---
uid: 2e831257-9a9c-41ae-a4d6-8d80624240f2
slug: volumes
title: "Volume: dữ liệu sống sót khi xóa container"
estimatedMinutes: 30
objectives:
  - "Giải thích vì sao dữ liệu trong container mất khi xóa container"
  - "Chạy Postgres với named volume và kiểm tra dữ liệu còn sau khi tạo lại container"
  - "Dùng bind mount để sửa trang web trên máy và thấy ngay trong container"
prerequisites:
  - docker-basics/dockerfile/layers-cache
authors: [github:TienNHM]
terms: [volume, mount, anonymous volume, named volume, bind mount, persist]
---

# Volume: dữ liệu sống sót khi xóa container

Trang web tĩnh nằm trọn trong image. **Database** thì khác: dữ liệu sinh ra **trong lúc chạy**, và không được mất mỗi lần tạo lại container. Bài này dùng **Postgres** (PostgreSQL), một database phổ biến, qua image `postgres:18-alpine`. Phần cuối bài dùng lại trang web `my-site` của [chương 2](../../02-dockerfile/lessons/01-first-dockerfile.md).

## 1. Thử: không có volume

Nhớ lại [chương 2](../../02-dockerfile/lessons/02-layers-cache.md#1-image-là-một-chồng-layer): file container tạo ra nằm ở **lớp ghi** riêng, mất khi `docker rm`. Thử với Postgres:

```bash
docker run -d --name db -e POSTGRES_PASSWORD=matkhau postgres:18-alpine
```

**Đọc hiểu:** image `postgres` **bắt buộc** có biến môi trường `POSTGRES_PASSWORD` ([chương 1](../../01-images-containers/lessons/03-container-lifecycle.md#4-biến-môi-trường--e), `-e`): mật khẩu của tài khoản quản trị `postgres`. Không có `-p` vì ta chỉ làm việc qua `docker exec`.

Chờ khoảng 5 giây cho Postgres khởi động, rồi tạo bảng và thêm một dòng:

```bash
docker exec db psql -U postgres -c "CREATE TABLE notes (id serial PRIMARY KEY, body text); INSERT INTO notes (body) VALUES ('Xin chao Docker');"
```

```text
CREATE TABLE
INSERT 0 1
```

**Đọc hiểu:** `psql` là công cụ dòng lệnh của Postgres, có sẵn trong image. `-U postgres` = *user* postgres. `-c "…"` chạy câu SQL: tạo bảng `notes` rồi thêm một dòng. Không cần biết SQL, chỉ cần biết đây là "ghi dữ liệu".

Xóa container, chạy lại y hệt, tìm dữ liệu:

```bash
docker rm -f db
docker run -d --name db -e POSTGRES_PASSWORD=matkhau postgres:18-alpine
docker exec db psql -U postgres -c "SELECT * FROM notes;"
```

```text
ERROR:  relation "notes" does not exist
```

**Mất.** (Gặp `the database system is starting up` thì chờ vài giây rồi chạy lại lệnh `exec`.)

Thật ra image `postgres` tự tạo một **anonymous volume** (*volume vô danh*, tên là một chuỗi mã) cho mỗi container mới, nên bảng cũ nằm trong một volume mà container mới không dùng tới và không ai tìm lại được. Dọn chúng: `docker rm -f -v db` xóa container kèm volume vô danh của nó, rồi `docker volume prune` (gõ `y` khi được hỏi) xóa các volume vô danh không còn container nào dùng.

## 2. Volume: ổ đĩa rời cắm vào container

**Volume** là một vùng lưu trữ do Docker quản lý, nằm **ngoài** container. Ví von: một **ổ cứng rời** (USB). Bạn **mount** (*gắn*, như cắm USB) nó vào một thư mục trong container; mọi thứ ghi vào thư mục đó thật ra ghi lên ổ rời. Vứt container đi, ổ rời vẫn còn, cắm vào container mới là có lại dữ liệu.

![Sơ đồ volume như ổ cứng rời. Bên trái, container db lần 1 bị gạch chéo sau docker rm -f db, container và lớp ghi của nó mất. Ở giữa là volume pgdata chứa bảng notes, nằm ngoài container nên vẫn còn. Bên phải, container db lần 2 mới tạo được mount lại volume pgdata vào /var/lib/postgresql bằng -v pgdata:/var/lib/postgresql, và SELECT trên bảng notes thấy dữ liệu còn nguyên. Chú thích cuối hình: không gắn volume có tên thì mỗi container mới nhận một chỗ chứa mới, trống, và dữ liệu cũ bị bỏ rơi.](../../../assets/volume-drive.png)

| | Lớp ghi của container | Volume |
| --- | --- | --- |
| Nằm ở đâu | Trong container | Ngoài container, Docker quản lý |
| Xóa container thì | **Mất** | **Còn** |
| Dùng cho | File tạm, log | Dữ liệu cần **persist** (*tồn tại lâu dài*): database, file người dùng tải lên |

## 3. Làm lại với named volume

```bash
docker volume create pgdata
docker run -d --name db -e POSTGRES_PASSWORD=matkhau -v pgdata:/var/lib/postgresql postgres:18-alpine
```

**Đọc hiểu:**

- `docker volume create pgdata`: tạo một **named volume** (*volume có tên*) tên `pgdata`.
- `-v pgdata:/var/lib/postgresql`: `-v` = *volume*, mount volume `pgdata` vào thư mục `/var/lib/postgresql` trong container. Dạng chung: `-v tên-volume:đường-dẫn-trong-container`.
- Đó là nơi Postgres 18 lưu dữ liệu, ghi trên trang Docker Hub của image.

Làm lại thí nghiệm (chờ 5 giây sau lệnh `run` rồi mới `exec`):

```bash
docker exec db psql -U postgres -c "CREATE TABLE notes (id serial PRIMARY KEY, body text); INSERT INTO notes (body) VALUES ('Xin chao Docker');"
docker rm -f db
docker run -d --name db -e POSTGRES_PASSWORD=matkhau -v pgdata:/var/lib/postgresql postgres:18-alpine
docker exec db psql -U postgres -c "SELECT * FROM notes;"
```

```text
 id |      body
----+-----------------
  1 | Xin chao Docker
(1 row)
```

**Còn nguyên.** Container `db` thứ hai là container mới hoàn toàn, nhưng nó cắm lại đúng ổ `pgdata`.

Xem các volume bằng `docker volume ls`. `docker volume rm pgdata` xóa **vĩnh viễn** (chưa làm bây giờ, [bài sau](02-networks.md) dùng tiếp).

**Một điều hay gây lỗi:** Postgres chỉ đặt mật khẩu **lần đầu** nó khởi tạo một volume trống. Đổi `POSTGRES_PASSWORD` mà dùng lại volume cũ thì mật khẩu **vẫn là mật khẩu cũ**. [Chương 6](../../06-compose-in-practice/lessons/01-env-files.md#5-bắt-đầu-lại-sạch-sẽ) gặp lại lỗi này.

## 4. Bind mount: sửa trang web, thấy ngay

Ở [chương 2](../../02-dockerfile/lessons/01-first-dockerfile.md#6-sửa-trang-thì-build-lại), mỗi lần sửa trang web phải build lại image. Khi đang sửa liên tục, có cách nhanh hơn: `-v` nhận **đường dẫn trên máy bạn** thay cho tên volume. Kiểu này gọi là **bind mount** (*bind* = buộc vào): thư mục trên máy bạn được buộc thẳng vào container, hai bên thấy cùng một file.

Mở terminal trong thư mục `my-site` của [chương 2](../../02-dockerfile/lessons/01-first-dockerfile.md) (nơi có thư mục `site/`), rồi chạy:

```bash
docker run -d --name live -p 8082:80 -v ./site:/usr/share/nginx/html nginx:1.30-alpine
```

**Đọc hiểu:**

- Image là `nginx:1.30-alpine` gốc, **không phải** image `my-site` bạn đã build.
- `-v ./site:/usr/share/nginx/html`: thư mục `site/` trên máy bạn được gắn vào thư mục nginx phục vụ. Bắt đầu bằng `./` nên Docker hiểu đây là đường dẫn trên máy, không phải tên volume.

Làm theo ba bước:

1. Mở <http://localhost:8082>: thấy trang của bạn.
2. Sửa chữ trong `site/index.html` rồi lưu file.
3. Bấm **F5** trong trình duyệt: thấy chữ mới ngay, **không cần build lại**.

Xong thì dọn: `docker rm -f live`. Thư mục `site/` trên máy vẫn nguyên, vì nó là file của bạn.

Khi nào dùng gì:

| Bạn cần | Dùng | Ví dụ |
| --- | --- | --- |
| Giữ dữ liệu database, dữ liệu ứng dụng tạo ra | Named volume | `-v pgdata:/var/lib/postgresql` |
| Sửa file trên máy, container thấy ngay khi đang làm | Bind mount | `-v ./site:/usr/share/nginx/html` |
| Giao bản chính thức cho người khác chạy | Không gắn gì, build image | `docker build -t my-site:1.0.0 .` |

## 5. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Chạy database không có volume: mất dữ liệu khi tạo lại container | Luôn `-v tên:thư-mục-dữ-liệu` |
| Gắn volume sai thư mục (ví dụ `/data`): volume rỗng, dữ liệu vẫn mất | Xem trang image để biết thư mục dữ liệu |
| Viết `-v site:/usr/share/nginx/html` (thiếu `./`): Docker tạo volume tên `site`, trang vẫn là **Welcome to nginx!** | Bind mount phải bắt đầu bằng `./`, `/` hoặc `C:\` |

## 6. Ngoài thực tế

Ở công ty, database thật thường là dịch vụ có người quản lý và sao lưu tự động. Container Postgres với volume là cách mỗi lập trình viên có **một database riêng trên máy** để code và test. Còn bind mount là cách quen thuộc khi đang code: sửa file, container thấy ngay.

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `Database is uninitialized and superuser password is not specified` | Thêm `-e POSTGRES_PASSWORD=…` vào lệnh `run` |
| `relation "notes" does not exist` dù đã có volume | Kiểm tra thư mục `/var/lib/postgresql` và tên `pgdata` trong cả hai lệnh `run` |
| Trang ở cổng 8082 báo `403 Forbidden` | Terminal không đứng trong thư mục `my-site`, nên `./site` không có `index.html`. `cd` đúng chỗ rồi chạy lại |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Dữ liệu ghi trong container mất khi xóa container.
- Volume là "ổ rời" ngoài container: `-v tên-volume:/thư-mục`. Postgres 18 dùng `/var/lib/postgresql`.
- Bind mount `-v ./thư-mục:/thư-mục` gắn thư mục trên máy bạn: sửa file thấy ngay, không cần build lại.
- Mật khẩu Postgres chỉ được đặt lần đầu khởi tạo volume.

Chưa dọn vội: [bài sau](02-networks.md) dùng tiếp container `db` và volume `pgdata`.
