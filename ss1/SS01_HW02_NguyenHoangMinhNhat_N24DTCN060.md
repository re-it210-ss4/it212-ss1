# BÀI 2: Tối ưu Prompt (Giải nghĩa logic code Java)

### 1. Nội dung Prompt sau khi tối ưu
```text
Hãy phân tích rõ ràng các điều kiện rẽ nhánh và ý nghĩa giá trị đầu ra của hàm Java `checkLevel` dưới đây, tập trung giải thích ngắn gọn phần logic nghiệp vụ:

public class MemberCheck {
    public static String checkLevel(int points) {
        if (points >= 1000) {
            return "VIP";
        }
        return "Standard";
    }
}

2. Đoạn phản hồi nhận được từ AI (Thực nghiệm)
Hàm `checkLevel` thực hiện kiểm tra và phân loại hạng thành viên của khách hàng dựa trên số điểm tích lũy (`points`) đầu vào với logic như sau:

1. **Điều kiện rẽ nhánh (if):** - Nếu biến `points` có giá trị lớn hơn hoặc bằng `1000` (`points >= 1000`), hàm sẽ lập tức kết thúc và trả về chuỗi `"VIP"`. Điều này có nghĩa là khách hàng đạt từ 1000 điểm trở lên sẽ được phân loại thành thành viên VIP.
   
2. **Nhánh mặc định còn lại:**
   - Nếu biến `points` nhỏ hơn `1000`, điều kiện trong `if` sai, luồng xử lý sẽ đi xuống dòng lệnh cuối cùng và trả về chuỗi `"Standard"`. Điều này có nghĩa là tất cả khách hàng chưa tích lũy đủ 1000 điểm sẽ nhận hạng thành viên Tiêu chuẩn.