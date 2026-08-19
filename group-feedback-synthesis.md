# Group Feedback Synthesis — Track 1 Day 18

Tổng hợp từ 3 Feedback Notes: Feedback 1 (Đặng Đức Hòa × Cao Nhật Minh), Feedback 2 (Nguyễn Đức Anh × Dương Văn Vũ), Feedback 3 (Nguyễn Đặng Kỳ Anh × Phạm Khánh Linh — xem [prototype-feedback-note.md](prototype-feedback-note.md)).

| Tiêu chí | Feedback 1 | Feedback 2 | Feedback 3 | Pattern tổng hợp & Khác biệt |
|---|---|---|---|---|
| **First action** | Bấm dứt khoát cả 3, thao tác ở C nhiều nhất | Bấm ngay cả 3, hào hứng với C | Thao tác tự nhiên trên cả 3 phương án | **Pattern chung (3/3):** Cả 3 tester đều không gặp khó khăn trong việc tìm nút hay hiểu cách bấm (Discoverability đạt 100%). |
| **Breakdown chính** | A: AI tự biên tự diễn; B: vẫn phải ra ngoài hỏi Gemini | A: ép làm quiz gây bực mình; B: self-check vô nghĩa nếu thiếu nội dung | A: AI chưa chịu hỏi user; B: tua lại không giúp hiểu bài | **Pattern lỗi (3/3):** Option B thất bại hoàn toàn vì không cung cấp nội dung cứu trợ, người học vẫn bị dính chi phí chuyển tab.<br>**Pattern lỗi (2/3):** Option A gây ức chế do luồng hỏi-đáp trắc nghiệm áp đặt, thiếu tương tác lắng nghe. |
| **Cách lấy lại control** | Nút quay lại trực quan, dễ bấm | Nút phục hồi rõ ràng, không bị lạc | Thao tác đóng/mở mượt mà | **Pattern chung (3/3):** Đường lui và cơ chế lấy lại quyền kiểm soát (Control & Recovery) ở cả 3 option đều đạt chuẩn. |
| **Option được chọn** | **Option C** | **Option A** (đề xuất luồng C → B → A) | **Option A** | **Khác biệt:** 2/3 tester ưu tiên Option A vì tính tức thời (cứu đúng lúc); 1/3 chọn Option C vì muốn chủ động nắm tổng quan trước để không bị bất ngờ. |
| **Trade-off ghi nhận** | C nhanh nhưng lo ngại không cứu được lỗ hổng nặng | A tức thì nhưng friction luồng hỏi-đáp cao | A tốt tại chỗ nhưng cần AI thông minh hơn; C cần chia theo slide | Không có option nào hoàn hảo tuyệt đối: A mạnh về giải quyết tức thì nhưng tương tác còn thô; C mạnh về chuẩn bị nhưng thụ động nếu học viên lười đọc. |

## Next Change chốt

> **Tái cấu trúc luồng tương tác của Option A:** Loại bỏ hoàn toàn bước trắc nghiệm ép buộc. Thay vào đó, khi người học bấm "Tôi đang bị rối", AI sẽ hiển thị ngay một câu hỏi mở ngắn gọn ("Bạn đang thấy cấn ở khái niệm nào trong đoạn này?") và đưa ra thẻ giải thích trọng tâm ngay lập tức. Đồng thời, lấy chính module giải thích này gắn vào nhánh "Chưa hiểu" của Option B để biến checkpoint tự đánh giá thành điểm cứu trợ thực chất. Đối với Option C, thu gọn phạm vi hiển thị theo từng phân đoạn video thay vì bung toàn bộ kiến thức cả bài.

## Evidence dẫn tới quyết định này

1. **3/3 tester** đều xác nhận Option B hiện tại vô dụng vì không có nội dung giải thích, người học vẫn phải bỏ sang tab ngoài hỏi Gemini → bắt buộc phải nhúng nội dung giải thích vào nếu muốn giữ Option B.
2. **3/3 tester** đều phản ánh luồng hiện tại của Option A gây cản trở: 2 người (Minh, Linh) cảm thấy AI chưa lắng nghe mình, 1 người (Vũ) bức xúc vì đang cần hiểu gấp lại bị bắt làm bài test trắc nghiệm.

## Still Unproven

* Chưa kiểm chứng được việc nhúng AI vào nhánh "Chưa hiểu" của Option B có làm mất đi tính nhanh gọn, nhẹ nhàng ban đầu của giao diện tự đánh giá hay không.
* Chưa có số liệu thực tế chứng minh việc chia nhỏ Option C theo từng slide có giúp tăng tỷ lệ xem của những học viên có thói quen "lười đọc lý thuyết" hay không.
