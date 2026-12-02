---
uid: 7fa4e6bc-6034-466d-924a-91c049220801
slug: env-files
title: "Mật khẩu ra .env, ngoài Git"
estimatedMinutes: 20
objectives:
  - "Chuyển mật khẩu từ compose.yaml ra file .env và không commit nó"
  - "Phân biệt ${BIEN} trong compose.yaml với env_file"
  - "Tạo .env.example cho người khác, và kiểm tra kết quả bằng docker compose config"
prerequisites:
  - docker-basics/compose/umami-postgres
authors: [github:TienNHM]
terms: [.env, variable substitution, env_file, .env.example, .gitignore]
---

# Mật khẩu ra .env, ngoài Git

`compose.yaml` của [chương 5](../../05-compose/lessons/02-umami-postgres.md) có mật khẩu nằm thẳng trong file, và file đó sẽ lên GitHub. Repo public thì mật khẩu **lộ cho cả thế giới**: có những con bot chuyên quét GitHub tìm mật khẩu, tính bằng phút.

Nguyên tắc: **cấu hình nằm trong Git; bí mật nằm ngoài Git.**

## 1. Hai chỗ, hai vai

```mermaid
flowchart LR
  subgraph G["Trong Git (ai cũng thấy)"]
    C["compose.yaml<br/>${POSTGRES_PASSWORD}"]
    E2[".env.example<br/>tên biến + giá trị giả"]
    GI[".gitignore<br/>có dòng .env"]
  end
  subgraph M["Chỉ trên máy bạn"]
    E[".env<br/>giá trị thật"]
  end
  E -- "Compose đọc, thay vào" --> C
  E2 -. "copy rồi sửa" .-> E
```

| File | Chứa | Commit? |
| --- | --- | --- |
| `compose.yaml` | cấu trúc hệ thống, **chỗ trống** `${…}` cho bí mật | Có |
| `.env` | giá trị thật: mật khẩu, khóa bí mật | **Không bao giờ** |
| `.env.example` | tên biến, giá trị giả | Có |
| `.gitignore` | dòng `.env` để Git bỏ qua nó | Có |

## 2. Tạo .env

Ở thư mục `my-site`, tạo file `.env` (tên bắt đầu bằng dấu chấm) bằng VS Code:

```text
POSTGRES_PASSWORD=doi-mat-khau-nay
APP_SECRET=doi-chuoi-ngau-nhien-nay
```

**Đọc hiểu:** mỗi dòng một cặp `TÊN=giá trị`, **không** có dấu cách quanh `=`, không cần nháy. Đổi hai giá trị thành chuỗi dài, khó đoán của riêng bạn.

**Mật khẩu chỉ dùng chữ cái, chữ số, `-` và `_`**, và dài (ví dụ 32 ký tự). [Mục 3](#3-thay-mật-khẩu-trong-composeyaml-bằng-chỗ-trống) ghép mật khẩu vào giữa `DATABASE_URL`, nơi `@ : / # ? %` có nghĩa riêng, còn `$` bị Compose hiểu là đầu một biến. Độ khó đoán đến từ độ dài, không cần ký tự lạ.

Tạo bằng trình soạn thảo, đừng bằng `echo … > .env` trong Windows PowerShell 5.1: nó ghi file mã hóa UTF-16, Compose đọc không được.

## 3. Thay mật khẩu trong compose.yaml bằng chỗ trống

```yaml
services:
  web:
    build: .
    ports:
      - "${WEB_PORT:-8080}:80"

  umami:
    image: ghcr.io/umami-software/umami:3.5.0
    ports:
      - "3000:3000"
    env_file: .env
    environment:
      DATABASE_URL: postgresql://umami:${POSTGRES_PASSWORD}@db:5432/umami
    depends_on:
      - db
    restart: on-failure

  db:
    image: postgres:18-alpine
    environment:
      POSTGRES_DB: umami
      POSTGRES_USER: umami
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - umami-db:/var/lib/postgresql

volumes:
  umami-db:
```

**Đọc hiểu:** có hai cơ chế, dễ nhầm:

| Cơ chế | Viết | Làm gì |
| --- | --- | --- |
| **Variable substitution** (*thay thế biến*) | `${POSTGRES_PASSWORD}` trong `compose.yaml` | Compose đọc `.env` **cạnh** `compose.yaml` và **thay chữ** trong file trước khi tạo container. Dùng để ghép giá trị vào chuỗi (`DATABASE_URL`) hay ở `ports` |
| **`env_file: .env`** | khóa trong service | Đưa **mọi dòng** của `.env` vào **bên trong** container, như nhiều `-e`. Umami đọc `APP_SECRET` theo cách này |

- `${WEB_PORT:-8080}`: dùng `WEB_PORT` nếu có, **không có thì `8080`** (`:-` = "nếu trống thì dùng"). Ai bị trùng cổng chỉ cần thêm `WEB_PORT=8081` vào `.env` của mình.
- Mật khẩu giờ chỉ viết **một lần**, cả `db` và `umami` cùng dùng: hết lỗi "hai chỗ không khớp".

## 4. Kiểm tra: docker compose config

```bash
docker compose config
```

**Đọc hiểu:** `config` in `compose.yaml` **sau khi** đã thay mọi `${…}`, và báo lỗi nếu file sai cú pháp. Không chạy container nào. Bạn sẽ thấy `DATABASE_URL: postgresql://umami:doi-mat-khau-nay@db:5432/umami`. Output có mật khẩu thật: **che đi** trước khi dán lên Discord.

## 5. Bắt đầu lại sạch sẽ

Volume của [chương 5](../../05-compose/lessons/02-umami-postgres.md) đã khởi tạo với mật khẩu cũ, và Postgres chỉ đặt mật khẩu **lần đầu** ([chương 4](../../04-volumes-networks/lessons/01-volumes.md)). Với mật khẩu mới, Umami sẽ bị từ chối. Xóa dữ liệu thử nghiệm và chạy lại:

```bash
docker compose down -v
docker compose up -d
```

## 6. Giữ .env ngoài Git

Tạo (hoặc sửa) file `.gitignore` ở gốc repo, thêm dòng `.env`. Thêm `.env` vào cả `.dockerignore` ([chương 3](../../03-smaller-images/lessons/02-dockerignore-non-root.md#3-dockerignore)) để nó không lọt vào image. Rồi tạo `.env.example` và **commit file này**:

```text
# Copy file này thành .env rồi đổi giá trị. KHÔNG commit .env.
POSTGRES_PASSWORD=doi-mat-khau-nay
APP_SECRET=doi-chuoi-ngau-nhien-nay
# Tuỳ chọn: đổi cổng trang web nếu 8080 đã bị dùng
# WEB_PORT=8081
```

Kiểm tra trước khi commit:

```bash
git status
```

**Đọc hiểu:** danh sách file **không được** có `.env`. Người khác clone repo về chỉ cần `cp .env.example .env` (`cp` = *copy*; PowerShell: `Copy-Item .env.example .env`) rồi sửa giá trị.

## 7. Sai lầm thường gặp

- Thêm `.gitignore` **sau khi** đã commit `.env` → mật khẩu đã nằm trong lịch sử. `git rm --cached .env`, commit, và **đổi mọi mật khẩu** trong đó.
- Dấu cách quanh `=` (`POSTGRES_PASSWORD = abc`) → biến sai. Viết liền.
- Nghĩ `env_file` làm luôn việc thay `${…}` → `${…}` trống. Thay chữ là do file `.env` cạnh `compose.yaml`.

## 8. Ngoài thực tế

Ở công ty, mỗi môi trường (dev, test, máy chủ thật) có bộ bí mật riêng, cất ở chỗ an toàn như secret manager của cloud hay GitHub Secrets; repo chỉ có `.env.example`. Khi một mật khẩu lỡ bị commit, việc đầu tiên là **đổi mật khẩu ngay**, rồi mới dọn lịch sử Git.

## 9. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `The "POSTGRES_PASSWORD" variable is not set` hoặc `env file …/.env not found` | Chưa có `.env` cạnh `compose.yaml`, hoặc sai tên biến: `cp .env.example .env`, so tên biến hai bên |
| `password authentication failed` | Volume cũ giữ mật khẩu cũ: `docker compose down -v` (mất dữ liệu thử) rồi `up -d` |
| `unexpected character` khi đọc `.env` | File tạo bằng `echo >` trong PowerShell 5.1: xóa, tạo lại bằng VS Code |
| Lỗi khác, hoặc chưa hiểu vì sao | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)). Nhớ **che mật khẩu** |

## Tóm tắt

- Bí mật nằm trong `.env`, có trong `.gitignore` và `.dockerignore`; `.env.example` được commit.
- `${BIEN}` thay chữ trong `compose.yaml` từ `.env`; `${BIEN:-mặc-định}` có giá trị dự phòng.
- `env_file: .env` đưa mọi biến vào bên trong container.
- `docker compose config` cho thấy file sau khi thay biến.
