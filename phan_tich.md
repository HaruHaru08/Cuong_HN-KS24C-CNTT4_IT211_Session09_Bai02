# Phân tích Log Levels

## 1. Trường hợp: Mã hợp lệ (VIP)
- **Log level đúng:** `INFO`
- **Giải thích:** Đây là luồng xử lý thành công, nghiệp vụ diễn ra bình thường → INFO.

## 2. Trường hợp: Mã hết hạn (EXPIRED)
- **Log level đúng:** `WARN`
- **Giải thích:** Người dùng nhập sai mã hoặc mã đã hết hạn, đây là lỗi nghiệp vụ từ phía người dùng, không phải lỗi hệ thống → WARN.

## 3. Trường hợp: Lỗi kết nối Database (ELSE)
- **Log level đúng:** `ERROR`
- **Giải thích:** Mất kết nối DB là lỗi hệ thống nghiêm trọng, cần được xử lý gấp → ERROR.

## Kết luận
Phân loại rõ ràng giúp:
- **INFO**: Ghi nhận luồng thành công, không cần can thiệp.
- **WARN**: Cảnh báo lỗi từ phía người dùng, theo dõi nhưng không cần sửa gấp.
- **ERROR**: Lỗi hệ thống nghiêm trọng, cần cảnh báo tức thì cho đội ngũ vận hành.
