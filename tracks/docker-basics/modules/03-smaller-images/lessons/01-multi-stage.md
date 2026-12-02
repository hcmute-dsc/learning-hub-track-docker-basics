---
uid: a8b14901-2206-4f9e-8c0d-8ff33c20c67c
slug: multi-stage
title: "Multi-stage build: bỏ bộ đồ nghề lại phía sau"
estimatedMinutes: 35
objectives:
  - "Phân biệt việc cần lúc build và việc cần lúc chạy"
  - "Viết Dockerfile hai stage: build bằng golang, chạy bằng alpine"
  - "So sánh kích thước image bằng docker image ls"
prerequisites:
  - docker-basics/dockerfile/tags
authors: [github:TienNHM]
terms: [compile, artifact, CMD, multi-stage build, stage]
---

# Multi-stage build: bỏ bộ đồ nghề lại phía sau

Trang web tĩnh chép vào là chạy. Nhưng nhiều ứng dụng phải **build trước** rồi mới chạy: chương trình Go, Java, C# phải biên dịch; trang React, Vue phải đóng gói thành HTML/JS. Bài này dùng một chương trình Go rất nhỏ để thấy vấn đề và cách giải.

**Bạn không cần biết Go, cũng không cần cài Go.** Mọi việc build diễn ra trong container. Chỉ cần biết: chương trình Go được **compile** (*biên dịch*) thành **một file chạy được duy nhất**.

## 1. Lúc build cần gì, lúc chạy cần gì

Ví von **xây nhà**: lúc xây cần cần cẩu, giàn giáo, máy trộn bê tông. Xây xong thì dỡ hết, người ở chỉ cần căn nhà. Không ai giao nhà kèm cả cần cẩu.

| | Lúc build | Lúc chạy |
| --- | --- | --- |
| Cần gì | Trình biên dịch Go, thư viện chuẩn, mã nguồn | **Chỉ** file chương trình đã build |
| Dung lượng | Vài trăm MB | Vài MB |

File được tạo ra từ bước build, như file chương trình đã biên dịch, gọi là **artifact** (*sản phẩm*).

## 2. Chuẩn bị ứng dụng

Tạo thư mục mới `hello-go` (ngoài thư mục `my-site`), với hai file.

`go.mod`:

```text
module hello

go 1.27
```

`main.go`:

```go
package main

import (
	"fmt"
	"net/http"
	"os/user"
)

func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		u, _ := user.Current()
		fmt.Fprintf(w, "Xin chào từ Go! Tiến trình đang chạy với user: %s\n", u.Username)
	})
	fmt.Println("Đang lắng nghe ở cổng 8080")
	http.ListenAndServe(":8080", nil)
}
```

**Đọc hiểu** (không cần nhớ cú pháp Go):

- `go.mod` khai báo tên module `hello` và phiên bản Go cần dùng.
- `main.go` là một web server nhỏ nghe cổng **8080**: ai gọi tới, nó trả lời một câu kèm **tên user** đang chạy tiến trình ([bài sau](02-dockerignore-non-root.md#4-thói-quen-tốt-không-chạy-bằng-root) dùng thông tin này).

## 3. Cách thứ nhất: một stage

Tạo file `Dockerfile.single`:

```dockerfile
FROM golang:1.27-alpine
WORKDIR /src
COPY . .
RUN go build -o /hello .
EXPOSE 8080
CMD ["/hello"]
```

**Đọc hiểu:**

- `FROM golang:1.27-alpine`: image nền có sẵn **bộ công cụ Go** bản 1.27.
- `WORKDIR /src`, `COPY . .`: vào thư mục `/src`, chép mã nguồn vào ([chương 2](../../02-dockerfile/lessons/01-first-dockerfile.md)).
- `RUN go build -o /hello .`: **biên dịch** lúc build; `-o` = *output*, ghi file chương trình ra `/hello`.
- `CMD ["/hello"]` (*command*, lệnh): lệnh **mặc định chạy khi container khởi động**. `RUN` chạy **lúc build**; `CMD` chạy **lúc container chạy**. Trang nginx ở [chương 2](../../02-dockerfile/lessons/01-first-dockerfile.md) không cần `CMD` vì image nginx đã có sẵn.

Build bằng file này (`-f` = *file*, chọn Dockerfile khác tên mặc định):

```bash
docker build -f Dockerfile.single -t hello-go:single .
```

## 4. Cách thứ hai: multi-stage build

Tạo file `Dockerfile`:

```dockerfile
# ---- Stage 1: build (có đủ bộ công cụ Go) ----
FROM golang:1.27-alpine AS build
WORKDIR /src
COPY go.mod ./
COPY *.go ./
RUN CGO_ENABLED=0 go build -o /out/hello .

# ---- Stage 2: chạy (chỉ có file đã build) ----
FROM alpine:3.24
RUN adduser -D -u 10001 app
COPY --from=build /out/hello /usr/local/bin/hello
USER app
EXPOSE 8080
CMD ["hello"]
```

**Đọc hiểu:**

- Dockerfile có **hai dòng `FROM`**, tức hai **stage** (*giai đoạn*). Đây là **multi-stage build** (*build nhiều giai đoạn*).
- `FROM golang:1.27-alpine AS build`: stage 1 đặt tên là `build` bằng `AS`.
- `COPY go.mod ./` rồi `COPY *.go ./`: chỉ chép đúng file cần để build (`*.go` là mọi file đuôi `.go`).
- `RUN CGO_ENABLED=0 go build …`: biên dịch. `CGO_ENABLED=0` bảo Go tạo file **tự chứa đủ mọi thứ**, chạy được cả trên Alpine trơn.
- `FROM alpine:3.24`: stage 2 **bắt đầu lại từ đầu** với một image sạch, khoảng 8 MB, không có Go.
- `COPY --from=build /out/hello /usr/local/bin/hello`: chép **chỉ một file** từ stage `build` sang, không phải từ máy bạn.
- `RUN adduser ...` và `USER app`: chạy chương trình bằng một user thường, [bài sau](02-dockerignore-non-root.md#4-thói-quen-tốt-không-chạy-bằng-root) giải thích.
- `CMD ["hello"]`: chạy chương trình (nằm trong `/usr/local/bin`, nên gọi tên là đủ).

**Image cuối cùng chỉ gồm những gì của stage cuối.** Toàn bộ stage `build`, với bộ công cụ Go vài trăm MB, bị **bỏ lại** sau khi build xong.

![Sơ đồ multi-stage build. Khung bên trái là stage 1 build từ golang:1.27-alpine, chứa bộ công cụ Go, thư viện chuẩn, mã nguồn và trình biên dịch, tạo ra file hello; cả stage này bị bỏ lại, khoảng 448 MB. Mũi tên COPY --from=build chỉ mang file hello sang khung bên phải là stage 2 từ alpine:3.24, chạy bằng USER app; image cuối khoảng 25 MB.](../../../assets/multi-stage.png)

Build:

```bash
docker build -t hello-go:multi .
```

## 5. So sánh kích thước

```bash
docker image ls hello-go
```

```text
IMAGE             ID             DISK USAGE   CONTENT SIZE   EXTRA
hello-go:multi    521c36d7ce8d       25.4MB         8.33MB
hello-go:single   7cf3e5a40eb4        448MB         89.2MB
```

**Đọc hiểu:** cùng một chương trình, chạy giống hệt nhau, nhưng image multi-stage nhỏ hơn khoảng **17 lần** (25 MB so với 448 MB). Số của bạn có thể lệch một chút, tỉ lệ thì tương tự.

Image nhỏ có lợi gì?

- **Tải nhanh hơn**: máy chủ pull 8 MB thay vì 89 MB.
- **Ít phần mềm thừa, ít lỗ hổng phải vá**: không có trình biên dịch trong image chạy, kẻ xấu vào được container cũng ít đồ nghề để dùng.

## 6. Chạy thử

```powershell os=windows
docker run -d --name hello -p 8080:8080 hello-go:multi
curl.exe http://localhost:8080
docker logs hello
```

```bash os=macos,linux
docker run -d --name hello -p 8080:8080 hello-go:multi
curl http://localhost:8080
docker logs hello
```

Kết quả:

```text
Xin chào từ Go! Tiến trình đang chạy với user: app
```

```text
Đang lắng nghe ở cổng 8080
```

**Đọc hiểu:** `-p 8080:8080` vì chương trình Go nghe cổng 8080 bên trong (khác nginx nghe 80). `docker logs` hiện dòng chương trình in lúc khởi động. User là `app`: [bài sau](02-dockerignore-non-root.md#4-thói-quen-tốt-không-chạy-bằng-root) giải thích vì sao.

Dọn container, giữ image cho [bài sau](02-dockerignore-non-root.md):

```bash
docker rm -f hello
```

## 7. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Quên `--from=build` trong `COPY`: build báo `"/out/hello": not found` vì Docker tìm trên máy bạn | `COPY --from=build …` |
| Nghĩ image cuối chứa cả hai stage | Chỉ stage **cuối cùng** thành image |
| Dùng `-p 8080:80` cho app Go, trang không mở được | Bên phải là cổng app nghe: `-p 8080:8080` |

## 8. Ngoài thực tế

Gần như mọi Dockerfile của ứng dụng cần build ở công ty đều là multi-stage, ví dụ trang React: build bằng Node, image cuối chỉ là nginx chứa file đã build. Khi review Dockerfile, câu hỏi hay gặp là: "image cuối có chứa thứ gì chỉ cần lúc build không?".

Học tiếp ở track [Docker nâng cao](https://learn.hcmute-dsc.io.vn/tracks/docker-intermediate): multi-stage cho app Vite/React, chọn image nền, quét lỗ hổng image.

## 9. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `"/out/hello": not found` khi build | So đường dẫn `-o` ở stage 1 với `COPY --from=build` ở stage 2 |
| `go: go.mod requires go >= …` | Dùng đúng `go 1.27` trong `go.mod` và `golang:1.27-alpine` |
| `exec /usr/local/bin/hello: no such file or directory` khi chạy | Giữ `CGO_ENABLED=0` ở stage build, build lại |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Lúc build cần đồ nghề lớn; lúc chạy chỉ cần artifact.
- Multi-stage build: nhiều `FROM`; `COPY --from=<stage>` chép artifact sang stage cuối; chỉ stage cuối thành image.
- `RUN` chạy lúc build, `CMD` chạy lúc container khởi động.
- Image nhỏ: tải nhanh, ít phần mềm thừa, ít lỗ hổng.
