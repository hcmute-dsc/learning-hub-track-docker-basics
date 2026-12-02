---
uid: e6195c67-da94-457b-a1f6-84862dfdaa09
slug: dockerignore-non-root
title: ".dockerignore và user không phải root"
estimatedMinutes: 25
objectives:
  - "Giải thích build context được gửi cho Docker thế nào và vì sao cần .dockerignore"
  - "Viết .dockerignore để không lọt file bí mật như .env vào image"
  - "Biết thói quen chạy container bằng user thường với USER, kiểm tra bằng whoami"
prerequisites:
  - docker-basics/smaller-images/multi-stage
authors: [github:TienNHM]
terms: [.dockerignore, root, USER]
---

# .dockerignore và user không phải root

[Bài trước](01-multi-stage.md) làm image **nhỏ**. Bài này làm image **sạch**: không chứa file không nên có. Cuối bài có thêm một thói quen tốt: không chạy bằng quyền cao nhất.

## 1. Build context được gửi đi thế nào

Nhớ lại [chương 2](../../02-dockerfile/lessons/01-first-dockerfile.md#4-build): dấu `.` trong `docker build -t … .` là **build context**. Trước khi build, lệnh `docker` **gói toàn bộ thư mục đó** gửi cho Docker daemon ([chương 1](../../01-images-containers/lessons/01-why-docker.md#4-container-không-phải-máy-ảo)). `COPY` chỉ lấy được file trong gói này.

```mermaid
flowchart LR
  D["Thư mục hello-go/<br/>main.go, go.mod,<br/>.env, .git, NOTES.md…"] -- ".dockerignore lọc bớt" --> P["Gói build context<br/>chỉ main.go, go.mod"]
  P -- "gửi cho daemon" --> B["docker build"]
  B -- "COPY . ." --> I["Image"]
```

Không lọc thì cả `.git` (có thể vài trăm MB), thư mục `node_modules`, file mật khẩu `.env`… đều bị gói và gửi đi. Gặp `COPY . .` là chúng vào luôn image.

## 2. Thử: một file bí mật lọt vào image

Trong thư mục `hello-go`, tạo hai file giả lập thứ hay có trong một dự án thật:

```bash
echo "DB_PASSWORD=bi-mat" > .env
echo "# Ghi chú" > NOTES.md
```

**Đọc hiểu:** `echo "…" > tên-file` ghi một dòng chữ vào file (tạo mới nếu chưa có). `.env` giả làm file mật khẩu ([chương 6](../../06-compose-in-practice/lessons/01-env-files.md) dùng thật). Lệnh chạy được cả trên PowerShell lẫn bash, vì ở đây chỉ cần file **có mặt**.

`Dockerfile.single` ở [bài trước](01-multi-stage.md#3-cách-thứ-nhất-một-stage) dùng `COPY . .`. Build lại rồi xem trong image có gì:

```bash
docker build -f Dockerfile.single -t hello-go:single .
docker run --rm hello-go:single ls -a /src
```

```text
.
..
.env
Dockerfile
Dockerfile.single
NOTES.md
go.mod
main.go
```

**Đọc hiểu:** `ls -a` (*all*) liệt kê cả file ẩn bắt đầu bằng dấu chấm. File `.env` có mật khẩu đã nằm trong image. Ai pull được image này (ví dụ từ registry public ở [chương 7](../../07-registry/lessons/01-push-to-ghcr.md)) là đọc được mật khẩu.

## 3. .dockerignore

**`.dockerignore`** (*danh sách Docker bỏ qua*) là file đặt cạnh `Dockerfile`, liệt kê những gì **không** đưa vào build context. Cú pháp **gần giống** `.gitignore`: mỗi dòng một mẫu tên. Khác một điểm: mẫu tính **từ gốc build context**, nên `.env` chỉ bỏ file ở thư mục gốc. Muốn bỏ ở mọi thư mục con, viết `**/` phía trước (`**` nghĩa là "bất kỳ bao nhiêu thư mục").

Tạo `hello-go/.dockerignore`:

```text
.git
**/.env
**/*.md
Dockerfile*
.dockerignore
```

**Đọc hiểu:**

| Dòng | Bỏ qua | Vì sao |
| --- | --- | --- |
| `.git` | lịch sử Git | to, và có thể chứa mật khẩu từng lỡ commit |
| `**/.env` | file `.env` ở **mọi** thư mục | file mật khẩu **không bao giờ** được vào image |
| `**/*.md` | mọi file đuôi `.md` ở mọi thư mục (README, ghi chú) | không cần để chạy. `*` nghĩa là "bất kỳ chuỗi nào" |
| `Dockerfile*` | `Dockerfile`, `Dockerfile.single` | không cần trong image |
| `.dockerignore` | chính nó | không cần trong image |

Build lại và kiểm tra:

```bash
docker build -f Dockerfile.single -t hello-go:single .
docker run --rm hello-go:single ls -a /src
```

```text
.
..
go.mod
main.go
```

Sạch. `.dockerignore` giúp **an toàn** (file bí mật không lọt vào image), **build nhanh hơn** (gói gửi đi nhỏ) và **giữ cache** (sửa `README.md` không làm `COPY . .` chạy lại).

Trang web ở [chương 2](../../02-dockerfile/lessons/01-first-dockerfile.md) dùng `COPY site/ …` nên đã an toàn sẵn. Vẫn nên có `.dockerignore` bỏ `.git` và `.env`, phòng khi có người đổi thành `COPY . …`.

## 4. Thói quen tốt: không chạy bằng root

Trên Linux, **root** (*gốc*) là tài khoản quản trị, làm được **mọi thứ**. **Mặc định, tiến trình trong container chạy bằng root.** Nếu ứng dụng bị tấn công, chạy bằng một user thường giúp kẻ xấu làm được ít việc hơn.

Dockerfile multi-stage ở [bài trước](01-multi-stage.md#4-cách-thứ-hai-multi-stage-build) đã có sẵn hai dòng:

```dockerfile
RUN adduser -D -u 10001 app
USER app
```

**Đọc hiểu:**

- `adduser` (lệnh của Alpine) tạo user tên `app`. `-D` = *don't assign a password*, không đặt mật khẩu. `-u 10001` đặt số hiệu user.
- `USER app` (*người dùng*): từ dòng này trở đi, mọi lệnh và cả tiến trình khi container chạy đều dùng user `app`. `adduser` cần quyền root, nên phải đứng **trước** `USER app`.

Kiểm tra bằng `whoami` (*who am I*, "tôi là ai": in tên user đang chạy lệnh):

```bash
docker run --rm hello-go:single whoami
docker run --rm hello-go:multi whoami
```

```text
root
app
```

Image một stage chạy bằng `root`, image multi-stage chạy bằng `app`. Ứng dụng vẫn chạy bình thường. Với trang nginx ở [chương 2](../../02-dockerfile/lessons/01-first-dockerfile.md) thì cứ để nguyên, không cần thêm `USER`.

## 5. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Không có `.dockerignore` mà dùng `COPY . .`: `.env`, `.git` lọt vào image | Luôn có `.dockerignore` |
| Nghĩ "xóa `.env` ở bước sau trong Dockerfile là xong": file vẫn nằm trong layer cũ | Không để nó vào build context từ đầu |
| Đặt `USER app` trước `RUN adduser`: báo `unable to find user app` | Tạo user trước, `USER` sau |

## 6. Ngoài thực tế

Khi làm nhóm, `.dockerignore` được commit cùng `Dockerfile` và người review thường hỏi: "file `.env` đã nằm trong `.dockerignore` và `.gitignore` chưa?". Một mật khẩu đã lọt vào image trên registry phải coi là **đã lộ**: đổi mật khẩu ngay, vì xóa image không đủ, có thể ai đó đã pull về.

Học tiếp ở track [Docker nâng cao](https://learn.hcmute-dsc.io.vn/tracks/docker-intermediate): chạy container không phải root cho đúng (quyền file, cổng, image nginx không cần root).

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `COPY` báo `not found` sau khi thêm `.dockerignore` | Bạn lỡ bỏ qua chính file cần chép; xem lại các mẫu, nhất là mẫu có `*` |
| `/src` không có `.env` ngay cả khi chưa có `.dockerignore` | Tạo `.env` trong đúng thư mục `hello-go` và build bằng `-f Dockerfile.single` |
| `unable to find user app` | Đưa `USER app` xuống sau `RUN adduser` |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Build context là cả thư mục được gói gửi cho Docker; `.dockerignore` lọc bớt nó.
- Luôn bỏ `.git` và `.env` khỏi build context.
- Mặc định container chạy bằng root; `RUN adduser …` + `USER app` để chạy bằng user thường, `whoami` để kiểm tra.
