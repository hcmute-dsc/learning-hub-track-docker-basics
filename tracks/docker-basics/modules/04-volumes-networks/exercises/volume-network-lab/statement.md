Làm lại các thí nghiệm của hai bài [Volume](../../lessons/01-volumes.md) và [Network](../../lessons/02-networks.md) trên máy bạn, đúng thứ tự trong bài. Đánh dấu từng mục khi xong.

Mục tiêu không phải gõ lại lệnh, mà là **thấy tận mắt**: dữ liệu mất, dữ liệu còn, tên được tìm thấy, tên không được tìm thấy. Mỗi lần thấy kết quả, tự hỏi: "lớp ghi hay volume? cùng network hay không?".

## Bind mount: sửa là thấy

Làm [mục "Bind mount" của bài "Volume"](../../lessons/01-volumes.md#4-bind-mount-sửa-trang-web-thấy-ngay) với trang web `my-site` của [chương 2](../../../02-dockerfile/lessons/01-first-dockerfile.md):

1. Mở terminal trong thư mục `my-site`, chạy `docker run -d --name live -p 8082:80 -v ./site:/usr/share/nginx/html nginx:1.30-alpine`.
2. Mở <http://localhost:8082>, thấy trang của bạn.
3. Sửa một dòng chữ trong `site/index.html`, lưu file, bấm **F5**: chữ mới hiện ra ngay, không cần `docker build`.
4. Dọn: `docker rm -f live`.

## Tự kiểm tra hiểu bài

Vẽ ra giấy (hoặc nói thành lời) hai sơ đồ, không nhìn bài:

1. Container `db` lần 1, container `db` lần 2, và volume `pgdata`: mũi tên nào nối với cái gì?
2. Network `lab` có `db` và `psql`; một container ở ngoài; máy của bạn. Ai gọi được ai, qua tên gì, có cần `-p` không?

So lại với sơ đồ trong bài. Vẽ đúng là bạn đã sẵn sàng cho Compose ở [chương 5](../../../05-compose/lessons/01-compose-basics.md).

<details>
<summary>Gợi ý nếu bị lỗi</summary>

- `the database system is starting up`: chờ vài giây rồi chạy lại lệnh `exec`.
- `relation "notes" does not exist` dù đã có volume: kiểm tra đường dẫn `/var/lib/postgresql` và tên volume `pgdata` trong cả hai lệnh `run`.
- `could not translate host name "db"`: container `psql` thiếu `--network lab`.
- `volume is in use` khi dọn: xóa container `db` trước.
- Trang ở cổng 8082 báo `403 Forbidden`: terminal không đứng trong thư mục `my-site`; `cd` đúng chỗ rồi chạy lại.
- Vẫn kẹt: nhắn mentor, công khai hay **nhắn riêng** đều được.

</details>
