---
uid: ae6b6c63-4c17-459a-a574-a2e1767e79c5
slug: project-guide
title: "Hướng dẫn dự án cuối"
estimatedMinutes: 10
objectives:
  - "Biết dự án cuối cần những gì: đánh bóng stack đã làm ở chương 5–7"
  - "Viết README để người lạ clone về là chạy được"
  - "Tự kiểm tra bài trên một bản clone mới trước khi nộp"
prerequisites:
  - docker-basics/registry/versions-and-pull
  - docker-basics/compose-in-practice/compose-debugging
authors: [github:TienNHM]
terms: [README, rubric]
---

# Hướng dẫn dự án cuối

Dự án cuối **không phải dự án mới**. Bạn lấy repo trang web + Umami + Postgres đã làm ở chương 5–6, đưa image lên GHCR như [chương 7](../../07-registry/lessons/01-push-to-ghcr.md), rồi đánh bóng để người khác mở ra là hiểu, clone về là chạy được.

## 1. Bài nộp cần có

| Yêu cầu | Học ở chương |
| --- | --- |
| `compose.yaml` chạy 3 service `web`, `umami`, `db` | 5 |
| Mọi image có **tag cụ thể** | 2 |
| `.dockerignore` có `.git` và `.env` | 3 |
| `db` dùng **named volume**, không mở `ports` | 4, 5 |
| Mật khẩu trong `.env` (ngoài Git), có `.env.example` | 6 |
| **Healthcheck** cho `web`, `umami`, `db`; `umami` chờ `db` bằng `condition: service_healthy` | 6 |
| Image trang web trên **GHCR**, tag semver, package public, chạy được trên máy Intel/AMD | 7 |
| **README** đủ để người lạ chạy được | 8 |

Hầu hết các dòng bạn đã làm trong bài [Stack Compose chạy được trên máy người khác](../../06-compose-in-practice/exercises/compose-hardening/statement.md) (chương 6). Dùng Mac chip Apple thì build image với `--platform linux/amd64` (chương 7, bài [Phiên bản, digest và pull](../../07-registry/lessons/02-versions-and-pull.md#3-pull-trên-một-máy-khác), hộp Mac chip Apple) để mentor chạy được.

**Điểm cộng (không bắt buộc):** chép thư mục `hello-go` của [chương 3](../../03-smaller-images/lessons/01-multi-stage.md#2-chuẩn-bị-ứng-dụng) (Dockerfile multi-stage, chạy bằng user không phải root) vào repo, rồi thêm một service:

```yaml
  hello:
    build: ./hello-go
    ports:
      - "8081:8080"
```

**Đọc hiểu:** `build: ./hello-go` build từ thư mục con đó. Chương trình Go nghe cổng 8080 bên trong; cổng 8080 trên máy đã dành cho `web`, nên mở ra 8081.

```mermaid
flowchart LR
  B["Trình duyệt"] -- "localhost:8080" --> W["web<br/>nginx + site/"]
  B -- "localhost:3000" --> U["umami"]
  U -- "db:5432" --> D["db<br/>postgres"]
  D --- V[("umami-db")]
  B -. "localhost:8081<br/>(điểm cộng)" .-> G["hello<br/>Go, user app"]
```

Sơ đồ như trên nên nằm luôn trong README: người đọc hiểu hệ thống trong 10 giây.

## 2. README

**README** (*đọc tôi*) là trang đầu tiên người khác (và mentor) đọc. Viết cho người **chưa từng thấy repo**:

1. **Tên và một câu mô tả**, kèm **sơ đồ** các service.
2. **Chạy trên máy**: từ `git clone` tới mở các trang, có bước tạo `.env`.
3. **Các cổng và tài khoản mặc định**, nhắc đổi mật khẩu admin Umami.
4. **Chạy image từ GHCR**: lệnh `docker pull`, `docker run`, link package.
5. **Gỡ lỗi**: 1–2 lỗi bạn đã thật sự gặp và cách sửa.

Mẫu mục "Chạy trên máy":

````markdown
## Chạy trên máy

Cần Docker Desktop.

```bash
git clone https://github.com/ten-ban/my-site.git
cd my-site
cp .env.example .env        # PowerShell: Copy-Item .env.example .env
# mở .env, đổi mật khẩu
docker compose up -d --wait
```

- Trang web: http://localhost:8080
- Umami: http://localhost:3000 (lần đầu đăng nhập admin / umami, đổi mật khẩu ngay)

Dừng: `docker compose down`. Xóa cả dữ liệu: `docker compose down -v`.
````

## 3. Tự kiểm tra trước khi nộp

Làm trên một thư mục **mới clone**, không phải thư mục bạn đang làm việc:

```bash
git clone https://github.com/ten-ban/my-site.git kiem-tra
cd kiem-tra
cp .env.example .env
docker compose up -d --wait
docker compose ps
git log --all --oneline -- .env
docker compose down -v
```

**Đọc hiểu:** clone mới bảo đảm repo không phụ thuộc file chỉ có trên máy bạn (quên commit `site/style.css` là lỗi rất hay gặp). `up -d --wait` phải xong không lỗi, `ps` thấy mọi service `healthy`. `git log … -- .env` phải **không in gì**: chưa commit nào từng chứa `.env`.

Thêm: `docker logout ghcr.io` rồi `docker pull` image của bạn vẫn được (package public).

## 4. Rubric

Mentor chấm theo **rubric** (*bảng tiêu chí chấm*) trong bài tập [Dự án cuối](../exercises/final-project/statement.md). Đọc rubric **trước** khi làm: chạy được trên bản clone mới và không lộ bí mật là hai tiêu chí nặng nhất.

## 5. Ngoài thực tế

Repo bạn vừa làm có đúng hình dạng của một dịch vụ thật: code, Dockerfile, `compose.yaml`, `.env.example`, README, image có phiên bản trên registry. Khi đi phỏng vấn thực tập, một repo như vậy, chạy được bằng một lệnh, nói về bạn nhiều hơn một dòng "biết Docker" trong CV.

> **Học tiếp ở track [Docker nâng cao](https://learn.hcmute-dsc.io.vn/tracks/docker-intermediate):** nâng cấp chính dự án này với Compose Watch, image an toàn hơn và image nhiều nền tảng.

## 6. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| Bản clone mới thiếu file, build lỗi `not found` | `git status` ở thư mục gốc; commit file thiếu |
| Mentor pull image báo `denied` | Package còn private: đổi sang public ([chương 7](../../07-registry/lessons/01-push-to-ghcr.md#6-xem-và-đổi-visibility)) |
| Lỗi khác, hoặc chưa hiểu vì sao | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Dự án cuối = stack chương 5–7 được đánh bóng: chạy từ bản clone mới, `.env` ngoài Git, healthcheck, image trên GHCR, README.
- Tự kiểm tra trên bản clone mới; `.env` không bao giờ có trong lịch sử Git.
- Đọc rubric trước khi làm.
