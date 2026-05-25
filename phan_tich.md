# Phân tích sự khác biệt cấu hình Logging giữa môi trường Dev và Prod

## 1. Mục đích của môi trường Dev

### Đặc điểm

- Dùng trong quá trình lập trình và debug.
- Dev cần xem log ngay lập tức để kiểm tra luồng xử lý.
- Ưu tiên tốc độ quan sát và dễ đọc.

### Cấu hình phù hợp

- In log ra Console.
- Sử dụng mức DEBUG để hiển thị nhiều thông tin chi tiết.
- Không cần lưu log lâu dài.

### Lý do

- Dev thường restart ứng dụng liên tục.
- Log chi tiết giúp debug lỗi nhanh hơn.
- Console tiện theo dõi realtime khi code.

---

## 2. Mục đích của môi trường Production

### Đặc điểm

- Hệ thống chạy thực tế với nhiều người dùng.
- Cần lưu lịch sử log để kiểm tra sự cố.
- Phải tối ưu tài nguyên server.

### Cấu hình phù hợp

- Ghi log ra file app.log.
- Chỉ ghi mức INFO trở lên để tránh log rác.
- Tự động cắt file khi vượt 10MB.
- Giữ log tối đa 30 ngày.
- Nén log cũ để tiết kiệm ổ cứng.

### Lý do

- Production cần truy vết lỗi sau nhiều ngày.
- Nếu không rotate log, file log sẽ rất lớn và đầy ổ cứng.
- Giảm log DEBUG giúp tăng hiệu năng hệ thống.
- Lưu file giúp Dev kiểm tra lỗi ngay cả khi app restart.

---

# So sánh Dev và Prod

| Môi trường | Mục đích            | Kiểu log        | Level |
|------------|---------------------|-----------------|-------|
| Dev        | Debug và phát triển | Console         | DEBUG |
| Prod       | Vận hành thực tế    | File + Rotation | INFO  |

---

# Kết luận

- Dev ưu tiên quan sát và debug nhanh nên dùng Console + DEBUG.
- Prod ưu tiên ổn định, lưu trữ và tối ưu tài nguyên nên dùng RollingFileAppender + INFO.
- Việc tách cấu hình theo profile giúp hệ thống chuyên nghiệp và dễ bảo trì hơn.