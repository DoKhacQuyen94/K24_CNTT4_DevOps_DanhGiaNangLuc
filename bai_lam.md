# Bài làm DevOps – ShopLite

Họ tên: Đỗ Khắc Quyền
Mã sinh viên: PTIT-HN-208
Lớp: K24-CNTT4
Repository: https://github.com/DoKhacQuyen94/K24_CNTT4_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [ ] 4.2.2 docker-compose  - [ ] 4.2.3 CI

*(Ghi chú: Ở Pha 2 đã rà soát sửa lại các lỗi nhỏ ở Pha 1 gồm tag `v1.1.0`, cổng `8082` của Nginx, cổng `5434:5432` của PostgreSQL và hoàn thiện 4.2.2, 4.2.3, 4.3).*

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Container `db` không khởi động được, báo thiếu `POSTGRES_PASSWORD` (`docker compose -f junior/docker-compose.yml logs db`) | `junior/docker-compose.yml` đọc biến `${POSTGRES_PASSWORD}` trong khi `junior/.env.example` và dịch vụ `app` dùng khoá `DB_PASSWORD` | Đổi `POSTGRES_PASSWORD: ${DB_PASSWORD}` và giữ `junior/.env.example` đúng khoá `DB_PASSWORD` | `cp junior/.env.example junior/.env && docker compose -f junior/docker-compose.yml up -d db && docker compose -f junior/docker-compose.yml logs db` |
| 2 | Container `app` báo `UnknownHostException: postgres` / không kết nối được CSDL (`docker compose -f junior/docker-compose.yml logs app`) | Biến `DB_HOST` của `app` đặt là `postgres` trong khi tên dịch vụ CSDL trong compose là `db` | Đổi `DB_HOST: db` và thêm `DB_PORT: 5432` trong `junior/docker-compose.yml` | `docker compose -f junior/docker-compose.yml logs app` |
| 3 | Lần chạy đầu trên volume trống, `app` khởi động trước khi PostgreSQL sẵn sàng nên lỗi kết nối và phải khởi động lại (`docker compose -f junior/docker-compose.yml ps`) | `depends_on: [db]` chỉ chờ container `db` start chứ chưa chờ PostgreSQL nhận kết nối; `db` và `app` chưa có `healthcheck` | Thêm `healthcheck` dùng `pg_isready` cho `db`, `wget --spider /actuator/health` cho `app`; đặt `depends_on: db: condition: service_healthy` cho `app` và `app: condition: service_healthy` cho `proxy`; thêm `restart: unless-stopped` và `mem_limit: 512m` cho `app` | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build && docker compose -f junior/docker-compose.yml ps` (kiểm tra `db` và `app` đều `healthy`, `app` restart count = 0) |
| 4 | Container `proxy` (Nginx) crash ngay khi khởi động với lỗi `"server" directive is not allowed here in /etc/nginx/nginx.conf` (`docker compose -f junior/docker-compose.yml logs proxy`) | Mount `./nginx/default.conf:/etc/nginx/nginx.conf:ro` ghi đè tệp cấu hình gốc của Nginx bằng tệp chỉ chứa block `server {}` | Đổi đường dẫn mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml logs proxy` |
| 5 | Nginx báo lỗi `host not found in upstream "shop-app"` (`docker compose -f junior/docker-compose.yml logs proxy`) hoặc trả về 502 | Trong `junior/nginx/default.conf`, `proxy_pass` trỏ tới `http://shop-app:8080` trong khi tên dịch vụ trong compose là `app` | Đổi thành `proxy_pass http://app:8080;` | `curl -i http://localhost:8080/api/products` (trả 200) và `curl -s http://localhost:8080/actuator/health` (có `UP` và `db` là `UP`) |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai trigger sự kiện:** Đang dùng `on.push.branches: ['release-*']` thay vì tag ⇒ sửa thành `on.push.tags: ['release-*']`.
2. **Sai phiên bản Java:** Đang cài `java-version: '11'` trong khi `app/build.gradle` yêu cầu JDK 17 ⇒ sửa thành `java-version: '17'`.
3. **Sai thư mục chạy Gradle và thiếu cache:** Bước `./gradlew test` chạy ở thư mục gốc nên không tìm thấy `gradlew` ⇒ đặt `defaults.run.working-directory: app` và thêm `gradle/actions/setup-gradle@v4`.
4. **Thiếu quyền đẩy image lên GHCR:** `GITHUB_TOKEN` mặc định không có quyền ghi package ⇒ thêm `permissions: { contents: read, packages: write }`.
5. **Sai Docker build context:** Đang đặt `context: .` trong khi `Dockerfile` nằm trong thư mục `app/` ⇒ sửa thành `context: ./app` và thêm `docker/setup-buildx-action@v3`.
6. **Tên image chứa chữ hoa:** `github.repository_owner` (`DoKhacQuyen94`) có chữ in hoa làm Docker/GHCR báo lỗi invalid tag ⇒ thêm bước chuyển `repository_owner` sang chữ thường bằng `tr '[:upper:]' '[:lower:]'`.
7. **Nâng cao (4.3.4 c, d):** Tách riêng job `test` và cho job `image` phụ thuộc `needs: test` (chỉ đẩy image khi test xanh); gắn thêm tag `latest`; truyền `build-args: APP_VERSION=${{ github.ref_name }}` để `GET /api/version` trả đúng tên tag phát hành.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Đối chiếu bài làm trên repository với các tiêu chí của Đề bài số 02 xem còn thiếu hoặc sai những mục nào | AI chỉ ra 3 lỗi ở tầng Intern (nhầm tên tag `v1.0.0` thay vì `v1.1.0`, cổng Nginx `8081` thay vì `8082`, ngược cổng PostgreSQL `5432:5434` thay vì `5434:5432`) và chỉ ra mục 4.2.2 cần đặt ở thư mục gốc chứ không sửa vào `junior/` | **Giữ** toàn bộ góp ý sửa 3 lỗi Intern và tách riêng `docker-compose.yml` ở root vì đối chiếu lại PDF đề bài (Mục 4.1, 4.2.2, 5.1) hoàn toàn chính xác. |
| 2 | Viết `docker-compose.yml`, `.env.example` ở thư mục gốc (4.2.2) và workflow `.github/workflows/ci.yml` (4.2.3) | AI gợi ý dùng `postgres:16-alpine` với `healthcheck` (`pg_isready`), ánh xạ 4 biến từ `.env`, khai báo `volumes` và `networks` cấp gốc; workflow CI dùng `setup-java@v4` (JDK 17), `setup-gradle@v4` và `upload-artifact@v4` tên `shoplite-jar` | **Giữ** cấu trúc compose và CI vì khớp đúng yêu cầu Mục 4.2.2, 4.2.3 và Phụ lục 3; sẽ tự kiểm chứng bằng `docker compose up -d --build` trên Codespaces và xem tab Actions. |
| 3 | Phân tích và sửa các lỗi của hệ thống `junior/` (4.3.1) và pipeline `.github/workflows/release.yml` (4.3.2) | AI liệt kê 5 lỗi ở `junior/` (`DB_PASSWORD`, `DB_HOST`, `healthcheck`/`condition: service_healthy`, đường dẫn mount Nginx `/etc/nginx/conf.d/default.conf`, `proxy_pass http://app:8080`) và 7 lỗi ở `release.yml`, đồng thời gợi ý dùng `wget --spider` thay vì `curl` cho healthcheck vì image runtime là Alpine | **Giữ và kiểm chứng**: chọn `wget -q --spider` vì `eclipse-temurin:17-jre-alpine` không cài sẵn `curl`; khôi phục `junior/.env.example` về đúng khoá `DB_PASSWORD` như đề gốc kèm giá trị mặc định `${DB_NAME:-shoplite}` để chạy ổn định với `.env` của bộ chấm. |
