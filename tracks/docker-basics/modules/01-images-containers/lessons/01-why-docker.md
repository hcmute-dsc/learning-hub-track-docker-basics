---
uid: 872e979c-8194-40c4-81d9-8f35a05269fd
slug: why-docker
title: "Docker để làm gì? Image, container và máy ảo"
estimatedMinutes: 15
objectives:
  - "Kể được vấn đề \"máy mình chạy được mà\" và cách Docker giải quyết nó"
  - "Phân biệt image, container và registry bằng ví dụ đời thường"
  - "Nói được container khác máy ảo ở đâu"
authors: [github:TienNHM]
terms: [Docker, image, container, registry, virtual machine, kernel, Docker Desktop, WSL, daemon]
---

# Docker để làm gì? Image, container và máy ảo

Bài này chỉ có một lệnh để kiểm tra cài đặt. Mục tiêu là nắm chắc ba chữ **image**, **container**, **registry**.

## 1. Vấn đề: "Máy mình chạy được mà!"

Nhóm bạn làm đồ án web. An dùng Node 22 và Postgres 18. Máy Bình có Node 18 và Postgres 14, clone về chạy thì lỗi. An nói: *"Máy mình chạy được mà!"*. Ứng dụng không chỉ là code, nó còn cần đúng **môi trường**: phiên bản ngôn ngữ, thư viện, database.

**Docker** (nghĩa đen: *công nhân bốc xếp ở bến cảng*) đóng gói **code cùng toàn bộ môi trường** thành một khối, rồi chạy khối đó giống hệt nhau trên mọi máy. Giống **thùng container chở hàng**: thùng có kích thước chuẩn nên tàu, xe nào cũng chở được, không cần biết bên trong là gì.

## 2. Ba khái niệm: image, container, registry

| Khái niệm | Nghĩa đen | Là gì | Ví dụ đời thường | Ví dụ lập trình |
| --- | --- | --- | --- | --- |
| **Image** | *ảnh, bản chụp* | Bản đóng gói **chỉ đọc**: hệ điều hành tối giản, phần mềm, file của bạn, lệnh khởi động | Công thức nấu ăn | Một **class** |
| **Container** | *thùng hàng* | Một bản **đang chạy** của image, có file và tiến trình riêng | Món ăn nấu từ công thức | Một **object** tạo từ class |
| **Registry** | *sổ đăng ký, kho* | Kho chứa image trên mạng để tải về và chia sẻ | Trang web chia sẻ công thức | Kho thư viện như npm, PyPI |

Từ **một** image chạy được **nhiều** container, không đụng nhau. Container ghi file thì ghi vào phần riêng của nó, image **không đổi**. Hai registry hay gặp là Docker Hub (mặc định) và GitHub Container Registry, viết tắt GHCR ([chương 7](../../07-registry/lessons/01-push-to-ghcr.md)).

```mermaid
flowchart LR
  R["Registry<br/>Docker Hub, GHCR"] -- "docker pull<br/>(tải về)" --> I["Image<br/>nginx:1.30-alpine<br/>chỉ đọc"]
  I -- "docker run" --> C1["Container web<br/>đang chạy"]
  I -- "docker run" --> C2["Container web2<br/>đang chạy"]
```

**Đọc hiểu sơ đồ:** `docker pull` (*pull* = kéo) tải image từ registry về máy. Mỗi lần `docker run` tạo một container mới từ image đó.

## 3. Tên image đọc thế nào

```text
nginx:1.30-alpine
ghcr.io/ten-ban/my-site:1.0.0
```

**Đọc hiểu:**

- Trước dấu `:` là **tên**, có thể kèm registry như `ghcr.io/ten-ban/`. Không ghi registry thì là Docker Hub.
- Sau dấu `:` là **tag** (*nhãn*), thường là phiên bản. `1.30-alpine` là nginx bản 1.30 trên Alpine Linux (một bản Linux rất nhỏ). [Chương 2](../../02-dockerfile/lessons/03-tags.md) nói kỹ về tag.

## 4. Container không phải máy ảo

Với hệ điều hành, một container chỉ là **một tiến trình bình thường** (như Chrome đang chạy), nhưng bị **cách ly**: nó chỉ thấy file, tiến trình và mạng của riêng nó. Mọi container trên một máy **dùng chung kernel** của máy đó. **Kernel** (*nhân, lõi*) là phần lõi của hệ điều hành, lo CPU, bộ nhớ, file và mạng.

**Máy ảo** (*virtual machine*, VM) thì chạy **một hệ điều hành đầy đủ, có kernel riêng** bên trong.

| | Máy ảo | Container |
| --- | --- | --- |
| Bên trong có | Cả một hệ điều hành, kernel riêng | Chỉ ứng dụng và thư viện của nó, dùng chung kernel |
| Dung lượng | Vài GB | Vài MB tới vài trăm MB |
| Khởi động | Cả phút | Vài giây |

Ví von: máy ảo là **xây thêm một căn nhà** (móng, điện, nước riêng). Container là **thuê một phòng trong chung cư**: khóa riêng, đồ đạc riêng, nhưng dùng chung móng, điện, nước của tòa nhà.

**Windows và macOS** không có kernel Linux. Vì vậy **Docker Desktop** chạy sẵn một máy Linux nhỏ ở bên dưới (trên Windows là **WSL** 2, *Windows Subsystem for Linux*, hệ thống con Linux cho Windows), và mọi container chạy trong đó.

```mermaid
flowchart LR
  T["Bạn gõ lệnh docker<br/>trong PowerShell / Terminal"] -- "gửi yêu cầu" --> D["Docker daemon<br/>chương trình chạy nền"]
  D -- "tải image, tạo container" --> C["Các container"]
```

**Đọc hiểu sơ đồ:** lệnh `docker` bạn gõ chỉ **gửi yêu cầu**. Việc thật do **daemon** (*chương trình chạy ngầm*) của Docker làm. Khi Docker Desktop chưa mở, lệnh báo `Cannot connect to the Docker daemon`: người gửi không tìm thấy người làm.

## 5. Kiểm tra cài đặt

Làm theo tab [**Chuẩn bị máy**](../../../docs/setup.md) của track nếu chưa cài. Rồi chạy:

```bash
docker run --rm hello-world
```

**Đọc hiểu:**

- `docker run`: tạo container từ image `hello-world` và chạy nó. Máy chưa có image thì Docker **tự pull** từ Docker Hub (dòng `Unable to find image … locally`).
- Container in `Hello from Docker!` rồi **tự kết thúc**, vì chương trình bên trong chỉ có việc in chữ.
- `--rm` (*remove*): xóa container ngay khi nó kết thúc.

## 6. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "Container là máy ảo nhẹ" | Container là **tiến trình** bị cách ly, dùng chung kernel |
| "Sửa file trong container là sửa image" | Container ghi vào phần riêng của nó, image không đổi |
| "Xóa container thì mất image" | Image vẫn còn; `docker run` lại là có container mới |

## 7. Ngoài thực tế

Ở công ty, người mới vào nhóm chạy một lệnh `docker compose up` ([chương 5](../../05-compose/lessons/01-compose-basics.md)) là có đủ database và backend, thay vì mất một ngày cài đặt. Máy CI (máy chạy kiểm tra tự động) build image và chạy test, rồi máy chủ `pull` đúng image đó về chạy. Thứ chạy trên máy chủ giống hệt thứ đã test.

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `Cannot connect to the Docker daemon` / `error during connect` | Mở Docker Desktop, chờ **Engine running** |
| `'docker' is not recognized` / `command not found` | Cài theo tab [**Chuẩn bị máy**](../../../docs/setup.md#2-cài-docker), rồi mở terminal mới |
| `WSL 2 installation is incomplete` | Tab **Chuẩn bị máy** → mục [Khi bị lỗi](../../../docs/setup.md#6-khi-bị-lỗi) |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Docker đóng gói code cùng môi trường để chạy giống nhau ở mọi máy.
- Image là bản đóng gói chỉ đọc (công thức); container là image đang chạy (món ăn); registry là kho image.
- Container là tiến trình bị cách ly, dùng chung kernel; máy ảo có hệ điều hành riêng.
- Trên Windows và macOS, Docker Desktop chạy một máy Linux nhỏ cho các container.
