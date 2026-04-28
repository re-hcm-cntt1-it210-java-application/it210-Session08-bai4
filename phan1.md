Phần 1 – Phân tích bài toán
1. Input / Output
Input DTO
   {
       "username": "phat123",
       "password": "abc123",
       "confirmPassword": "abc123"
   }
Output hợp lệ
   {
       "message": "Đăng ký thành công"
   }
Output lỗi
   {
       "confirmPassword": "Mật khẩu xác nhận không khớp"
   }

Vì sao field-level validation không đủ?

Các annotation như:
@NotBlank
@Size
chỉ kiểm tra từng field riêng lẻ.

Nhưng bài này cần:
password == confirmPassword
=> phải validate ở cấp độ class

2 giải pháp kỹ thuật
Giải pháp 1 – Kiểm tra thủ công trong Controller
    if (!dto.getPassword().equals(dto.getConfirmPassword())) {
            bindingResult.rejectValue(
            "confirmPassword",
            "password.mismatch",
            "Mật khẩu xác nhận không khớp"
        );
    }
Ưu điểm
    Dễ hiểu ban đầu
    Nhanh
Nhược điểm
    Controller bẩn
    Lặp code nhiều nơi
    Khó tái sử dụng

Giải pháp 2 – Custom Class-Level Validation
Tạo annotation:
@PasswordMatches
gắn trên DTO:
@PasswordMatches
public class RegisterDto { ... }
Validator sẽ nhận toàn bộ object DTO để so sánh 2 field.

Ưu điểm
    Đúng chuẩn Bean Validation
    Tái sử dụng tốt
    Controller sạch
    Dễ maintain