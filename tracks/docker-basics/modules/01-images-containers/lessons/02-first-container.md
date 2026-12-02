---
uid: a8ceaf61-8be5-4b0b-8c2d-5bcaac26a0c1
slug: first-container
title: "Chạy container đầu tiên và mở cổng"
estimatedMinutes: 20
objectives:
  - "Tải image bằng docker pull và chạy container nền bằng docker run -d"
  - "Hiểu -p nối cổng máy bạn với cổng trong container như thế nào"
  - "Xem danh sách container bằng docker ps"
prerequisites:
  - docker-basics/images-containers/why-docker
authors: [github:TienNHM]
terms: [pull, docker run, detached, port, publish, ps, reverse proxy]
---

# Chạy container đầu tiên và mở cổng

Bài này chạy **nginx** (đọc là "engine-x"), một web server rất phổ biến. [Chương 2](../../02-dockerfile/lessons/01-first-dockerfile.md) sẽ dùng chính image `nginx:1.30-alpine` làm nền để đóng gói trang web của bạn.

Trên Windows, gõ lệnh trong **PowerShell** (tab [**Chuẩn bị máy**](../../../docs/setup.md#1-chuẩn-bị-chung) giải thích vì sao không dùng Git Bash).

## 1. Tải image về: pull

```bash
docker pull nginx:1.30-alpine
```

**Đọc hiểu:**

- `pull` = *kéo*: tải image `nginx` tag `1.30-alpine` từ Docker Hub về máy.
- Output có nhiều dòng `Pull complete`, mỗi dòng là một **layer** (lớp) của image. [Chương 2](../../02-dockerfile/lessons/02-layers-cache.md) giải thích layer.
- Kiểm tra image đã về: `docker image ls nginx`.

Bước này không bắt buộc, vì `docker run` tự pull nếu máy chưa có image. Tách ra để bạn thấy hai việc khác nhau: **tải** image và **chạy** container.

## 2. Chạy container nền

```bash
docker run -d --name web -p 8080:80 nginx:1.30-alpine
```

**Đọc hiểu**, từng phần:

| Phần | Chữ đầy đủ, nghĩa | Làm gì |
| --- | --- | --- |
| `docker run` | *chạy* | Tạo một container **mới** từ image rồi khởi động nó |
| `-d` | *detached*, tách ra | Chạy nền, trả lại terminal cho bạn ngay |
| `--name web` | *tên* | Đặt tên container là `web`. Không đặt thì Docker tự đặt tên ngẫu nhiên kiểu `quirky_turing` |
| `-p 8080:80` | *publish*, công bố | Nối cổng **8080 trên máy bạn** với cổng **80 trong container** ([mục 3](#3--p-cổng-là-số-phòng)) |
| `nginx:1.30-alpine` | | Image dùng để tạo container. **Luôn đứng sau** các cờ |

Kết quả là một chuỗi dài như `9a1abbb8734c…`: ID của container mới.

Mở trình duyệt tới <http://localhost:8080>: trang **Welcome to nginx!**. Hoặc dùng dòng lệnh:

```powershell os=windows
curl.exe http://localhost:8080
```

```bash os=macos,linux
curl http://localhost:8080
```

`curl` trong PowerShell là một lệnh khác, nên Windows dùng `curl.exe`. Thấy dòng `<title>Welcome to nginx!</title>` là đúng.

## 3. -p: cổng là "số phòng"

**Port** (*cổng*) là con số (0 tới 65535) giúp phân biệt các chương trình mạng trên cùng một máy, giống **số phòng** trong một tòa nhà có chung địa chỉ.

Container có **mạng riêng**, như một tòa nhà khác nằm trong khuôn viên máy bạn. nginx nghe phòng 80 **của tòa nhà container**, không phải phòng 80 của máy bạn. `-p 8080:80` dựng một đường chuyển tiếp: "ai gõ cửa phòng 8080 của máy này thì dẫn sang phòng 80 của container `web`".

![Sơ đồ chuyển tiếp cổng. Trình duyệt gọi localhost:8080 đi vào cửa 8080 của máy bạn. Một đường nét đứt ghi -p 8080:80 dẫn từ cửa 8080 sang cửa 80 của container web, nằm trong một khung mạng riêng bên trong máy bạn, nơi nginx đứng chờ. Chú thích: bên trái là cửa của máy bạn, bên phải là cửa trong container.](../../../assets/port-mapping.png)

Quy tắc duy nhất cần nhớ: **`-p cổng-máy-bạn:cổng-trong-container`**. Bên phải do ứng dụng quyết định (nginx là 80, Postgres là 5432). Bên trái bạn tự chọn, miễn còn trống.

| Lệnh | Mở trang ở đâu | Vì sao |
| --- | --- | --- |
| `-p 8080:80` | `localhost:8080` | máy bạn 8080 → container 80 |
| `-p 3000:80` | `localhost:3000` | máy bạn 3000 → container 80 |
| `-p 80:8080` | không mở được | nginx đâu có nghe 8080 trong container |
| không có `-p` | không mở được | không có đường chuyển tiếp nào |

## 4. Xem container đang chạy: ps

```bash
docker ps
```

```text
CONTAINER ID   IMAGE               COMMAND                  CREATED         STATUS         PORTS                                     NAMES
66f1351893e6   nginx:1.30-alpine   "/docker-entrypoint.…"   2 seconds ago   Up 2 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   web
```

**Đọc hiểu:**

- `ps` = *process status* (trạng thái tiến trình). Nhớ lại [bài 1](01-why-docker.md#4-container-không-phải-máy-ảo): container là tiến trình.
- `STATUS` `Up 2 seconds`: đang chạy được 2 giây.
- `PORTS` `0.0.0.0:8080->80/tcp`: cổng 8080 của máy bạn chuyển vào cổng 80 của container. Dòng `[::]` là cùng ý đó cho IPv6.
- `NAMES` `web`: tên bạn đặt bằng `--name`.

`docker ps` chỉ hiện container **đang chạy**. Thêm `-a` (*all*, tất cả) để thấy cả container đã dừng.

## 5. Thử: chạy container thứ hai

```bash
docker run -d --name web2 -p 8081:80 nginx:1.30-alpine
docker ps
```

**Đọc hiểu:** cùng image, container mới tên `web2`, cổng ngoài 8081. Hai container đều nghe cổng 80 **bên trong** mà không đụng nhau, chỉ cần khác cổng **bên ngoài**. Mở <http://localhost:8081>: cũng là trang nginx. Đây là "một công thức, hai món" ở [bài 1](01-why-docker.md#2-ba-khái-niệm-image-container-registry).

Dọn `web2` ([bài sau](03-container-lifecycle.md) giải thích kỹ), giữ `web` cho bài sau:

```bash
docker rm -f web2
```

## 6. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Đảo thứ tự `-p 80:8080`: container chạy nhưng trang không mở | Cổng **máy bạn** bên trái, cổng **container** bên phải |
| Đặt cờ sau tên image: `docker run nginx:1.30-alpine -d`, container báo lỗi rồi thoát | Mọi cờ đứng **trước** tên image |
| Chạy lại cùng lệnh lần hai, báo trùng tên hoặc trùng cổng | Mỗi `run` tạo container **mới**; container cũ vẫn còn ([bài sau](03-container-lifecycle.md)) |

## 7. Ngoài thực tế

Trên máy chủ thật, người ta không mở cổng của từng container ra internet. Thường chỉ **một** container mở cổng 80 và 443: một **reverse proxy** (*proxy ngược*, người gác cổng đứng trước các ứng dụng) như nginx hay Caddy, nó chuyển yêu cầu vào đúng container ứng dụng. Database **không bao giờ** mở cổng ra ngoài, vì ít cổng mở thì ít chỗ bị tấn công.

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `port is already allocated` | Cổng đang bị dùng: `docker ps` tìm container giữ cổng rồi `docker rm -f <tên>`, hoặc đổi sang `-p 8081:80` |
| `The container name "/web" is already in use` | `docker rm -f web` rồi chạy lại |
| `pull access denied` / `Unable to find image` | Gõ sai tên hoặc tag, kiểm tra lại `nginx:1.30-alpine` |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- `docker pull` tải image; `docker run` tạo **container mới** từ image và chạy nó.
- `-d` chạy nền, `--name` đặt tên, `-p máy:container` nối cổng.
- Container có mạng riêng; không có `-p` thì máy bạn không vào được.
- `docker ps` xem container đang chạy, `-a` xem tất cả.
