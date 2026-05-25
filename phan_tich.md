# Phân tích Cấp độ Log (Log Levels) - DemoService

## 1. Vấn đề hiện tại
Hệ thống đang lạm dụng `logger.info()` cho tất cả các tình huống. Điều này dẫn đến việc:
* File log bị loãng ("ngập rác"), không thể lọc nhanh các lỗi nghiêm trọng.
* Đội ngũ vận hành (Ops/Admin) mất thời gian kiểm tra các lỗi không cần thiết (lỗi do người dùng nhập sai).

## 2. Tái cấu trúc Log Levels theo Quy tắc Nghiệp vụ

| Tình huống | Mô tả nghiệp vụ | Log Level Phù Hợp | Lý do lựa chọn |
| :--- | :--- | :--- | :--- |
| **Áp dụng thành công** | Luồng chạy đúng thiết kế, hệ thống xử lý bình thường. | **INFO** | Ghi lại luồng chạy thông thường của hệ thống để theo dõi tiến trình (Tracking). |
| **Mã hết hạn / Sai mã** | Lỗi do phía người dùng (Client-side), không gây chết hệ thống. | **WARN** | Cảnh báo về hành vi không hợp lệ của người dùng hoặc tài nguyên. Không cần Dev can thiệp sửa gấp, nhưng cần lưu vết để thống kê hoặc hỗ trợ khách hàng khi cần. |
| **Mất kết nối DB** | Lỗi kỹ thuật nghiêm trọng (Server-side), chết logic. | **ERROR** | Hệ thống gặp sự cố không thể tự xử lý, ảnh hưởng trực tiếp đến trải nghiệm. Cần kích hoạt hệ thống cảnh báo (Alert) để Dev/Ops vào cuộc sửa gấp. |