## Tài liệu chính thức của Docker

- [Docker docs: Get started](https://docs.docker.com/get-started/): nhập môn chính thức, có phần giải thích image, container, registry.
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/): mọi lệnh trong Dockerfile (chương 2–3).
- [Docker build cache](https://docs.docker.com/build/cache/): layer và cache, kỹ hơn [chương 2](../modules/02-dockerfile/lessons/02-layers-cache.md).
- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/) và [Build context, .dockerignore](https://docs.docker.com/build/concepts/context/): [chương 3](../modules/03-smaller-images/lessons/01-multi-stage.md).
- [Volumes](https://docs.docker.com/engine/storage/volumes/) và [Networking](https://docs.docker.com/engine/network/): [chương 4](../modules/04-volumes-networks/lessons/01-volumes.md).
- [Compose file reference](https://docs.docker.com/reference/compose-file/): mọi khóa trong `compose.yaml` (chương 5–6).
- [Startup order trong Compose](https://docs.docker.com/compose/how-tos/startup-order/): `depends_on` và `condition: service_healthy` ([chương 6](../modules/06-compose-in-practice/lessons/02-healthcheck.md)).
- [Environment variables trong Compose](https://docs.docker.com/compose/how-tos/environment-variables/): `.env`, `env_file`, `${...}` ([chương 6](../modules/06-compose-in-practice/lessons/01-env-files.md)).

## Image dùng trong track

Trang mỗi image có danh sách tag, biến môi trường và thư mục dữ liệu:

- [nginx](https://hub.docker.com/_/nginx), [postgres](https://hub.docker.com/_/postgres), [alpine](https://hub.docker.com/_/alpine), [golang](https://hub.docker.com/_/golang).
- [Umami docs](https://umami.is/docs) và [Umami trên GitHub](https://github.com/umami-software/umami): cài đặt, mã theo dõi, các bản phát hành.

## Registry

- [Working with the Container registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry): GHCR, đăng nhập, quyền và visibility ([chương 7](../modules/07-registry/lessons/01-push-to-ghcr.md)).
- [Managing your personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens): tạo và thu hồi PAT.
- [Docker Hub quickstart](https://docs.docker.com/docker-hub/quickstart/): đưa image lên Docker Hub.
- [Semantic Versioning](https://semver.org/lang/vi/): quy ước đánh số phiên bản, có bản tiếng Việt.

## Học tiếp

- [Docker Learn: All guides](https://docs.docker.com/learn/content/): các guide thực hành chính thức của Docker. Chọn bộ lọc **Level: Beginner** để thấy bài vừa sức, ví dụ viết Dockerfile cho một app Node.js thật. Muốn đóng gói app của chính bạn thì bắt đầu từ đây.
- Track [Docker nâng cao](https://learn.hcmute-dsc.io.vn/tracks/docker-intermediate) trên Learning Hub: Compose Watch, image an toàn hơn, image nhiều nền tảng, digest.
- Muốn để máy tự build và đẩy image mỗi lần push code: học [GitHub Actions cơ bản](/tracks/github-actions-basics), rồi dùng action [`docker/build-push-action`](https://github.com/docker/build-push-action).
