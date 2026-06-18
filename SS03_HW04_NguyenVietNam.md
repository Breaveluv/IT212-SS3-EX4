# BÀI 4: PHÂN TÍCH & LỰA CHỌN (KỸ THUẬT PROMPT LẶP VÀ TỐI ƯU - ITERATIVE PROMPTING)

## 1. Đáp án lựa chọn

**Phương án C:** Giữ nguyên phiên chat cũ, phản hồi trực tiếp cho AI bằng cách chỉ rõ điểm chưa tối ưu (vòng lặp chạy đến n-1 quá chậm đối với số lớn) và đưa ra chỉ dẫn bổ sung (yêu cầu sửa vòng lặp chỉ chạy đến căn bậc hai của n để giảm độ phức tạp thuật toán từ O(n) xuống O(sqrt(n))).

---

## 2. Phân tích chi tiết phương án được chọn (Phương án C)

Phương án C thể hiện chính xác tư duy **Iterative Prompting** (Quy trình: Đánh giá -> Nhận diện lỗi -> Tinh chỉnh) vì:

- **Đánh giá (Evaluation):** Người dùng không chấp nhận ngay kết quả đầu tiên mà kiểm tra lại logic thuật toán. Nhận ra rằng độ phức tạp $O(n)$ là chưa đạt yêu cầu về hiệu năng.
- **Nhận diện lỗi/Hạn chế (Identify Error):** Xác định cụ thể nguyên nhân gây chậm là do vòng lặp chạy quá xa (đến $n-1$). Việc chỉ ra điểm yếu giúp AI có mục tiêu sửa đổi rõ ràng.
- **Tinh chỉnh (Refinement):** Cung cấp thêm tri thức bổ sung hoặc yêu cầu kỹ thuật cụ thể (sử dụng `Math.sqrt(n)`). Điều này giúp AI thu hẹp phạm vi giải quyết và tập trung vào thuật toán tối ưu hơn.
- **Tận dụng ngữ cảnh (Contextual Continuity):** Việc giữ nguyên phiên chat cũ giúp AI hiểu được lịch sử cuộc hội thoại, từ đó không lặp lại lỗi cũ và "học" được từ những chỉ dẫn trước đó của người dùng.

---

## 3. Tại sao các phương án khác không hiệu quả thực tế?

### Phương án A (Bỏ cuộc)

- **Lý do thất bại:** Đây không phải là một kỹ thuật sử dụng AI. Việc bỏ cuộc ngay khi AI chưa đưa ra kết quả hoàn hảo ở lần đầu tiên khiến bạn lãng phí một công cụ hỗ trợ mạnh mẽ. Trong lập trình thực tế, AI hiếm khi đưa ra giải pháp tối ưu nhất ngay lập tức cho các bài toán phức tạp; sức mạnh của AI nằm ở khả năng tiếp nhận feedback để cải thiện.

### Phương án B (Mở phiên chat mới và thay đổi định dạng chữ)

- **Lý do thất bại:**
  - **Mất ngữ cảnh:** Mở phiên chat mới làm mất đi lịch sử mà AI đã ghi nhớ, buộc AI phải "đoán" lại từ đầu.
  - **Thiếu dữ liệu mới:** Chỉ thay đổi viết hoa/viết thường mà không thay đổi nội dung logic (Prompt cũ) thì AI vẫn có xác suất cao trả về cùng một thuật toán cũ.
  - **Dựa vào may rủi:** Phương pháp này mang tính chất thử-sai (trial and error) một cách mù quáng thay vì dẫn dắt AI bằng logic kỹ thuật.

---

## Kết luận

Kỹ thuật **Iterative Prompting** coi việc làm việc với AI là một quá trình hội thoại liên tục. Bằng cách cung cấp phản hồi mang tính xây dựng và kỹ thuật như ở **Phương án C**, lập trình viên có thể "huấn luyện" AI hiểu đúng ý mình và tạo ra code chất lượng cao hơn.
