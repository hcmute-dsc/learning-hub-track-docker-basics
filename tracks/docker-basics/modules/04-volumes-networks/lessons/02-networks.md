---
uid: c8c0cee1-2c2b-4a4e-807d-9ac3ae6175de
slug: networks
title: "Network: container gọi nhau bằng tên"
estimatedMinutes: 25
objectives:
  - "Tạo network riêng và cho container gọi nhau bằng tên"
  - "Giải thích DNS nội bộ của Docker làm gì"
  - "Phân biệt cổng mở ra máy bạn (-p) và cổng giữa các container, và hiểu localhost trong container"
prerequisites:
  - docker-basics/volumes-networks/volumes
authors: [github:TienNHM]
terms: [network, DNS, localhost]
---

# Network: container gọi nhau bằng tên

Một ứng dụng thật thường có nhiều phần: web, backend, database. Mỗi phần một container. Chúng phải nói chuyện với nhau. Câu hỏi: container `umami` ([chương 5](../../05-compose/lessons/02-umami-postgres.md)) tìm container `db` bằng cách nào?

## 1. Mỗi container có một địa chỉ IP, nhưng IP hay đổi

Mỗi container được gắn vào một **network** (*mạng*) ảo do Docker tạo, và nhận một địa chỉ IP trong mạng đó, ví dụ `172.26.0.2`. Nhưng IP **mỗi lần một khác**: xóa container `db` rồi tạo lại, nó có thể nhận IP mới.

Giải pháp giống ngoài đời: ta không nhớ số điện thoại của bạn bè, ta lưu **tên** trong danh bạ. **DNS** (*Domain Name System*, hệ thống tên miền) là "danh bạ" của mạng: hỏi tên, nó trả về IP. Trên mỗi network **do bạn tạo**, Docker có sẵn một DNS nội bộ: **tên container chính là tên máy**.

## 2. Tạo network và gọi bằng tên

[Bài trước](01-volumes.md) để lại container `db` và volume `pgdata`. Tạo lại `db` trên một network mới:

```bash
docker rm -f db
docker network create lab
docker run -d --name db --network lab -e POSTGRES_PASSWORD=matkhau -v pgdata:/var/lib/postgresql postgres:18-alpine
```

**Đọc hiểu:**

- `docker network create lab`: tạo network tên `lab`.
- `--network lab`: gắn container `db` vào network `lab`. Từ giờ, trong `lab`, cái tên `db` trỏ tới container này.
- Vẫn dùng volume `pgdata`, nên bảng `notes` từ [bài trước](01-volumes.md#3-làm-lại-với-named-volume) còn nguyên.

Chạy **một container khác** trên cùng network, dùng `psql` kết nối tới máy tên `db`:

```bash
docker run --rm --network lab -e PGPASSWORD=matkhau postgres:18-alpine psql -h db -U postgres -c "SELECT count(*) FROM notes;"
```

```text
 count
-------
     1
(1 row)
```

**Đọc hiểu:**

- Đây là container **thứ hai**, chỉ dùng một lần (`--rm`), cũng trên network `lab`.
- `-h db` = *host* (máy) tên `db`. DNS nội bộ đổi `db` thành IP của container `db`.
- `-e PGPASSWORD=matkhau`: `psql` đọc mật khẩu từ biến này để khỏi hỏi.
- Kết quả `1`: chính là dòng `Xin chao Docker` của [bài trước](01-volumes.md#3-làm-lại-với-named-volume).

Xem DNS trả lời gì (dùng image `alpine` nhỏ, lệnh `getent hosts` hỏi địa chỉ của một tên):

```bash
docker run --rm --network lab alpine:3.24 getent hosts db
```

```text
172.26.0.2        db  db
```

IP của bạn có thể khác. Đó chính là lý do ta dùng tên.

## 3. Container ngoài network thì không thấy

Thử từ một container **không** gắn vào `lab`:

```bash
docker run --rm alpine:3.24 sh -c 'getent hosts db || echo khong-tim-thay-db'
```

```text
khong-tim-thay-db
```

**Đọc hiểu:** không có `--network lab` thì container vào network mặc định của Docker, nơi không có ai tên `db`. `||` nghĩa là "nếu lệnh trước thất bại thì chạy lệnh sau". Container chỉ thấy nhau khi **cùng network**.

![Sơ đồ network lab có DNS nội bộ. Bên trong, container psql gọi container db bằng tên ở db:5432; danh bạ DNS đổi tên db thành địa chỉ IP, IP có thể đổi còn tên thì không. Bên ngoài khung, một container không gắn --network lab gọi db thất bại với dòng khong-tim-thay-db, và máy của bạn chỉ vào được container khi có -p. Chú thích: trong container, localhost là chính container đó.](../../../assets/network-dns.png)

## 4. -p chỉ dành cho máy bạn

Để ý: container `db` **không có** `-p`, vậy mà container `psql` vẫn kết nối được tới cổng 5432. Giữa các container **cùng network**, mọi cổng đều thông. `-p` ([chương 1](../../01-images-containers/lessons/02-first-container.md#3--p-cổng-là-số-phòng)) chỉ cần khi **máy bạn** (trình duyệt, công cụ trên máy) muốn vào container.

| Ai gọi | Gọi tới đâu | Cần `-p`? |
| --- | --- | --- |
| Trình duyệt trên máy bạn | `localhost:8080` | Có: `-p 8080:80` |
| Container khác cùng network | `db:5432` | Không |
| Container khác network | | Không gọi được |

Không mở cổng database ra ngoài khi không cần là một thói quen an toàn: càng ít cổng mở, càng ít chỗ bị tấn công.

## 5. localhost trong container là chính nó

**localhost** (*máy cục bộ*) nghĩa là "chính máy đang gọi". Trên máy bạn, `localhost` là máy bạn. **Trong một container, `localhost` là chính container đó**, không phải máy bạn, cũng không phải container khác.

| Đứng ở đâu | `localhost` là |
| --- | --- |
| Trình duyệt trên máy bạn | máy bạn (nên `localhost:8080` đi qua `-p` vào container) |
| Bên trong container `umami` | chính container `umami` |
| Bên trong container `db` | chính container `db` |

Vì vậy, nếu cấu hình Umami ([chương 5](../../05-compose/lessons/02-umami-postgres.md)) kết nối `localhost:5432`, nó sẽ gõ cửa **chính nó**, nơi không có Postgres nào, và báo lỗi. Đúng phải là `db:5432`.

## 6. Dọn dẹp

```bash
docker rm -f db
docker network rm lab
docker volume rm pgdata
```

**Đọc hiểu:** xóa container trước, rồi network, rồi volume. Network hay volume còn container dùng thì không xóa được.

Đếm lại: `network create`, `volume create`, `run` với một dãy `--network`, `-v`, `-e`… rất dễ gõ sai. [Chương 5](../../05-compose/lessons/01-compose-basics.md) viết tất cả vào **một file** `compose.yaml`, và **tên service chính là tên máy**, đúng như bài này.

## 7. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Ghi cứng IP `172.x.x.x` vào cấu hình: hỏng khi container được tạo lại | Dùng tên container |
| Dùng `localhost` để gọi container khác: `Connection refused` | Dùng tên container, ví dụ `db` |
| Thêm `-p 5432:5432` cho database "cho chắc" | Chỉ `-p` khi máy bạn cần vào |

## 8. Ngoài thực tế

Ở công ty, một hệ thống có thể chia nhiều network: network "frontend" cho web, network "backend" cho API và database. Database chỉ nằm ở network backend, nên dù web bị tấn công, kẻ xấu cũng không gọi thẳng được database. Cấu hình kết nối luôn dùng **tên** (`db`, `api`), không dùng IP.

## 9. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `could not translate host name "db"` | Cho cả hai container cùng `--network lab`; `docker ps` xem `db` có đang chạy |
| `Connection refused` | Gọi bằng tên container và cổng ứng dụng nghe (Postgres: 5432), không gọi `localhost` |
| `network has active endpoints` khi xóa network | Xóa container trước: `docker rm -f db` |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Container trên cùng một network do bạn tạo gọi nhau bằng tên, nhờ DNS nội bộ của Docker.
- Giữa các container cùng network, cổng thông sẵn; `-p` chỉ để máy bạn vào.
- Trong container, `localhost` là chính nó.
