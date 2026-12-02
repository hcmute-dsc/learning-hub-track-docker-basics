---
uid: 302f5df0-490d-4b09-a42e-406f10ba6c71
slug: first-dockerfile
title: "Dockerfile đầu tiên: đóng gói một trang web"
estimatedMinutes: 30
objectives:
  - "Chuẩn bị một trang web tĩnh nhỏ (hoặc dùng portfolio của bạn)"
  - "Viết Dockerfile với FROM, COPY, EXPOSE và hiểu từng dòng"
  - "Build image bằng docker build, hiểu build context, rồi chạy trang web trong container"
prerequisites:
  - docker-basics/images-containers/container-lifecycle
authors: [github:TienNHM]
terms: [Dockerfile, build, base image, FROM, COPY, EXPOSE, build context]
---

# Dockerfile đầu tiên: đóng gói một trang web

[Chương 1](../../01-images-containers/lessons/02-first-container.md) chạy image người khác làm sẵn. Giờ bạn tự làm image chứa **trang web của bạn**: lấy `nginx:1.30-alpine` làm nền, rồi chép trang web vào.

## 1. Chuẩn bị trang web

Bạn đã có portfolio HTML/CSS? Dùng nó. Chưa có thì tạo bộ khởi đầu dưới đây, chỉ hai file.

Tạo thư mục dự án `my-site`, bên trong có thư mục con `site`:

```text
my-site/
└── site/
    ├── index.html
    └── style.css
```

`site/index.html`:

```html
<!doctype html>
<html lang="vi">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Trang của mình</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Xin chào, mình là An</h1>
  <p>Trang này đang chạy trong một container Docker.</p>
</body>
</html>
```

`site/style.css`:

```css
body {
  font-family: system-ui, sans-serif;
  max-width: 40rem;
  margin: 3rem auto;
  padding: 0 1rem;
}
h1 { color: #1a73e8; }
```

**Đọc hiểu:** `index.html` là trang chủ (web server tự tìm file tên này), dòng `<link … href="style.css">` nạp file CSS cùng thư mục. Đổi "An" thành tên bạn. Dùng portfolio thì chép toàn bộ file trang web (HTML, CSS, ảnh) vào `site/`.

Vì sao để trang web trong thư mục con `site/`? Gốc dự án sẽ có thêm `Dockerfile`, `README.md`, sau này cả file mật khẩu `.env`. Những file đó **không được** lọt ra cho người xem trang web. Tách riêng `site/` là cách đơn giản nhất.

## 2. Dockerfile là gì

**Dockerfile** là file văn bản liệt kê **từng bước tạo một image**, như một công thức nấu ăn ghi từng bước. Docker đọc từ trên xuống. Việc đọc Dockerfile và tạo image gọi là **build** (*xây dựng*).

```mermaid
flowchart LR
  F["Dockerfile<br/>+ thư mục site/"] -- "docker build" --> I["Image<br/>my-site:dev"]
  I -- "docker run" --> C["Container<br/>trang web đang chạy"]
```

**Đọc hiểu sơ đồ:** hai bước, hai lệnh, hai thời điểm. **Lúc build**: Dockerfile + file của bạn → image. **Lúc chạy**: image → container. Sửa trang web thì phải build lại image, vì image là bản chụp **đã đóng băng** ở lúc build.

## 3. Viết Dockerfile

Ở thư mục gốc `my-site/` (cạnh thư mục `site/`), tạo file tên **đúng là** `Dockerfile`: chữ D hoa, không có đuôi.

```dockerfile
# Image nền: nginx bản 1.30 trên Alpine Linux
FROM nginx:1.30-alpine

# Chép thư mục site/ vào thư mục nginx phục vụ mặc định
COPY site/ /usr/share/nginx/html/

# Ghi chú: nginx lắng nghe cổng 80 bên trong container
EXPOSE 80
```

**Đọc hiểu**, từng dòng:

| Dòng | Nghĩa đen | Làm gì |
| --- | --- | --- |
| `# ...` | | Chú thích, Docker bỏ qua |
| `FROM nginx:1.30-alpine` | *từ* | Chọn **base image** (*image nền*): image của bạn bắt đầu từ mọi thứ có trong `nginx:1.30-alpine`. Mọi Dockerfile bắt đầu bằng `FROM` |
| `COPY site/ /usr/share/nginx/html/` | *chép* | Chép **nội dung** thư mục `site/` vào thư mục nginx phục vụ (thư mục bạn đã `ls` ở [chương 1](../../01-images-containers/lessons/03-container-lifecycle.md#3-vào-bên-trong-exec)). `index.html` của bạn ghi đè trang "Welcome to nginx!" |
| `EXPOSE 80` | *phơi ra* | Chỉ là **ghi chú** rằng container nghe cổng 80. Nó **không** mở cổng ra máy bạn; vẫn cần `-p` khi chạy |

Không cần dòng lệnh khởi động: image `nginx` đã có sẵn lệnh chạy nginx, image của bạn **thừa hưởng** nó.

## 4. Build

Đứng ở thư mục `my-site/` (nơi có `Dockerfile`):

```bash
docker build -t my-site:dev .
```

**Đọc hiểu:**

- `build`: đọc `Dockerfile`, tạo image.
- `-t my-site:dev`: `-t` = *tag*, đặt tên `my-site` và tag `dev` cho image. [Bài 3](03-tags.md) nói kỹ về tag.
- `.` ở cuối: **build context** (*bối cảnh build*), thư mục bạn đưa cho Docker. Docker tìm `Dockerfile` trong đó, và `COPY` chỉ lấy được file **nằm trong** thư mục này. `.` nghĩa là "thư mục hiện tại". **Đừng quên dấu chấm.**

Output kết thúc bằng dòng `naming to docker.io/library/my-site:dev` là xong. Kiểm tra:

```bash
docker image ls my-site
```

```text
IMAGE         ID             DISK USAGE   CONTENT SIZE   EXTRA
my-site:dev   4b94d65cdf41       92.7MB         26.1MB
```

**Đọc hiểu:** image `my-site:dev` đã nằm trên máy. `DISK USAGE` là dung lượng trên ổ đĩa, `CONTENT SIZE` là dung lượng nén lúc tải về (bản Docker cũ chỉ hiện một cột `SIZE`). Gần như toàn bộ là của nginx; trang web của bạn chỉ vài KB.

## 5. Chạy

```bash
docker run -d --name my-site -p 8080:80 my-site:dev
```

**Đọc hiểu:** giống hệt [chương 1](../../01-images-containers/lessons/02-first-container.md), chỉ khác image: `my-site:dev` thay cho `nginx:1.30-alpine`.

Mở <http://localhost:8080>: trang của bạn, có màu xanh của CSS. Kiểm tra bằng dòng lệnh:

```powershell os=windows
curl.exe http://localhost:8080
```

```bash os=macos,linux
curl http://localhost:8080
```

Thấy dòng `<h1>Xin chào, mình là An</h1>` là đúng. Thử mở <http://localhost:8080/Dockerfile>: trang **404 Not Found**, vì `Dockerfile` nằm ngoài `site/` nên không được chép vào image.

## 6. Sửa trang thì build lại

Sửa chữ trong `site/index.html` rồi tải lại trình duyệt: **chưa đổi**. Image đã đóng băng bản cũ, container chạy từ image đó. Phải làm ba bước:

```bash
docker rm -f my-site
docker build -t my-site:dev .
docker run -d --name my-site -p 8080:80 my-site:dev
```

**Đọc hiểu:** xóa container cũ (giải phóng tên và cổng 8080), build image mới cùng tên `my-site:dev`, chạy container mới từ image mới. [Chương 5](../../05-compose/lessons/01-compose-basics.md), Docker Compose gộp ba bước này thành một lệnh.

## 7. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| File tên `Dockerfile.txt` (Windows ẩn đuôi file), build báo `failed to read dockerfile` | Trong VS Code tạo file mới gõ đúng `Dockerfile` |
| Quên dấu `.` cuối lệnh build, báo `requires 1 argument` | `docker build -t my-site:dev .` |
| Nghĩ `EXPOSE 80` đã mở cổng | Vẫn cần `-p 8080:80` |
| Sửa HTML mà không build lại, trang không đổi | Build lại, chạy container mới |

## 8. Ngoài thực tế

Trong dự án nhóm, `Dockerfile` nằm ở gốc repo và được **commit cùng code**: ai sửa cách đóng gói thì mở pull request, bạn cùng nhóm review và build thử. Ở công ty, image đưa lên máy chủ thường do máy CI build từ đúng commit đã review ([chương 7](../../07-registry/lessons/01-push-to-ghcr.md)), laptop chỉ build để thử.

## 9. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `failed to read dockerfile: open Dockerfile: no such file or directory` | `cd` vào `my-site/`; đổi tên file thành đúng `Dockerfile` |
| Trang hiện **Welcome to nginx!** thay vì trang của bạn | `index.html` phải nằm trực tiếp trong `site/`; build lại |
| `port is already allocated` / `name … already in use` | Container cũ còn: `docker rm -f my-site` |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Dockerfile là công thức tạo image: `FROM` chọn image nền, `COPY` đưa file vào, `EXPOSE` chỉ là ghi chú.
- `docker build -t tên:tag .` tạo image; dấu `.` là build context.
- Image đóng băng lúc build: sửa code thì build lại và chạy container mới.
