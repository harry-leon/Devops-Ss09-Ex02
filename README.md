# Bài tập 2: Container hóa ứng dụng Spring Boot Microservices (Vận dụng cơ bản)

- **Môn học:** Linux / DevOps
- **Bài tập:** Session 09 - Exercise 02 (`Ss09-Ex02`)
- **Môi trường thực nghiệm:** Windows / Linux Sandbox, Docker `29.8.1`, Git, GitHub CLI (`gh`)

---

## 1. Phân tích yêu cầu đề bài (Requirements Analysis)

### 1.1. Mục tiêu cốt lõi
- Hiểu và vận dụng chính xác các chỉ thị cơ bản trong `Dockerfile`: `FROM`, `WORKDIR`, `COPY`, `EXPOSE`, `ENTRYPOINT`.
- Đóng gói file thực thi `.jar` của Spring Boot Microservice (`payment-service-1.0.0.jar`, được build bởi Gradle tại `build/libs/`) thành Docker Image sẵn sàng triển khai lên server.

### 1.2. Công cụ & Công nghệ sử dụng
- **Docker Engine** (`docker build`, `docker run`, `docker images`)
- **Base Image:** `eclipse-temurin:17-jre-alpine` (chứa Java Runtime Environment 17 trên nền Alpine Linux gọn nhẹ)
- **Gradle Build Artifact:** `build/libs/payment-service-1.0.0.jar`

### 1.3. Ràng buộc kỹ thuật & Bảo mật
- **Base image tối giản:** Sử dụng `eclipse-temurin:17-jre-alpine` thay vì JDK đầy đủ giúp giảm kích thước image và thu hẹp bề mặt tấn công (attack surface).
- **Thư mục làm việc chuẩn:** Sử dụng `WORKDIR /app` để tách biệt ứng dụng khỏi thư mục gốc `/`.
- **Exec form cho `ENTRYPOINT`:** Sử dụng `ENTRYPOINT ["java", "-jar", "app.jar"]` để tiến trình Java chạy với `PID 1`, nhận trực tiếp tín hiệu `SIGTERM` khi container dừng (graceful shutdown).

---

## 2. Phân tích lý thuyết chuyên sâu

| Chỉ thị | Vai trò | Giải thích chi tiết |
| :--- | :--- | :--- |
| `FROM` | Khai báo Base Image | Khởi tạo layer nền tảng chứa JRE 17 trên Alpine Linux (`eclipse-temurin:17-jre-alpine`). |
| `WORKDIR` | Thiết lập thư mục làm việc | Tạo thư mục `/app` (nếu chưa tồn tại) và đặt làm thư mục hiện hành cho các lệnh `COPY`, `ENTRYPOINT`. |
| `COPY` | Sao chép artifact | Copy file `build/libs/payment-service-1.0.0.jar` từ host vào `/app/app.jar` trong container. |
| `EXPOSE` | Khai báo cổng mạng | Tài liệu hóa rằng container lắng nghe kết nối trên cổng `8080` để giao tiếp giữa các microservices. |
| `ENTRYPOINT` | Lệnh khởi chạy chính | Chạy `java -jar app.jar` ở dạng exec form khi container khởi động. |

---

## 3. Toàn văn mã nguồn `Dockerfile`

```dockerfile
# 1. Chọn base image chứa JRE 17 gọn nhẹ
FROM eclipse-temurin:17-jre-alpine

# 2. Tạo thư mục làm việc trong container
WORKDIR /app

# 3. Copy file jar từ thư mục build của Gradle vào container
COPY build/libs/payment-service-1.0.0.jar app.jar

# 4. Mở port 8080 để giao tiếp với các microservices khác
EXPOSE 8080

# 5. Lệnh khởi chạy ứng dụng Spring Boot
ENTRYPOINT ["java", "-jar", "app.jar"]
```

---

## 4. Hướng dẫn thực thi & Kiểm thử (Verification)

### Bước 1: Build ứng dụng Spring Boot bằng Gradle
```bash
./gradlew build
```
Kết quả sinh ra file `build/libs/payment-service-1.0.0.jar`.

### Bước 2: Build Docker Image
```bash
docker build -t payment-service:1.0.0 .
```

### Bước 3: Kiểm tra Image vừa tạo
```bash
docker images | grep payment-service
```

### Bước 4: Chạy Container kiểm thử
```bash
docker run -d -p 8080:8080 --name payment-service payment-service:1.0.0
docker ps
docker logs payment-service
```

---

## 5. Góc mở rộng & Câu hỏi phỏng vấn chuyên môn

1. **Tại sao nên dùng `eclipse-temurin:17-jre-alpine` thay vì `17-jdk`?**
   - Production chỉ cần JRE để chạy file `.jar`, không cần JDK (trình biên dịch `javac`). Bản `jre-alpine` nhỏ hơn đáng kể, giúp pull image nhanh hơn và giảm lỗ hổng bảo mật.
2. **Sự khác nhau giữa `ENTRYPOINT` và `CMD` khi chạy Spring Boot?**
   - `ENTRYPOINT ["java", "-jar", "app.jar"]` cố định lệnh thực thi chính của container. Nếu dùng `CMD`, người dùng có thể vô tình ghi đè toàn bộ lệnh khi truyền tham số vào `docker run`.
3. **Làm thế nào để tối ưu bảo mật hơn nữa cho Dockerfile này trong Production?**
   - Tạo non-root user (`adduser -S appuser`) và chuyển sang `USER appuser` trước khi chạy `ENTRYPOINT` để tuân thủ nguyên tắc **Least Privilege**.
