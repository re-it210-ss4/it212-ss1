# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

### 1. Prompt mới được thiết kế
```text
Đoạn mã Java tính thuế VAT dưới đây đang gặp lỗi logic nghiêm trọng khi giá trị hóa đơn đầu vào là số âm hoặc bằng 0 (`amount <= 0`), vì hệ thống không được phép tính thuế trên số tiền không hợp lệ. Hãy chỉnh sửa lại đoạn mã này để bổ sung cơ chế kiểm tra điều kiện biên và ném ra ngoại lệ `IllegalArgumentException` kèm thông báo lỗi phù hợp khi giá trị đầu vào không hợp lệ.

Mã nguồn gốc:
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        return amount * 0.1;
    }
}
2. Đoạn phản hồi và mã nguồn đã được AI sửa đổi
Plaintext
Chào bạn, dưới đây là đoạn mã Java đã được sửa đổi để khắc phục lỗi logic nghiệp vụ biên bằng cách thêm cơ chế Validation:

```java
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        // Kiểm tra điều kiện biên: Nếu số tiền nhỏ hơn hoặc bằng 0 thì ném ngoại lệ
        if (amount <= 0) {
            throw new IllegalArgumentException("Số tiền hóa đơn không hợp lệ. Giá trị phải lớn hơn 0.");
        }
        
        // Thực hiện tính toán khi dữ liệu đã hợp lệ
        return amount * 0.1;
    }
}
Giải thích thay đổi:
Hàm đã được bổ sung khối cấu trúc if (amount <= 0). Khi một giá trị không hợp lệ (ví dụ -50 hoặc 0) được truyền vào, chương trình sẽ chủ động chặn lại và ném ra lỗi IllegalArgumentException thay vì tiếp tục nhân dữ liệu sai để trả về kết quả âm, giúp hệ thống hoạt động an toàn và tránh sai sót dữ liệu kế toán.