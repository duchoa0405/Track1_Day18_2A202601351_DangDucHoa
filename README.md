# Track 1 - Day 17: Finding and Validating Pain Points

## 1. Thông tin cá nhân và nhóm
* **MHV:** 2A202601501
* **Họ tên:** Nguyễn Đặng Kỳ Anh
* **Tên nhóm:** chim sẻ đi nắng
* **Thành viên:**
  * Đặng Đức Hòa - `2A202601351`
  * Nguyễn Đức Anh - `2A202601063`
  * Nguyễn Đặng Kỳ Anh - `2A202601501`
* **Case đã chọn (Day 16):** Case A — AI Tutor: Diagnostic Refresher

---

## CHẶNG 1: HYPOTHESIS PROBLEM

#### Hypothesis Problem nhóm tiếp tục:
 Khi đang học bài giảng trực tuyến hoặc trên lớp có khối lượng kiến thức lớn xuất hiện khái niệm mới, học viên trực tuyến, học lớp đông học viên có thể gặp khó khăn trong việc theo kịp mạch bài giảng và tiếp tục tiến trình học vì không tự xác định được chính xác mình đang bị hổng kiến thức nền tảng nào (chỉ cảm nhận chung chung là bị "quá tải / rối"), dẫn đến việc phải chuyển đổi qua lại giữa bài học và các công cụ bên ngoài (hỏi AI ngoài, ghi chép tràn lan) gây phát sinh chi phí chuyển ngữ cảnh (switching cost) và làm đứt gãy hoàn toàn mạch bài giảng, khiến tình trạng dần mất đi phương hướng trong buổi học ngày càng nghiêm trọng

#### Evidence ban đầu hỗ trợ giả thuyết:
* **Observation từ Participant 1 (Đức Hòa):** Học viên cảm nhận "quá tải thông tin" thực chất bắt nguồn từ việc thiếu kiến thức nền. Hai workaround được dùng song song (hỏi AI và ghi chú thủ công) đều không giải quyết được gốc vấn đề do không định vị đúng lỗ hổng, khiến tiến độ học bị chậm dần và giảm khả năng tập trung trong buổi học đó.
* **Observation từ Participant 2 (Đức Anh):** Thao tác chuyển tab liên tục giữa màn hình bài giảng và công cụ ngoài (AI/note) tạo ra chi phí chuyển ngữ cảnh cao, khiến học viên càng bị trễ nhịp độ học và rất dễ lạc hướng nặng hơn so với lúc chưa thao tác cứu trợ.

#### Điều vẫn chưa được chứng minh:
1. **Nội dung prompt thực tế lúc bị tắc:** Nhóm chưa kiểm chứng được cụ thể nội dung prompt từ khóa mà học viên gõ vào AI (họ gõ câu hỏi chung chung vì không biết mình hổng gì, hay gõ được từ khóa cụ thể nhưng AI trả lời quá dài dòng gây mất thời gian).
2. **Hiệu quả của giải pháp tại chỗ:** Chưa chứng minh được liệu việc chẩn đoán và lấp lỗ hổng kiến thức ngay trong luồng bài học (không cần chuyển tab) có thực sự giúp học viên lấy lại mạch học được hay không.

## CHẶNG 2: SOLUTION HYPOTHESES & 3 OPTIONS

### 1. 3 Solution Hypotheses

Nhóm lựa chọn 3 hướng giải quyết:
1. **A:** **AI Tutor Diagnostic Refresher (solution ban đầu)** — Nút bấm → AI chẩn đoán → ôn khái niệm nền → quay lại bài   (AI-based / Reactive on-demand).
2. **B:** **Self-check trước khi tiếp tục bài** — Chèn 1 câu hỏi tự đánh giá ngắn (Bạn thấy phần này thế nào: Rõ / Hơi rối / Chưa hiểu) ngay sau mỗi đoạn, giúp học viên tự định vị mức độ hiểu trước khi họ kịp lướt qua (Non-AI / UI check-in).
3. **C:** **Bản đồ khái niệm hiển thị sẵn những phần cần hiểu để học phần tiếp theo** — Mỗi bài học hiển thị rõ bài này cần bạn đã nắm: A, B, C ngay từ đầu, để học viên tự nhận ra lỗ hổng trước khi bị vướng, thay vì xử lý sau khi đã gặp vấn đề (Non-AI / Structural preventive).

---

### 2. Chọn ba cách giải

#### Những thứ phải giữ nguyên (Constant Baseline)

| Thành phần | Quyết định chung cho A / B / C |
| :--- | :--- |
| **Target user** | Học viên đang tự học các bài giảng trực tuyến (trên VLearn / nền tảng LMS/ trên giảng đường đông cực đông học viên). |
| **Situation** | Đang theo dõi bài giảng có khối lượng kiến thức lớn hoặc xuất hiện khái niệm mới và bắt đầu thấy rối / không theo kịp. |
| **Task** | Xác định lỗ hổng kiến thức nền tảng và duy trì mạch hiểu bài ngay tại chỗ. |
| **Desired outcome** | Khôi phục mạch học nhanh chóng, tiếp tục bài học mà không bị đứt gãy tiến độ hay tốn thời gian chuyển sang công cụ ngoài. |
| **Content / Data fixture** | Cùng một phân đoạn bài giảng cụ thể (ví dụ: bài học về *Gradient Descent*, có chứa khái niệm tiên quyết là *Đạo hàm riêng - Partial Derivative*). |

---

#### Những thứ được phép khác (Divergent Variables)

| Thành phần | Option A: AI Tutor Diagnostic Refresher | Option B: In-line Self-Check Checkpoint | Option C: Pre-lesson Prerequisite Map |
| :--- | :--- | :--- | :--- |
| **Phân loại** | **AI-based (Reactive / Dynamic)** | **Non-AI (In-flow / Interactive UI)** | **Non-AI (Preventive / Structural)** |
| **Solution mechanism** | **Chẩn đoán & ôn tập theo yêu cầu:** Học viên bấm nút $\rightarrow$ AI tạo câu hỏi chẩn đoán nhanh $\rightarrow$ tóm tắt kiến thức nền $\rightarrow$ quay lại bài. | **Tự phản chiếu theo chặng:** Chèn 1 câu hỏi đánh giá nhanh (*"Rõ / Hơi rối / Chưa hiểu"*) ngay sau mỗi đoạn để chặn việc lướt qua khi chưa hiểu. | **Minh bạch hóa điều kiện tiên quyết:** Hiển thị rõ ràng danh sách kiến thức cần có (*"Bài này cần nắm: A, B, C"*) ngay từ đầu bài học để tự chuẩn bị trước. |
| **User làm gì?** | Bấm nút *"Tôi đang bị rối"*, làm nhanh 1 câu test 15s của AI để định vị chỗ hổng, đọc tóm tắt rồi học tiếp. | Dừng lại 2 giây ở cuối mỗi đoạn, tự chọn mức độ hiểu của mình; nếu chọn "Chưa hiểu" sẽ được hệ thống gợi ý tua lại đúng đoạn giải thích. | Đọc lướt danh sách kiến thức nền ở đầu bài/thanh bên; nếu thấy khái niệm nào chưa nắm vững thì bấm vào xem tóm tắt phút trước khi vào bài. |
| **AI làm gì?** | Phân tích ngữ cảnh bài học hiện tại, sinh câu hỏi micro-quiz chẩn đoán và tóm tắt đúng khái niệm bị hổng. | **Không dùng AI.** Hệ thống chỉ kích hoạt điều hướng logic có sẵn dựa trên lựa chọn click của user. | **Không dùng AI.** Hệ thống chỉ hiển thị metadata và liên kết bài giảng đã được gắn tag sẵn bởi người biên soạn. |
| **Trigger** | Học viên tự bấm nút cứu trợ khi cảm thấy bị tắc giữa bài. | Tự động xuất hiện tại các điểm dừng (checkpoints) cố định sau mỗi phân đoạn bài học. | Hiển thị sẵn sàng ngay từ lúc học viên mở trang bài học (trước khi bắt đầu học). |
| **Trade-off chính** | Phụ thuộc vào việc học viên có chủ động bấm nút hay không; tốn chi phí token/API AI. | Có thể gây gián đoạn nhịp học đối với những người đã hiểu bài; phụ thuộc vào tính trung thực của người học. | Tốn công sức biên soạn/tag dữ liệu ban đầu; không can thiệp được nếu học viên chủ quan bỏ qua và vẫn vào học rồi bị tắc. |

---

### Distance Check

* **A khác B ở chỗ:** **A** là đợi sinh viên bị tắc rồi mới nhờ AI vào bắt bệnh, còn **B** là bẫy dừng cố định sau mỗi đoạn để sinh viên tự nhìn lại mình xem đã hiểu chưa.
* **B khác C ở chỗ:** **B** can thiệp liên tục trong lúc đang học, còn **C** là chuẩn bị sẵn trước khi bấm bắt đầu học.
* **A khác C ở chỗ:** **A** dùng AI chữa cháy đúng chỗ hổng ngay tức thì, còn **C** là cung cấp tài liệu tĩnh từ đầu cho sinh viên tự xem trước.

---

