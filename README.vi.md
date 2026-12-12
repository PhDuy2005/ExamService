# BHP Website — Exam Service

[English](README.md) · **Tiếng Việt**

Exam Service quản lý nghiệp vụ đánh giá: ngân hàng câu hỏi, công bố đề, lượt làm trực tuyến, snapshot đáp án và chấm điểm cuối cùng. Với bài thi trên giấy, dịch vụ nhận PDF, tạo job chấm bất đồng bộ, nhận kết quả nhận dạng thô theo từng trang từ Scoring Service, phân giải danh tính thí sinh qua Management Service, sau đó áp dụng đáp án và quy tắc tính điểm của đề thi.

[Kiến trúc hệ thống và tài liệu tích hợp](https://github.com/PhDuy2005/DoAn1_BhpWebsite)

## Mục lục

- [Trách nhiệm và luồng nghiệp vụ](#trách-nhiệm-và-luồng-nghiệp-vụ)
- [Công nghệ và điều kiện cần](#công-nghệ-và-điều-kiện-cần)
- [Chạy cùng repository tích hợp](#chạy-cùng-repository-tích-hợp)
- [Phát triển độc lập](#phát-triển-độc-lập)
- [Cấu hình và giới hạn tải tệp](#cấu-hình-và-giới-hạn-tải-tệp)
- [API tiêu biểu](#api-tiêu-biểu)
- [Build và CI](#build-và-ci)

## Trách nhiệm và luồng nghiệp vụ

- Quản lý câu hỏi MCQ, TFQ, SAQ, nhóm câu hỏi tái sử dụng, công bố đề và điều kiện mở lượt làm.
- Chụp snapshot câu hỏi và điểm cho lượt làm; lưu lịch sử đáp án, thao tác nộp bài và tự động nộp theo lịch.
- Tạo đề thi có thể in và nhập đáp án đã quét.
- Chấm đáp án MCQ, TFQ, SAQ đã nhận dạng theo đáp án của Exam Service. Scoring Service phát hiện dấu và trả đáp án thô có cấu trúc; dịch vụ này không xác định đúng sai hay điểm cuối cùng.
- Xử lý OMR bất đồng bộ. `POST /api/v1/omr/scoring-jobs` trả `202 Accepted`; truy vấn `GET /api/v1/omr/scoring-jobs/{jobUuid}` để xem trạng thái job và từng trang. Job có thể ở trạng thái `COMPLETED` dù một hoặc nhiều kết quả trang là `FAILED`; cần kiểm tra `completedCount`, `failedCount` và `results`.

Worker gọi server stream `ScoringNormalService.ReadOmr` của Scoring Service. Với mỗi trang thành công, worker phân giải mã học sinh theo năm học của đề, nhập đáp án nhận dạng và lưu kết quả chấm; lỗi nhận dạng, không phân giải được học sinh hoặc lỗi nhập dữ liệu được lưu thành kết quả trang thất bại. Lỗi ở tầng kết nối hoặc worker làm job thất bại. Xem [luồng hệ thống](https://github.com/PhDuy2005/DoAn1_BhpWebsite#key-workflows) và [luồng tiếng Việt](https://github.com/PhDuy2005/DoAn1_BhpWebsite/blob/main/README.vi.md#lu%E1%BB%93ng-nghi%E1%BB%87p-v%E1%BB%A5-ch%C3%ADnh).

## Công nghệ và điều kiện cần

Java 17 · Spring Boot 4 · Spring Data JPA · Spring Security · MySQL · gRPC / Protocol Buffers · PDFBox · Gradle Wrapper.

Phát triển độc lập cần JDK 17 và Gradle Wrapper có sẵn trong repository; cần cơ sở dữ liệu MySQL và định nghĩa Protocol Buffer dùng chung trong repository tích hợp tại `../../proto`. Luồng OMR còn cần kết nối được đến Management và Scoring Service qua gRPC, cùng đường dẫn lưu trữ được chia sẻ với Scoring Service. Cấu hình font dùng tạo đề thành đường dẫn đến tệp font có trên máy. Triển khai bằng Docker được cấu hình từ repository tích hợp nên không cần JDK cài ở máy host.

## Chạy cùng repository tích hợp

Cách chạy tích hợp đặt cấu hình dịch vụ, hợp đồng protobuf và volume lưu trữ dùng chung cùng nhau:

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# Điền giá trị phát triển local vào .env trước khi khởi chạy.
docker compose up --build -d
```

Xem [hướng dẫn Docker](https://github.com/PhDuy2005/DoAn1_BhpWebsite/blob/main/DOCKER.md) để khởi tạo, kiểm tra trạng thái sẵn sàng và dừng dịch vụ. API có tại `http://localhost:8080/swagger-ui.html` nếu cổng cấu hình đang khả dụng.

## Phát triển độc lập

Clone repository tích hợp kèm submodule để có thư mục `proto/` và mã nguồn dịch vụ liên quan. Khởi tạo schema MySQL `exam_service` theo hướng dẫn database của dự án tích hợp, đặt các biến môi trường cần thiết bên dưới, rồi chạy tại `ExamService/ExamService/`:

```bash
./gradlew bootRun
# Windows PowerShell
./gradlew.bat bootRun
```

Muốn chạy đầy đủ luồng OMR, cần khởi động MySQL, Management Service, Scoring Service và Exam Service; các dịch vụ phải truy cập cùng tệp lưu trữ. Build Gradle local cũng cần tệp `proto/` trong repository tích hợp tại đúng đường dẫn tương đối mà `build.gradle.kts` tham chiếu.

## Cấu hình và giới hạn tải tệp

Đặt giá trị trong biến môi trường tiến trình hoặc cấu hình chạy của IDE. Docker Compose đọc `.env` tại root của repository tích hợp; Spring Boot chạy độc lập không tự nạp tệp đó. Các giá trị dự phòng trong `application.properties` chỉ phục vụ phát triển: hãy cung cấp thông tin đăng nhập local và JWT secret riêng qua biến môi trường. Không dùng thông tin mẫu hoặc fallback trong repository ngoài môi trường phát triển cô lập.

| Biến | Mặc định hoặc hướng dẫn |
| --- | --- |
| `EXAMSERVICE_SERVER_PORT` | `8080` |
| `EXAMSERVICE_DB_URL` | `jdbc:mysql://localhost:3306/exam_service` |
| `EXAMSERVICE_DB_USERNAME`, `EXAMSERVICE_DB_PASSWORD` | Cung cấp thông tin đăng nhập MySQL local; có hỗ trợ alias `EXAM_DB_USERNAME`, `EXAM_DB_ROOT_PASSWORD`. |
| `EXAMSERVICE_JWT_BASE64_SECRET` hoặc `JWT_SECRET` | Dùng cùng khóa ký với Management Service trong môi trường phát triển tích hợp. |
| `EXAMSERVICE_STORAGE_ROOT_PATH` | Đường dẫn tuyệt đối có quyền ghi, được mount và chia sẻ với Scoring Service. |
| `EXAMSERVICE_EXAM_PAPER_FONT_PATH` | Đường dẫn đến tệp font đã cài; mặc định chỉ phù hợp Windows. |
| `EXAMSERVICE_MANAGEMENT_SERVICE_HOST`, `EXAMSERVICE_MANAGEMENT_SERVICE_PORT` | Mặc định `localhost`, `9092`. |
| `EXAMSERVICE_SCORING_SERVICE_HOST`, `EXAMSERVICE_SCORING_SERVICE_PORT` | Mặc định `localhost`, `50051`. |
| `EXAMSERVICE_SCORING_SERVICE_TIMEOUT_SECONDS`, `EXAMSERVICE_MANAGEMENT_SERVICE_TIMEOUT_SECONDS` | Deadline gRPC; mặc định lần lượt `90` và `20`. |
| `EXAMSERVICE_MULTIPART_MAX_FILE_SIZE`, `EXAMSERVICE_MULTIPART_MAX_REQUEST_SIZE` | Giới hạn multipart của dịch vụ; mỗi giới hạn mặc định `50MB`. |

Endpoint tạo job OMR chỉ nhận PDF. Mặc định Docker Compose tích hợp cho phép Gateway nhận tệp tối đa `100MB`, request tối đa `110MB`, trong khi Exam Service giới hạn lần lượt `50MB` và `50MB`. Vì vậy Exam Service là giới hạn chặt hơn trên route này; overhead multipart được tính vào trần request, nên tệp đúng `50MB` có thể làm request vượt giới hạn. Reverse proxy hoặc môi trường triển khai có thể đặt mức thấp hơn. PDF nhiều trang cũng cần đủ thời gian xử lý và kho lưu trữ dùng chung; tại đây không cấu hình số trang tối đa. Hãy xác nhận giới hạn triển khai trước khi tải tệp lớn.

## API tiêu biểu

| Method | Đường dẫn | Ghi chú |
| --- | --- | --- |
| `POST`, `GET` | `/api/v1/exams` | Tạo và liệt kê đề thi. |
| `GET` | `/api/v1/exams/{examUuid}` | Lấy thông tin đề. |
| `POST` | `/api/v1/student/exams/{examUuid}/attempts` | Bắt đầu lượt làm trực tuyến. |
| `POST` | `/api/v1/student/attempts/{attemptUuid}/answers` | Lưu câu trả lời. |
| `POST` | `/api/v1/student/attempts/{attemptUuid}/submit` | Nộp bài. |
| `POST` | `/api/v1/omr/scoring-jobs` | Trường multipart: `file` (PDF) và `examUuid`; trả `202 Accepted`. |
| `GET` | `/api/v1/omr/scoring-jobs/{jobUuid}` | Xem trạng thái job, số lượng và kết quả từng trang theo thứ tự. |

Giao diện OpenAPI ở `/swagger-ui.html`. Mã nguồn Java trong `src/main/java/com/DoAn1/examservice/`; hợp đồng OMR dùng chung tại `proto/scoring/v1/scoring_normal.proto` trong repository tích hợp.

## Build và CI

```bash
./gradlew clean build
```

Đây là lệnh build CI của repository. Lệnh chưa được chạy trong quá trình cập nhật tài liệu này. CI checkout hợp đồng protobuf dùng chung, cài JDK 17 rồi chạy Gradle build và test; token CI cần quyền truy cập repository tích hợp để checkout proto.
