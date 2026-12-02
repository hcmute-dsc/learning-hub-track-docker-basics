Làm lại hai bài của [chương 3](../../lessons/01-multi-stage.md) trên máy bạn, rồi áp dụng vào repo trang web của bạn. Đánh dấu từng mục khi xong.

## Việc cần làm

1. Trong thư mục `hello-go`, build cả hai image theo bài [Multi-stage build](../../lessons/01-multi-stage.md) và ghi lại kích thước. Số của bạn có thể khác bài học một chút; quan trọng là thấy chênh lệch nhiều lần.
2. Chạy `hello-go:multi` với `-p 8080:8080`, gọi thử bằng trình duyệt hoặc dòng lệnh:

   ```powershell os=windows
   curl.exe http://localhost:8080
   ```

   ```bash os=macos,linux
   curl http://localhost:8080
   ```

3. Làm thí nghiệm `.env` ở bài [.dockerignore và user không phải root](../../lessons/02-dockerignore-non-root.md#2-thử-một-file-bí-mật-lọt-vào-image): trước và sau khi có `.dockerignore`.
4. Mở repo trang web của [bài dự án chương 2](../../../02-dockerfile/exercises/dockerize-site/statement.md), thêm file `.dockerignore`:

   ```text
   .git
   **/.env
   ```

   Build lại và kiểm tra trang vẫn chạy. Commit và push file này.

5. **Tùy chọn:** chạy `whoami` trên hai image như mục "Thói quen tốt" của bài, thấy `root` và `app`.

## Tự kiểm tra hiểu bài

Trả lời được hai câu này bằng lời của bạn là đạt:

- Vì sao `hello-go:multi` nhỏ hơn `hello-go:single` nhiều như vậy?
- Nếu không có `.dockerignore`, file `.env` đi vào image theo đường nào?

<details>
<summary>Gợi ý nếu bị lỗi</summary>

- `"/out/hello": not found`: thiếu `--from=build` trong `COPY`.
- `port is already allocated`: container `hello` cũ còn chạy; `docker rm -f hello`.
- `/src` không có `.env` ngay từ đầu: kiểm tra bạn đã tạo `.env` trong đúng thư mục `hello-go`, và đang build bằng `-f Dockerfile.single`.
- Vẫn kẹt: nhắn mentor, công khai hay **nhắn riêng** đều được.

</details>
