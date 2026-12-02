---
uid: 2d534e78-f7d2-4cf0-acf0-4a21f1716110
slug: layers-cache
title: "Layer và cache: vì sao build lần hai nhanh"
estimatedMinutes: 20
objectives:
  - "Giải thích image là một chồng layer chỉ đọc, và container thêm một lớp ghi ở trên"
  - "Đọc output build để biết bước nào dùng cache"
  - "Sắp thứ tự lệnh trong Dockerfile để tận dụng cache"
prerequisites:
  - docker-basics/dockerfile/first-dockerfile
authors: [github:TienNHM]
terms: [layer, writable layer, history, cache, RUN, WORKDIR]
---

# Layer và cache: vì sao build lần hai nhanh

[Bài trước](01-first-dockerfile.md) build image `my-site:dev`. Bài này mở image ra xem nó được xếp thế nào, để hiểu vì sao build lần hai nhanh và vì sao thứ tự lệnh trong Dockerfile quan trọng.

## 1. Image là một chồng layer

Image là **một chồng layer** (*lớp*), xếp như các tầng bánh. Mỗi lệnh `FROM`, `COPY`, `RUN` trong Dockerfile tạo ra một layer chứa **phần thay đổi** của bước đó. Mọi layer của image đều **chỉ đọc**.

Khi chạy container, Docker đặt thêm **một lớp ghi** (*writable layer*) mỏng lên trên cùng, **riêng cho container đó**. Mọi file container tạo hay sửa đều nằm ở lớp này, nên xóa container là mất chúng, còn image vẫn nguyên ([chương 4](../../04-volumes-networks/lessons/01-volumes.md) dựa vào ý này).

![Image my-site:dev vẽ như bánh nhiều tầng chỉ đọc: tầng dưới là Alpine Linux, giữa là các layer của nginx 1.30, trên là layer COPY site/ của bạn. Trên cùng có hai lớp ghi riêng, một của container my-site và một của container my-site-2, cùng đặt lên chồng layer dùng chung. Khung ghi nhớ bên phải: mỗi FROM, COPY, RUN tạo một layer; layer không bao giờ bị sửa; container ghi vào lớp ghi riêng; docker rm xóa lớp ghi còn image vẫn nguyên.](../../../assets/image-layers.png)

**Đọc hiểu hình:** hai container từ cùng một image **dùng chung** các layer chỉ đọc, chỉ có lớp ghi là riêng. Vì vậy chạy 10 container từ một image không tốn gấp 10 lần ổ đĩa.

Xem các layer bằng lệnh history (*lịch sử*), mỗi dòng là một bước đã tạo ra image:

```bash
docker history my-site:dev
```

```text
IMAGE          CREATED         CREATED BY                                      SIZE      COMMENT
4b94d65cdf41   4 seconds ago   EXPOSE [80/tcp]                                 0B        buildkit.dockerfile.v0
<missing>      4 seconds ago   COPY site/ /usr/share/nginx/html/ # buildkit    28.7kB    buildkit.dockerfile.v0
<missing>      5 days ago      RUN /bin/sh -c set -x     && apkArch="$(cat …   51.8MB    buildkit.dockerfile.v0
…
```

**Đọc hiểu:** đọc từ dưới lên là thứ tự build. Hai dòng trên cùng là của **bạn** (`COPY` nặng 28.7 kB, `EXPOSE` 0 B vì chỉ là ghi chú). Các dòng dưới đến từ image `nginx:1.30-alpine`. `<missing>` không phải lỗi, bỏ qua được.

## 2. Cache: dùng lại layer cũ

Build lại mà không sửa gì:

```bash
docker build -t my-site:dev .
```

```text
 => [1/2] FROM docker.io/library/nginx:1.30-alpine@sha256:8eb2b5…
 => CACHED [2/2] COPY site/ /usr/share/nginx/html/
```

**Đọc hiểu:** `CACHED` nghĩa là **đầu vào** của bước này (lệnh và các file được chép) **giống hệt** lần trước, nên Docker lấy lại layer cũ trong **cache** (*bộ nhớ đệm*) thay vì làm lại. Sửa một chữ trong `site/index.html` rồi build lại: dòng `COPY` **không còn** `CACHED`, vì file đã đổi.

Luật quan trọng nhất của cache:

> **Một bước thay đổi thì nó và MỌI bước sau nó đều phải chạy lại.**

Lý do: mỗi layer xây **lên trên** layer trước, giống tầng bánh dưới thay thì phải làm lại các tầng trên.

## 3. Thứ tự lệnh: ít đổi ở trên, hay đổi ở dưới

Trang web tĩnh chỉ có một bước `COPY`, nên chưa thấy rõ. Với một ứng dụng Node.js thì khác. Hai lệnh mới, chỉ cần hiểu để đọc ví dụ:

- `WORKDIR /app` (*working directory*, thư mục làm việc): các lệnh sau chạy trong thư mục `/app` của image, tự tạo nếu chưa có.
- `RUN <lệnh>` (*chạy*): chạy một câu lệnh **lúc build**, kết quả lưu thành một layer. Ví dụ `RUN npm ci` cài thư viện Node, thường mất vài phút.

Thứ tự **sai**:

```dockerfile
FROM node:24-alpine
WORKDIR /app
COPY . .
RUN npm ci
```

Thứ tự **đúng**:

```dockerfile
FROM node:24-alpine
WORKDIR /app
# 1. Chép file khai báo thư viện rồi cài thư viện (ít đổi, chậm)
COPY package.json package-lock.json ./
RUN npm ci
# 2. Rồi mới chép code, thứ bạn sửa mỗi ngày (hay đổi, nhanh)
COPY . .
```

**Đọc hiểu:**

- Bản sai: sửa **một dòng code** là `COPY . .` đổi, kéo theo `RUN npm ci` chạy lại. Mỗi lần build mất vài phút.
- Bản đúng: sửa code thì chỉ `COPY . .` chạy lại, `npm ci` vẫn `CACHED`. Build còn vài giây. Chỉ khi bạn thêm thư viện (đổi `package.json`) thì `npm ci` mới chạy lại.

Bạn không cần chạy ví dụ này. Chỉ cần nhớ: **thứ ít đổi để lên trên, thứ hay đổi để xuống dưới.**

## 4. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "Ghi file trong container là ghi vào image" | Ghi vào lớp ghi của container, mất khi `docker rm` |
| "`CACHED` nghĩa là build bị lỗi, dùng bản cũ" | `CACHED` là tốt: đầu vào không đổi nên kết quả không đổi |
| "Thứ tự trong Dockerfile không quan trọng" | Sai thứ tự làm mất cache, build chậm hơn nhiều lần |

## 5. Ngoài thực tế

Một Dockerfile sai thứ tự có thể làm mỗi lần CI chạy chậm thêm vài phút, nhân với hàng chục lần push mỗi ngày. Khi review pull request có sửa Dockerfile, người review thường hỏi: "bước chậm có nằm trên bước hay đổi không?".

## 6. Khi bị lỗi

| Triệu chứng | Cách sửa |
| --- | --- |
| Build xong mà trang vẫn cũ | Chạy container mới từ image mới: `docker rm -f my-site` rồi `docker run` lại |
| Build lần nào cũng chậm như lần đầu | Đưa bước chậm lên trên bước hay đổi, như [mục 3](#3-thứ-tự-lệnh-ít-đổi-ở-trên-hay-đổi-ở-dưới) |
| Nghi cache cũ gây lỗi lạ | Build lại từ đầu: `docker build --no-cache -t my-site:dev .` |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Image là chồng layer chỉ đọc; mỗi `FROM`, `COPY`, `RUN` tạo một layer.
- Mỗi container có thêm một lớp ghi riêng ở trên, mất khi xóa container.
- Bước có đầu vào không đổi được lấy từ cache (`CACHED`); một bước đổi thì các bước sau chạy lại.
- Ít đổi để trên, hay đổi để dưới.
