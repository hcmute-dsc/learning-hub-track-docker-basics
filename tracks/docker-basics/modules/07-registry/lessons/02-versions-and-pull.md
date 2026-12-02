---
uid: 784aa146-b0f5-427d-b197-8874c5be21ce
slug: versions-and-pull
title: "Phiên bản, digest và pull trên máy khác"
estimatedMinutes: 20
objectives:
  - "Đánh số phiên bản theo semver và biết khi nào tăng số nào"
  - "Push nhiều tag cho một bản phát hành và hiểu vì sao latest không đủ"
  - "Pull và chạy image từ GHCR trên một máy khác"
prerequisites:
  - docker-basics/registry/push-to-ghcr
authors: [github:TienNHM]
terms: [semver, digest, visibility]
---

# Phiên bản, digest và pull trên máy khác

[Bài trước](01-push-to-ghcr.md) push `ghcr.io/ten-ban/my-site:1.0.0`. Bài này trả lời: lần sau sửa trang thì đặt tag gì, và người khác pull về chạy thế nào?

## 1. Semver: ba con số có nghĩa

**Semver** (*semantic versioning*, đánh số phiên bản theo ngữ nghĩa) viết phiên bản dạng `MAJOR.MINOR.PATCH`, ví dụ `1.4.2`:

| Phần | Tăng khi | Ví dụ với trang web | Từ `1.4.2` thành |
| --- | --- | --- | --- |
| **PATCH** (*bản vá*) | Sửa lỗi, không đổi cách dùng | sửa lỗi chính tả | `1.4.3` |
| **MINOR** (*nhỏ*) | Thêm tính năng, cách dùng cũ vẫn chạy | thêm trang "Dự án" | `1.5.0` |
| **MAJOR** (*lớn*) | Thay đổi làm hỏng cách dùng cũ | đổi cổng từ 80 sang 8080 | `2.0.0` |

Tăng số trước thì **đưa các số sau về 0**.

## 2. Một bản phát hành, nhiều tag

```bash
docker build -t ghcr.io/ten-ban/my-site:1.1.0 .
docker tag ghcr.io/ten-ban/my-site:1.1.0 ghcr.io/ten-ban/my-site:latest
docker push ghcr.io/ten-ban/my-site:1.1.0
docker push ghcr.io/ten-ban/my-site:latest
```

**Đọc hiểu:** một image, hai nhãn. Push nhãn thứ hai rất nhanh vì mọi layer đã có trên registry.

| Người dùng pull | Nhận được | Hợp khi |
| --- | --- | --- |
| `my-site:1.1.0` | đúng bản này, **mãi mãi** | máy chủ thật, cần chắc chắn |
| `my-site:latest` | bản mới nhất, bất kể là gì | thử nhanh trên máy |

Khi push `1.1.1`, nhãn `latest` được **dời** sang image mới; `1.1.0` thì **không bao giờ dời**. Quy tắc nhóm: **tag phiên bản đầy đủ không bao giờ bị ghi đè.** Sửa gì thì tăng số.

**Digest** (*bản tóm tắt*) là mã `sha256:…` bạn thấy ở dòng cuối khi push: nó được tính từ chính nội dung image, nên nội dung khác một byte là digest khác. Tag có thể dời, còn digest của một image không bao giờ đổi.

## 3. Pull trên một máy khác

Chọn **một** cách: máy của bạn cùng nhóm, **GitHub Codespaces** (tab **Chuẩn bị máy**, [mục 5](../../../docs/setup.md#5-máy-yếu-hoặc-không-cài-được)), hoặc giả lập trên chính máy bạn:

```bash
docker image rm ghcr.io/ten-ban/my-site:1.1.0 ghcr.io/ten-ban/my-site:latest
docker logout ghcr.io
```

**Đọc hiểu:** gỡ các nhãn GHCR khỏi máy, và `logout` (*đăng xuất*) để pull **không** dùng quyền của bạn, giống một người lạ. Rồi:

```bash
docker pull ghcr.io/ten-ban/my-site:1.1.0
docker run -d --name from-ghcr -p 8080:80 ghcr.io/ten-ban/my-site:1.1.0
```

**Đọc hiểu:** `pull` tải image từ GHCR; package có **visibility** public thì không cần đăng nhập. Mở <http://localhost:8080>: trang của bạn, **không cần mã nguồn, không cần build**. Dọn: `docker rm -f from-ghcr`.

![Sơ đồ push và pull. Máy của bạn có image my-site:1.1.0, đăng nhập bằng PAT rồi docker push lên kho ghcr.io/ten-ban/my-site có các tag 1.0.0, 1.1.0, 1.1 và latest. Một máy khác như máy mentor hay máy chủ docker pull về rồi docker run thành container, không cần mã nguồn. Ghi chú: push luôn cần đăng nhập bằng token, pull package public thì không cần, token không bao giờ dán ra ngoài.](../../../assets/registry-push-pull.png)

> **Dùng Mac chip Apple (M1, M2…)?** Image build trên Mac là bản **arm64**; máy Windows của mentor (amd64) không chạy được. Thêm một cờ khi build, rồi push như thường:
>
> ```bash
> docker build --platform linux/amd64 -t ghcr.io/ten-ban/my-site:1.1.0 .
> ```
>
> `--platform linux/amd64` build bản cho máy Intel/AMD (qua giả lập, chậm hơn một chút). Máy Windows hay Linux thì bỏ qua hộp này.

## 4. Sai lầm thường gặp

- Chỉ push `latest` → không quay về được bản cũ. Luôn có tag phiên bản đầy đủ.
- Ghi đè `1.0.0` bằng code mới → hai máy cùng "1.0.0" mà khác nhau. Tăng số: `1.0.1`.
- Nghĩ đã có `latest` trên máy là bản mới nhất → máy giữ bản đã pull lần trước; `docker pull` lại.

## 5. Ngoài thực tế

Nhóm thường phát hành thế này: merge vào `main`, CI build và push `1.1.0` cùng `latest`, máy chủ chuyển sang `1.1.0`. Có lỗi thì **rollback** (*quay lui*): cho máy chủ chạy lại `1.0.0` trong vài giây, vì image đó vẫn nằm nguyên trên registry.

> **Học tiếp ở track [Docker nâng cao](https://learn.hcmute-dsc.io.vn/tracks/docker-intermediate):** ghim image bằng digest, và build một image cho nhiều loại CPU.

## 6. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `denied` / `unauthorized` khi pull | Package còn private: đổi sang public ([bài trước, mục 6](01-push-to-ghcr.md#6-xem-và-đổi-visibility)) |
| `manifest unknown` / `not found` | Sai tag, hoặc chưa push tag đó: xem tab Packages trên GitHub |
| `no matching manifest for linux/amd64` | Image build trên Mac chip Apple: người push build lại với `--platform linux/amd64` (hộp ở [mục 3](#3-pull-trên-một-máy-khác)) |
| Lỗi khác, hoặc chưa hiểu vì sao | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)). **Che token** trước khi gửi |

## Tóm tắt

- Semver `MAJOR.MINOR.PATCH`: sửa lỗi tăng PATCH, thêm tính năng tăng MINOR, phá cách dùng cũ tăng MAJOR.
- Một bản phát hành có thể có nhiều tag; tag phiên bản đầy đủ không bao giờ ghi đè.
- Public package: máy nào cũng `docker pull` rồi `docker run` được, không cần mã nguồn.
