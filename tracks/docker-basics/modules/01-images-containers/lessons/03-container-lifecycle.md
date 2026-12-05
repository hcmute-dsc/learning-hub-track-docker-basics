---
uid: 3fd124ad-e9d7-49c4-88fe-312aed33a7a8
slug: container-lifecycle
title: "Vòng đời container: xem log, vào trong, dừng, xóa"
estimatedMinutes: 35
objectives:
  - "Vẽ lại vòng đời container và nói lệnh nào chuyển trạng thái nào"
  - "Dùng logs, exec, stop, start, rm để quản lý container"
  - "Truyền cấu hình vào container bằng biến môi trường -e"
prerequisites:
  - docker-basics/images-containers/first-container
authors: [github:TienNHM]
terms: [logs, exec, interactive, inspect, environment variable, stop, rm]
---

# Vòng đời container: xem log, vào trong, dừng, xóa

[Bài trước](02-first-container.md) để lại container `web` đang chạy. Bài này đi qua **mọi trạng thái** của nó, từ lúc tạo tới lúc xóa.

## 1. Vòng đời container

Một container luôn ở một trong vài trạng thái. Mỗi mũi tên là một lệnh (hoặc một sự kiện):

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Running: docker run
  Running --> Exited: docker stop, hoặc tiến trình tự kết thúc
  Exited --> Running: docker start
  Exited --> Removed: docker rm
  Running --> Removed: docker rm -f
  Removed --> [*]
```

| Trạng thái | `docker ps -a` hiện | Nghĩa | File container tạo ra |
| --- | --- | --- | --- |
| **Running** | `Up 5 minutes` | Tiến trình đang chạy | Còn |
| **Exited** | `Exited (0) 3 seconds ago` | Đã dừng. Số trong ngoặc là mã thoát: `0` là bình thường, khác `0` là lỗi | **Vẫn còn** |
| **Removed** | không còn trong danh sách | Đã xóa hẳn | **Mất** |

Hai trạng thái hay nhầm là **Exited** và **Removed**. Exited giống cái laptop đang **tắt máy**: file vẫn còn, `start` là chạy lại. Removed là **vứt laptop đi**: không còn gì để mở lại.

## 2. Xem log: logs

```bash
docker logs web
docker logs -f web
```

**Đọc hiểu:**

- `logs` = *nhật ký*: in những gì tiến trình trong container đã in ra màn hình. Vì bạn chạy `-d`, các dòng đó không hiện ở terminal; Docker giữ lại cho bạn xem.
- `-f` = *follow*, theo dõi: in tiếp dòng mới khi có. Bấm **Ctrl+C** để thôi theo dõi; container **không** dừng.

Mở <http://localhost:8080> vài lần trong lúc chạy `docker logs -f web`. Mỗi lần là một dòng mới:

```text
172.17.0.1 - - [24/Nov/2026:03:23:34 +0000] "GET / HTTP/1.1" 200 896 "-" "Mozilla/5.0 …"
```

Dòng đó nói: có người gọi `GET /`, nginx trả mã `200` (thành công). Khi container chạy không như ý, **`docker logs` luôn là chỗ xem đầu tiên**.

## 3. Vào bên trong: exec

```bash
docker exec web ls /usr/share/nginx/html
```

```text
50x.html
index.html
```

**Đọc hiểu:**

- `exec` = *execute*, thực thi: chạy **thêm** một lệnh bên trong container **đang chạy**.
- `ls /usr/share/nginx/html` liệt kê thư mục nginx phục vụ. `index.html` là trang "Welcome to nginx!". [Chương 2](../../02-dockerfile/lessons/01-first-dockerfile.md) sẽ thay file này bằng trang của bạn.

Muốn mở hẳn một shell để đi lại bên trong:

```bash
docker exec -it web sh
```

**Đọc hiểu:**

- `-it` = `-i` (*interactive*, tương tác: giữ bàn phím nối vào) + `-t` (*tty*, cấp một màn hình terminal). Thiếu `-it` thì shell mở ra rồi đóng ngay.
- `sh` là shell có sẵn trong Alpine (Alpine không có `bash`).

Dấu nhắc đổi thành `/ #`: bạn đang ở **trong** container. Thử:

```bash
cat /etc/os-release
ps
exit
```

**Đọc hiểu:** `cat /etc/os-release` cho thấy đây là Alpine Linux, dù máy bạn là Windows hay macOS. `ps` chỉ thấy vài tiến trình nginx và shell của bạn: đó là sự **cách ly** ở [bài 1](01-why-docker.md#4-container-không-phải-máy-ảo). `exit` ra khỏi shell; container **vẫn chạy**.

Muốn xem **mọi thông tin** Docker biết về container (trạng thái, cổng, địa chỉ IP…), dùng lệnh inspect (*xem xét kỹ*): `docker inspect web`. Kết quả là một khối JSON dài; bây giờ chỉ cần biết có lệnh này.

## 4. Biến môi trường: -e

Nhiều image đọc cấu hình từ **biến môi trường** (*environment variable*): các cặp `TÊN=giá trị` đưa vào tiến trình lúc chạy. Image không đổi, chỉ cấu hình đổi. Ví dụ Postgres đọc mật khẩu từ `POSTGRES_PASSWORD` ([chương 4](../../04-volumes-networks/lessons/01-volumes.md)).

```bash
docker run --rm -e TEN=An alpine:3.24 sh -c 'echo Xin chao $TEN'
```

```text
Xin chao An
```

**Đọc hiểu:**

- `-e TEN=An`: đặt biến môi trường `TEN` có giá trị `An` bên trong container.
- `alpine:3.24`: image Linux tối giản. Mọi thứ **sau** tên image là lệnh chạy trong container.
- `sh -c '...'`: nhờ shell chạy câu lệnh trong dấu nháy. `$TEN` được thay bằng `An` **bên trong** container.
- Không viết nháy kép bên trong nháy đơn: Windows PowerShell 5.1 làm rơi nháy kép khi gửi cho chương trình khác.

Đổi `-e TEN=Binh` và chạy lại: kết quả đổi, image vẫn là một.

**Ví dụ thật: nginx đọc biến khi khởi động.** Image `nginx` có sẵn một file mẫu `default.conf.template`. Khi container chạy, nginx thay `${NGINX_HOST}` và `${NGINX_PORT}` bằng giá trị biến môi trường rồi ghi ra file cấu hình thật:

```bash
docker run -d --name web-env -e NGINX_HOST=lop.local -e NGINX_PORT=8080 nginx:1.27
docker exec web-env grep "listen\|server_name" /etc/nginx/conf.d/default.conf
```

```text
    listen 8080;
    server_name lop.local;
```

Đọc hiểu: image nginx không đổi. Chỉ có biến `NGINX_HOST` và `NGINX_PORT` đổi, nên cùng một image chạy được với nhiều cấu hình. Dọn lại:

```bash
docker rm -f web-env
```

**Nhiều biến cùng lúc:** mỗi `-e` đặt một biến, có thể viết nhiều `-e` trong cùng một lệnh. Ví dụ Postgres đọc cả tên người dùng, mật khẩu và tên database từ biến môi trường:

```bash
docker run -d --name db-env -e POSTGRES_USER=lop -e POSTGRES_PASSWORD=matkhau-demo -e POSTGRES_DB=thuvien postgres:16
docker exec db-env psql -U lop -d thuvien -c "SELECT current_database();"
```

Chờ vài giây để Postgres khởi tạo xong, rồi kết quả hiện:

```text
 current_database
------------------
 thuvien
(1 row)
```

**Đọc hiểu:** `POSTGRES_PASSWORD` là bắt buộc: thiếu nó, container Postgres thoát ngay. Mật khẩu trong bài chỉ để học; khi làm thật, không ghi mật khẩu thẳng trong lệnh (xem [chương 4](../../04-volumes-networks/lessons/01-volumes.md)).

Dọn cả hai container:

```bash
docker rm -f web-env db-env
```

## 5. Dừng, chạy lại, xóa

Đi lại đúng sơ đồ ở [mục 1](#1-vòng-đời-container):

```bash
docker stop web
docker ps -a
docker start web
```

**Đọc hiểu:**

- `stop` bảo nginx tắt. `docker ps -a` hiện `web` với `Exited (0)`: đã dừng bình thường.
- `start` chạy lại **đúng container cũ** (cùng tên, cùng cổng, cùng file). Không phải container mới.

```bash
docker rm web
```

Lệnh trên **báo lỗi** `container is running`, vì `rm` chỉ xóa container đã dừng. Hai cách:

```bash
docker stop web
docker rm web
```

hoặc gộp: `docker rm -f web`.

**Đọc hiểu:** `rm` = *remove*, xóa container. `-f` = *force*, ép: dừng rồi xóa luôn. Xóa container là xóa luôn mọi file được tạo **bên trong** nó. [Chương 4](../../04-volumes-networks/lessons/01-volumes.md) học cách giữ dữ liệu bằng volume.

Xóa image không dùng nữa: `docker image rm alpine:3.24`. Image còn container dùng (kể cả container đã dừng) thì phải xóa container trước.

## 6. Sai lầm thường gặp

| Sai lầm | Thật ra |
| --- | --- |
| Gõ `docker run` để "mở lại" container đã dừng | `run` luôn tạo container **mới**. Mở lại container cũ thì dùng `start` |
| Sửa file trong container bằng `exec` rồi nghĩ là đã lưu | Sửa đó mất khi `rm`, image không đổi. Muốn đổi lâu dài thì sửa Dockerfile ([chương 2](../../02-dockerfile/lessons/01-first-dockerfile.md)) |
| `Ctrl+C` khi đang `logs -f` làm dừng container | Không. `Ctrl+C` chỉ thôi theo dõi log |

## 7. Ngoài thực tế

Khi một dịch vụ có sự cố, người trực thường làm đúng thứ tự trong bài: `docker ps -a`, rồi `docker logs`, rồi `docker exec` vào xem. Nhưng họ **không sửa tay trong container** trên máy chủ thật, vì lần deploy sau sẽ mất hết. Họ sửa code hoặc Dockerfile, build image mới, rồi thay container: container là đồ **dùng xong vứt, thay bằng cái mới**.

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `container is running: stop the container before removing` | `docker stop` trước, hoặc `docker rm -f` |
| `No such container: web` | Gõ sai tên hoặc container đã bị xóa; `docker ps -a` xem tên đúng |
| `exec: "bash": executable file not found` | Image Alpine không có `bash`, dùng `sh` |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

| Lệnh | Làm gì | Trạng thái sau |
| --- | --- | --- |
| `docker run -d --name web -p 8080:80 <image>` | tạo container mới và chạy | Running |
| `docker logs -f web` | xem log | không đổi |
| `docker exec -it web sh` | mở shell bên trong | không đổi |
| `docker inspect web` | xem mọi thông tin của container | không đổi |
| `docker stop web` | dừng | Exited |
| `docker start web` | chạy lại container cũ | Running |
| `docker rm web` / `docker rm -f web` | xóa | Removed |
| `docker run --rm -e KEY=value <image> <lệnh>` | chạy một lần với biến môi trường, tự xóa | Removed khi xong |
