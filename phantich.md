# Phân tích Thiết lập Logback đa môi trường (Dev vs Prod)

Mục đích cấu hình Logback khác nhau giữa hai môi trường Development (Dev) và Production (Prod) xuất phát từ yêu cầu đặc thù của từng giai đoạn phát triển và vận hành phần mềm:

### 1. Môi trường Development (Dev)
* **Mục đích:** Hỗ trợ lập trình viên (Developer) theo dõi luồng chạy của ứng dụng, tìm và sửa lỗi (debug) một cách nhanh chóng và trực quan nhất.
* **Cơ chế (ConsoleAppender):** Log được in trực tiếp ra màn hình Console của IDE (như IntelliJ IDEA). Khi tắt ứng dụng, log sẽ mất đi. Điều này là hợp lý vì trên máy Dev, ta không cần lưu trữ log lâu dài làm tốn dung lượng ổ cứng.
* **Mức độ (DEBUG Level):** Cần in ra rất chi tiết các thông tin (bao gồm cả các câu lệnh SQL, luồng xử lý nội bộ của framework) để dễ dàng rà soát lỗi.

### 2. Môi trường Production (Prod)
* **Mục đích:** Giám sát "sức khỏe" của ứng dụng khi đang chạy thực tế, phục vụ việc truy vết lỗi (tracing) hoặc phân tích sự cố (post-mortem) khi có vấn đề xảy ra với người dùng thực.
* **Cơ chế (RollingFileAppender):** Log **bắt buộc** phải được lưu ra file (`app.log`) vì không có ai ngồi trực Console trên Server 24/7. Đồng thời, phải có cơ chế cắt/nén file (Rotation) để tránh tình trạng log phình to vô hạn làm đầy ổ cứng Server, dẫn đến sập hệ thống (Crash).
* **Quy tắc Rotation:** * Cắt file khi vượt quá `10MB`: Giúp các file log có kích thước vừa phải, dễ dàng mở lên xem bằng các text editor thông thường mà không bị treo máy.
    * Giữ tối đa `30 ngày`: Đảm bảo đủ thời gian để truy vết các lỗi phát sinh gần đây, đồng thời tự động dọn dẹp các log cũ để giải phóng không gian lưu trữ.
* **Mức độ (INFO Level):** Chỉ in ra các thông tin quan trọng, cảnh báo hoặc lỗi (INFO, WARN, ERROR) để giảm thiểu tài nguyên I/O (đọc/ghi ổ cứng) và tối ưu hiệu suất cho Server.