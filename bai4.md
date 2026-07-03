# BÀI 4: Phân tích & Lựa chọn (Liêm chính học thuật và Kiểm chứng đầu ra)

## 1. Đáp án lựa chọn
**Đáp án: Phương án B**

---

## 2. Phân tích lập luận lý do chọn

### Về khía cạnh trách nhiệm học thuật và năng lực "kiểm duyệt viên"
*   Lập trình viên không được là người "sao chép thụ động" (code monkey). AI chỉ là một trợ lý gợi ý mã nguồn, chịu trách nhiệm cuối cùng về tính chính xác và an toàn của hệ thống luôn thuộc về lập trình viên con người.
*   Việc tự nghiên cứu tài liệu chính thống để xác minh lại giải pháp của AI thể hiện tư duy phản biện (Critical Thinking) và tính chủ động học hỏi. 
*   Việc tự viết hàm kiểm thử với các giá trị biên (đặc biệt là các trường hợp khắc nghiệt) là một bước bắt buộc để chứng minh năng lực kiểm chứng độc lập trước khi bàn giao sản phẩm.

### Về khía cạnh kỹ thuật thực tế
*   **Hạn chế của số thực dấu phẩy động (Floating-point):** Các kiểu dữ liệu nguyên thủy như `double` và `float` biểu diễn số thực dưới dạng nhị phân theo tiêu chuẩn IEEE 754. Hệ nhị phân không thể biểu diễn chính xác tuyệt đối các số thập phân hữu hạn (như 0.1, 0.2). Do đó sẽ phát sinh sai số làm tròn cực kỳ nhỏ ở phần thập phân cuối cùng.
*   **Tích lũy sai số trong tài chính:** Trong bài toán tính lãi tiết kiệm lũy tiến (lãi kép), công thức được lặp lại qua nhiều chu kỳ (nhiều tháng/năm). Sai số làm tròn dù rất nhỏ ban đầu sẽ liên tục được nhân lên và tích lũy thành những khoản chênh lệch tiền tệ lớn, gây hậu quả nghiêm trọng về mặt tài chính và pháp lý cho ngân hàng hoặc doanh nghiệp.
*   **Giải pháp chuẩn xác (`BigDecimal`):** Trong Java, lớp `java.math.BigDecimal` được thiết kế riêng cho các phép tính toán tài chính và thương mại cần độ chính xác tuyệt đối. Nó cho phép lập trình viên kiểm soát hoàn toàn số chữ số phần thập phân và định nghĩa rõ ràng cơ chế làm tròn (`RoundingMode` như nửa lên, làm tròn xuống, v.v.).

---

## 3. Phân tích nhược điểm hoặc hành vi vi phạm ở các phương án còn lại

### a. Nhược điểm và vi phạm ở Phương án A
*   **Vi phạm tính liêm chính học thuật:** Chấp nhận nộp bài chỉ vì "AI nói đúng" và vượt qua được một số bộ test cases cơ bản (thường được thiết kế đơn giản) mà không hiểu rõ bản chất của code. Điều này thể hiện sự lười biếng và thiếu trách nhiệm của người học.
*   **Rủi ro kỹ thuật tiềm ẩn:** Mã nguồn hoạt động đúng trên môi trường thử nghiệm nhỏ nhưng chắc chắn sẽ gây ra thảm họa hệ thống (System Outage/Financial Loss) khi chạy trên môi trường thực tế (Production) với quy mô tiền tệ và thời gian thực.

### b. Nhược điểm và vi phạm ở Phương án C
*   **Sai lệch nghiêm trọng về tư duy kỹ thuật:** Thay đổi kiểu dữ liệu từ `double` sang `float` với lý do "tiết kiệm bộ nhớ" là hoàn toàn vô nghĩa và phản tác dụng. Độ chính xác của `float` (32-bit, khoảng 7 chữ số thập phân) thậm chí còn kém xa so với `double` (64-bit, khoảng 15-17 chữ số thập phân). Việc này chỉ làm sai số làm tròn xảy ra nhanh hơn, lớn hơn và nghiêm trọng hơn.
*   **Thiếu tư duy cải tiến:** Cố tình né tránh việc tra cứu tài liệu chính thống để tìm giải pháp tối ưu, dẫn đến việc nộp một bài tập chất lượng kém và không tích lũy được kiến thức thực tế cần thiết cho công việc sau này.
