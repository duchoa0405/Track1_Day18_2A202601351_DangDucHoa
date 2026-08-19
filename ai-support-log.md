### 1. Đặng Đức Hòa (`2A202601351`) — Option A (AI Tutor)

* **AI đã giúp tôi ở đâu?**  
  * AI hỗ trợ viết mã HTML/JS cho khung hội thoại của AI Tutor trên prototype.
  * Sinh nhanh nội dung dữ liệu giả định (canned AI output) cho câu hỏi chẩn đoán và đoạn tóm tắt khái niệm *Đạo hàm riêng*.

* **AI sai, hời hợt hoặc làm các options giống nhau ở đâu?**  
  * Ban đầu AI sinh ra đoạn giải thích quá dài dòng như một bài giảng hoàn chỉnh, đồng thời đề xuất bắt người học làm tận 3 câu trắc nghiệm phức tạp, làm mất hoàn toàn tính "cứu nguy nhanh tại chỗ" của Option A.
  * AI Tutor của tôi bị lỗi hiển thị và bị không hợp lý ở chỗ: khi chọn vào cần trợ giúp thì lại bắt người dùng trả lời luôn, chưa hỏi người dùng cần biết thông tin gì hay chưa hiểu thông tin gì.
  * Kể cả khi fix lỗi làm tận 3 câu trắc nghiệm xuống còn 1 câu thì việc vẫn đặt ra câu hỏi ép người dùng trả lời vẫn làm người dùng bị miss các kiến thức của bài học.

* **Tôi đã tự sửa hoặc quyết định lại điều gì?**  
  * Tôi đã chủ động cắt gọt nội dung tóm tắt xuống còn 3 dòng cốt lõi, giới hạn chỉ còn 1 câu hỏi tương tác ngắn 15 giây.
  * Sau khi test thực tế, tôi đã quyết định:
    * **Hướng 1 (Ưu tiên):** Bỏ hẳn bước trắc nghiệm ép buộc để AI giải thích trực tiếp cho người học.
    * **Hướng 2:** Có thể hỏi trước người dùng cần gì rồi mới đặt 1 câu hỏi, hoặc khi có câu trả lời của người dùng thì mới đưa ra phản hồi giải thích.
