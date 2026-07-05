# BÀI 4: Phân tích & Lựa chọn (Tối ưu hóa hiệu năng)

### 1. Đáp án lựa chọn
**Prompt 2:** "Hãy chuyển đổi hàm Java duyệt mảng bằng vòng lặp for dưới đây sang sử dụng Java Stream API để code ngắn gọn và dễ bảo trì hơn. Giải thích lý do tối ưu."

### 2. Lý do chọn dựa trên tiêu chuẩn thiết kế prompt
Prompt 2 sẽ mang lại kết quả tối ưu và chính xác nhất vì nó đáp ứng đầy đủ các tiêu chuẩn của một câu lệnh có **mục tiêu cụ thể** và **ràng buộc rõ ràng** theo kiến thức kỹ nghệ prompt:
* **Định hướng kỹ thuật rõ ràng:** Prompt 2 chỉ rõ công cụ cần dùng là `Java Stream API`, giúp AI khoanh vùng chính xác giải pháp thay vì phải tự đoán ý định của người lập trình.
* **Tiêu chí đầu ra cụ thể:** Prompt thiết lập các tiêu chí đánh giá rõ ràng bao gồm: "ngắn gọn", "dễ bảo trì" và yêu cầu "giải thích lý do tối ưu". Điều này giúp kiểm soát định dạng câu trả lời của AI tập trung vào đúng trọng tâm nghiệp vụ.

Lý do **Prompt 1 chưa tốt**: 
Câu lệnh "chạy nhanh hơn" của Prompt 1 rất mơ hồ và thiếu ngữ cảnh. Trên thực tế, đối với các danh sách nhỏ (`List`), việc đổi từ vòng lặp `for` truyền thống sang `Stream API` không những không làm hệ thống chạy nhanh hơn mà đôi khi còn làm tăng dung lượng bộ nhớ (overhead). Do đó, việc đặt mục tiêu "chạy nhanh hơn" một cách chung chung sẽ khiến AI đưa ra những phân tích hiệu năng không thực tế hoặc tối ưu sai hướng.