---
uid: 6dda5653-90ab-4b79-be5f-91023e762ff7
slug: push-to-ghcr
title: "Push image lên GHCR"
estimatedMinutes: 25
objectives:
  - "Đặt tên image đúng dạng registry/namespace/tên:tag"
  - "Tạo Personal Access Token với quyền tối thiểu và đăng nhập ghcr.io mà không để lộ token"
  - "Push image lên GHCR, đổi visibility, và biết Docker Hub cũng làm giống vậy"
prerequisites:
  - docker-basics/dockerfile/tags
authors: [github:TienNHM]
terms: [GHCR, Docker Hub, namespace, PAT, login, push]
---

# Push image lên GHCR

Image `my-site` đang chỉ nằm trên máy bạn. Đưa lên **registry** ([chương 1](../../01-images-containers/lessons/01-why-docker.md#2-ba-khái-niệm-image-container-registry)) thì máy nào cũng `docker pull` về chạy được, đúng bản bạn đã thử.

**GHCR** (*GitHub Container Registry*, kho container của GitHub) ở địa chỉ `ghcr.io`, dùng tài khoản GitHub bạn đã có. Push cần đăng nhập; pull một image public thì không.

## 1. Tên image đầy đủ

Để push lên registry, tên image phải nói rõ **đi đâu**:

```text
ghcr.io/ten-ban/my-site:1.0.0
└──┬──┘ └──┬──┘ └──┬──┘ └─┬─┘
registry namespace  tên    tag
```

**Đọc hiểu:**

- `ghcr.io`: địa chỉ registry. Không ghi thì Docker hiểu là Docker Hub.
- `ten-ban`: **namespace** (*không gian tên*), ở GHCR là **tên tài khoản GitHub** của bạn. Thay `ten-ban` bằng tên GitHub của bạn trong mọi lệnh bài này.
- **Chỉ dùng chữ thường.** Tên GitHub `An-Nguyen` thì viết `an-nguyen`.

Build lại với tên đầy đủ, đứng trong thư mục `my-site`, để image khớp code hiện tại:

```bash
docker build -t ghcr.io/ten-ban/my-site:1.0.0 .
```

## 2. Vì sao cần token, không dùng mật khẩu

Push là **ghi** vào tài khoản của bạn, nên registry phải biết bạn là ai. GitHub **không** cho đăng nhập dòng lệnh bằng mật khẩu. Thay vào đó dùng **PAT** (*Personal Access Token*, mã truy cập cá nhân):

| | Mật khẩu tài khoản | PAT |
| --- | --- | --- |
| Làm được | Mọi thứ với tài khoản | Chỉ những quyền bạn chọn |
| Hết hạn | Không | Có, bạn đặt ngày |
| Lộ ra thì | Mất tài khoản | Thu hồi token đó, tài khoản vẫn an toàn |

## 3. Tạo PAT với quyền tối thiểu

1. GitHub: ảnh đại diện → **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**.
2. **Note**: `docker-basics ghcr`. **Expiration**: 30 ngày.
3. **Select scopes**: chỉ tích **`write:packages`** (tự kèm `read:packages`). Token có đúng quyền cần dùng: lộ ra thì thiệt hại nhỏ nhất.
4. **Generate token**, rồi **copy ngay**: GitHub chỉ hiện token **một lần**.

**Quy tắc bắt buộc:** **không** dán token vào Discord, bài nộp, README, ảnh chụp màn hình, file trong repo, hay hỏi AI kèm token. Lỡ dán ở đâu đó: vào trang token bấm **Delete** để thu hồi, rồi tạo token mới. Không có gì xấu hổ, quan trọng là thu hồi ngay.

## 4. Đăng nhập

```bash
docker login ghcr.io -u ten-ban
```

Docker hỏi `Password:`. **Dán token** (không phải mật khẩu GitHub) rồi Enter. Khi dán, màn hình **không hiện gì**: bình thường.

```text
Login Succeeded
```

**Đọc hiểu:**

- `login` (*đăng nhập*) lưu thông tin đăng nhập trên máy để `push` dùng. `-u` = *username*.
- Gõ token qua dấu nhắc để token **không nằm trong lịch sử lệnh**; đừng dùng `-p <token>`.
- Trên máy dùng chung (phòng lab, Codespaces), **luôn chạy `docker logout ghcr.io`** khi xong việc: lệnh này xóa token khỏi máy.

## 5. Push

```bash
docker push ghcr.io/ten-ban/my-site:1.0.0
```

**Đọc hiểu:** `push` (*đẩy*) tải image lên registry **từng layer một** ([chương 2](../../02-dockerfile/lessons/02-layers-cache.md)): mỗi dòng là một layer, lần đầu đều `Pushed`. Dòng cuối có `digest: sha256:…` ([bài sau](02-versions-and-pull.md)). Thêm tag `latest` cho cùng image rồi push:

```bash
docker tag ghcr.io/ten-ban/my-site:1.0.0 ghcr.io/ten-ban/my-site:latest
docker push ghcr.io/ten-ban/my-site:latest
```

Lần này mọi dòng là `Layer already exists`: registry đã có các layer, chỉ ghi thêm nhãn `latest`. Bản sửa sau cũng chỉ tải lên layer thay đổi.

Dùng Mac chip Apple (M1, M2…)? [Bài sau](02-versions-and-pull.md#3-pull-trên-một-máy-khác) có hộp nhỏ chỉ cách build cho máy Intel/AMD của mentor.

## 6. Xem và đổi visibility

Mở `https://github.com/ten-ban?tab=packages`: thấy package `my-site`. Image push từ máy bằng PAT tạo ra package **private** (*riêng tư*): chỉ bạn pull được.

| **Visibility** (*mức hiển thị*) | Public | Private |
| --- | --- | --- |
| Ai pull được | Mọi người, không cần đăng nhập | Chỉ người có quyền, phải `docker login` |
| Dùng khi | Dự án mở, bài nộp cho mentor | Dự án công ty |

Để mentor pull được: mở package → **Package settings** → **Change visibility** → **Public**. Trước khi đổi, nhớ [chương 3](../../03-smaller-images/lessons/02-dockerignore-non-root.md): image **không** được chứa `.env` hay bí mật nào.

## 7. Docker Hub thì sao?

**Docker Hub** (`docker.io`), nơi bạn vẫn pull `nginx`, `postgres`, cũng là một registry. Cách làm giống hệt: tạo token trong Account settings của Docker Hub, `docker login -u <tên-docker-hub>`, rồi push `<tên-docker-hub>/my-site:1.0.0` (không ghi registry). Khác lớn nhất: repo mới trên Docker Hub **mặc định public**, còn GHCR mặc định private.

## 8. Sai lầm thường gặp

- Push `my-site:1.0.0` (thiếu `ghcr.io/…`) → Docker cố push lên Docker Hub, bị từ chối.
- Dán mật khẩu GitHub thay vì token → `unauthorized`.
- Đổi package sang public khi image có `.env` → mật khẩu lộ cho mọi người. Kiểm tra `.dockerignore` trước.

## 9. Ngoài thực tế

Ở công ty, người ít khi tự push image cho máy chủ: máy CI build từ code đã review và push bằng token tự động, ngắn hạn, nên image luôn khớp một commit đã review. Track **GitHub Actions và Docker** dạy cách làm đó.

## 10. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `repository name must be lowercase` | Viết thường toàn bộ tên image |
| `denied: permission_denied` hoặc `unauthorized` | Token sai, hết hạn hoặc thiếu `write:packages`: tạo token mới, `docker login` lại |
| `denied: requested access to the resource is denied` | Namespace không phải tên GitHub của bạn, hoặc tên thiếu `ghcr.io/` |
| Lỗi khác, hoặc chưa hiểu vì sao | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)). **Che token** trước khi gửi |

## Tóm tắt

- Tên image để push: `registry/namespace/tên:tag`, chữ thường.
- Đăng nhập GHCR bằng PAT quyền `write:packages`, gõ qua dấu nhắc `Password:`; không bao giờ dán token ra ngoài.
- GHCR mặc định private; đổi sang public khi muốn người khác pull không cần đăng nhập.
