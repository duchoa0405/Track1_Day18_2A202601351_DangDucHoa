# Three-Option Design Sheet — Track 1 Day 18

Nội dung đầy đủ nằm trong [README.md](README.md#chặng-2-solution-hypotheses--3-options) (Chặng 2 + Chặng 3). File này trích lại phần thiết kế 3 options để tiện chấm độc lập.

## 1. Ba Solution Hypotheses

1. **A — AI Tutor Diagnostic Refresher** (solution ban đầu): Nút bấm → AI chẩn đoán → ôn khái niệm nền → quay lại bài (AI-based / Reactive on-demand).
2. **B — Self-check trước khi tiếp tục bài**: Chèn 1 câu hỏi tự đánh giá ngắn ("Rõ / Hơi rối / Chưa hiểu") ngay sau mỗi đoạn (Non-AI / UI check-in).
3. **C — Bản đồ khái niệm hiển thị sẵn** (do tôi phụ trách): Mỗi bài học hiển thị rõ "bài này cần bạn đã nắm: A, B, C" ngay từ đầu (Non-AI / Structural preventive).

## 2. Constant Baseline

| Thành phần | Quyết định chung cho A / B / C |
| :--- | :--- |
| **Target user** | Học viên đang tự học các bài giảng trực tuyến (trên VLearn / nền tảng LMS / trên giảng đường đông học viên). |
| **Situation** | Đang theo dõi bài giảng có khối lượng kiến thức lớn hoặc xuất hiện khái niệm mới và bắt đầu thấy rối / không theo kịp. |
| **Task** | Xác định lỗ hổng kiến thức nền tảng và duy trì mạch hiểu bài ngay tại chỗ. |
| **Desired outcome** | Khôi phục mạch học nhanh chóng, tiếp tục bài học mà không bị đứt gãy tiến độ hay tốn thời gian chuyển sang công cụ ngoài. |
| **Content / Data fixture** | Cùng một phân đoạn bài giảng cụ thể (bài *Gradient Descent*, khái niệm tiên quyết *Đạo hàm riêng - Partial Derivative*). |

## 3. Divergent Variables

| Thành phần | Option A | Option B | Option C |
| :--- | :--- | :--- | :--- |
| **Phân loại** | AI-based (Reactive / Dynamic) | Non-AI (In-flow / Interactive UI) | Non-AI (Preventive / Structural) |
| **Solution mechanism** | Học viên bấm nút → AI tạo câu hỏi chẩn đoán nhanh → tóm tắt kiến thức nền → quay lại bài. | Chèn 1 câu hỏi đánh giá nhanh ngay sau mỗi đoạn để chặn việc lướt qua khi chưa hiểu. | Hiển thị rõ ràng danh sách kiến thức cần có ngay từ đầu bài học để tự chuẩn bị trước. |
| **User làm gì?** | Bấm nút "Tôi đang bị rối", làm nhanh 1 câu test 15s, đọc tóm tắt rồi học tiếp. | Tự chọn mức độ hiểu; nếu "Chưa hiểu" được gợi ý tua lại đúng đoạn giải thích. | Đọc lướt danh sách kiến thức nền, bấm vào mục chưa nắm để xem tóm tắt. |
| **AI làm gì?** | Phân tích ngữ cảnh + sinh micro-quiz chẩn đoán + tóm tắt đúng khái niệm bị hổng. | Không dùng AI — chỉ điều hướng logic cố định theo lựa chọn click. | Không dùng AI — chỉ hiển thị metadata/tag đã biên soạn sẵn. |
| **Trigger** | Học viên tự bấm nút cứu trợ khi bị tắc. | Tự động xuất hiện ở các checkpoint cố định sau mỗi đoạn. | Hiển thị sẵn ngay từ lúc mở trang bài học. |
| **Trade-off chính** | Phụ thuộc việc học viên có chủ động bấm hay không; tốn chi phí token/API AI. | Có thể gây gián đoạn với người đã hiểu bài; phụ thuộc tính trung thực của người học. | Tốn công biên soạn/tag dữ liệu; không can thiệp được nếu học viên bỏ qua. |

## 4. Distance Check

* **A khác B:** A đợi sinh viên bị tắc rồi mới nhờ AI bắt bệnh; B là bẫy dừng cố định sau mỗi đoạn để tự nhìn lại.
* **B khác C:** B can thiệp liên tục trong lúc học; C chuẩn bị sẵn trước khi bấm bắt đầu học.
* **A khác C:** A dùng AI chữa cháy đúng chỗ hổng tức thì; C cung cấp tài liệu tĩnh từ đầu để tự xem trước.

## 5. Bốn quyết định thiết kế Human–AI

**Expectation**
* **A:** User cần biết AI sẽ hỏi 1 câu chẩn đoán rồi đưa tóm tắt liên quan đúng đoạn đang học — không giải hộ bài tập. AI có thể đoán sai nếu user trả lời qua loa.
* **B:** Đây là tự đánh giá chủ quan, không chấm điểm hay xếp loại — chỉ dùng để quyết định có tua lại hay không.
* **C:** Danh sách tiên quyết do giảng viên gắn tag sẵn (tĩnh, không cá nhân hoá).

**Role and Agency**
* **A:** User trigger + trả lời 1 câu; AI mới Act. Mặc định Don't Act, chỉ Act sau khi được "Ask" trước — hậu quả sai thấp, dễ phát hiện, dễ phục hồi.
* **B:** Hoàn toàn Don't Act với AI — chỉ là điều hướng logic theo lựa chọn của user.
* **C:** Không phải AI — nội dung tĩnh, không có rủi ro suy luận sai.

**Evidence and Uncertainty**
* **A:** Hiển thị AI dựa trên timestamp + câu trả lời chẩn đoán; khi không chắc, nói rõ "đây là một khả năng".
* **B:** Không có uncertainty AI — evidence là lựa chọn tự báo cáo, minh bạch tuyệt đối.
* **C:** Evidence là tag tĩnh do người biên soạn gắn — ghi nguồn "Do giảng viên đề xuất".

**Control and Recovery**
* **A:** Preview tóm tắt, nút "Không đúng — chọn khái niệm khác", nút đóng bất kỳ lúc nào → quay đúng vị trí đang dừng.
* **B:** Có thể skip checkpoint, chọn lại mức độ, không mất gì vì chỉ là điều hướng.
* **C:** Mở/đóng tuỳ ý, không bắt buộc tương tác; xem lại prerequisite map bất cứ lúc nào.

## 6. Human–AI Decision Table

| Human–AI decision | Option A | Option B | Option C |
|---|---|---|---|
| **User làm gì? AI làm gì?** | User bấm nút + trả lời 1 câu chẩn đoán 15s. AI phân tích ngữ cảnh + câu trả lời, sinh câu hỏi chẩn đoán và tóm tắt đúng khái niệm bị hổng. | User tự chọn mức hiểu sau mỗi đoạn. Không có AI — hệ thống điều hướng tua lại theo rule cố định. | User đọc lướt danh sách kiến thức nền, tự bấm mục chưa nắm. Không có AI — chỉ hiển thị metadata/tag sẵn. |
| **AI Act / Ask / Don't Act? Vì sao?** | Don't Act mặc định → Act khi được user trigger. User đã "hỏi" bằng hành động bấm nút nên AI có thể Act ngay, hậu quả sai thấp, dễ dismiss. | Don't Act — không có AI, chỉ logic UI theo lựa chọn tường minh. | Don't Act — không có AI; nội dung tĩnh do con người biên soạn. |
| **User hiểu capability/limit bằng gì?** | Microcopy: "AI đoán dựa trên đoạn bạn đang học + câu trả lời của bạn — có thể chưa chính xác 100%". | Label: "Đây là tự đánh giá của bạn, không được chấm điểm hay lưu để xếp loại". | Ghi chú nguồn: "Danh sách do giảng viên đề xuất cho bài này". |
| **Evidence/uncertainty được thể hiện thế nào?** | "Vì bạn đang ở đoạn X và trả lời Y, có thể bạn đang hổng khái niệm Z" + nút "Không đúng, chọn khái niệm khác". | Không cần — evidence là lựa chọn trực tiếp của user, không có tầng suy luận nào. | Không cần suy luận — 100% do người biên soạn gắn tay. |
| **User kiểm soát và recovery thế nào?** | Preview tóm tắt, nút "thử lại/chọn lại", nút đóng bất kỳ lúc nào → quay đúng vị trí đang dừng. | Skip checkpoint, đổi lại lựa chọn, không mất tiến độ. | Mở/đóng, bỏ qua toàn bộ danh sách; xem lại bất cứ lúc nào trong suốt bài. |
