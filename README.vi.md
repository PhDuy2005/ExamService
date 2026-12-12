# BHP Website — Dịch vụ thi cử

[English](README.md) · **Tiếng Việt**



Dịch vụ nghiệp vụ đánh giá, quản lý câu hỏi, công bố đề thi, làm bài trực tuyến và chấm bài trên giấy. Dịch vụ sở hữu cơ sở dữ liệu thi cử và quy tắc chấm điểm cuối cùng, sử dụng dữ liệu OMR có cấu trúc từ Scoring Service.

[Kiến trúc hệ thống và tài liệu tích hợp](https://github.com/PhDuy2005/DoAn1_BhpWebsite/blob/main/README.vi.md)

## Chức năng

- Ngân hàng câu hỏi: nhiều lựa chọn (MCQ), đúng/sai (TFQ), trả lời ngắn (SAQ).
- Nhóm câu hỏi tái sử dụng, chọn ngẫu nhiên và snapshot câu hỏi.
- Công bố đề, thời gian và số lượt làm; lưu lịch sử đáp án, nộp bài và tự động nộp theo lịch.
- Tạo bản in đề thi, nhập OMR và job chấm bất đồng bộ với kết quả từng trang.
- Phân giải danh tính qua Management gRPC; nhận dạng ô tô qua Scoring gRPC.

## Công nghệ

Java 17 · Spring Boot 4.0.6 · Spring Data JPA · Spring Security · MySQL · gRPC · PDFBox · JLaTeXMath · Gradle

## Triển khai tích hợp

Sử dụng [DoAn1_BhpWebsite](https://github.com/PhDuy2005/DoAn1_BhpWebsite) để chạy toàn bộ hệ thống cùng cấu hình Docker Compose dùng chung.

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# Chỉnh cấu hình phát triển trước khi chạy.
docker compose up --build -d
```

## Phát triển local

Gradle đọc protobuf từ `../../proto` của repository chính. Clone dự án tích hợp kèm submodule, khởi tạo `exam_service` từ DB dump ở root, cấu hình DB, kho lưu trữ dùng chung và JWT; khởi động Management và Scoring Service cho luồng OMR. Trong `ExamService/ExamService/`, chạy `./gradlew bootRun` (Windows: `./gradlew.bat bootRun`).

## Cấu hình

| Biến môi trường | Mặc định local / hướng dẫn |
| --- | --- |
| `EXAMSERVICE_SERVER_PORT` | 8080 |
| `EXAMSERVICE_DB_URL` | jdbc:mysql://localhost:3306/exam_service |
| `EXAMSERVICE_DB_USERNAME / EXAMSERVICE_DB_PASSWORD` | thiết lập local |
| `EXAMSERVICE_JWT_BASE64_SECRET / JWT_SECRET` | cùng khóa với Management |
| `EXAMSERVICE_STORAGE_ROOT_PATH` | đường dẫn tuyệt đối dùng chung, có quyền ghi |
| `EXAMSERVICE_EXAM_PAPER_FONT_PATH` | file font tồn tại |
| `EXAMSERVICE_MANAGEMENT_SERVICE_HOST / EXAMSERVICE_MANAGEMENT_SERVICE_PORT` | localhost / 9092 |
| `EXAMSERVICE_SCORING_SERVICE_HOST / EXAMSERVICE_SCORING_SERVICE_PORT` | localhost / 50051 |

Thiết lập biến trong môi trường tiến trình hoặc cấu hình chạy của IDE. Docker Compose đọc `.env` ở root; khi chạy độc lập, runtime có thể không tự đọc file này.

## API tiêu biểu

| Method | Đường dẫn |
| --- | --- |
| POST / GET | `/api/v1/exams` |
| GET | `/api/v1/exams/{examUuid}` |
| POST | `/api/v1/student/exams/{examUuid}/attempts` |
| POST | `/api/v1/student/attempts/{attemptUuid}/answers` |
| POST | `/api/v1/student/attempts/{attemptUuid}/submit` |
| POST | `/api/v1/omr/scoring-jobs` |
| GET | `/api/v1/omr/scoring-jobs/{jobUuid}` |

Tài liệu API trực tiếp: `http://localhost:8080/swagger-ui.html`. Mã nguồn ở `src/main/java/com/DoAn1/examservice/`, gồm controller, service, repository, domain và cấu hình. Xem [WORK_SUMMARY.md](WORK_SUMMARY.md) để tham khảo ghi chú triển khai.

## Tích hợp OMR

`OmrScoringJobWorker` nhận kết quả từng trang từ stream, phân giải học sinh, gọi `OmrService.importOmrData`, lưu trạng thái thành công/thất bại từng trang và cập nhật job. Stream kết thúc vẫn có thể chứa trang lỗi; job hoàn thành không đồng nghĩa mọi trang đều thành công. Xem [sơ đồ tích hợp](https://github.com/PhDuy2005/DoAn1_BhpWebsite/blob/main/README.vi.md#luồng-nghiệp-vụ-chính).

## Build và kiểm tra

```bash
./gradlew clean build
```

Các lệnh dựa trên cấu hình build/CI của dự án; chưa được thực thi trong lượt soạn tài liệu này.
