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

## CHẶNG 3: HUMAN–AI INTERACTION DESIGN

### 1. Bốn quyết định thiết kế

**Expectation**
* **A (AI):** User cần biết trước khi bấm nút *"Tôi đang bị rối"*: AI sẽ hỏi 1 câu chẩn đoán ngắn rồi đưa **tóm tắt kiến thức nền liên quan đến đúng đoạn đang học** — không phải giải hộ bài tập, không phải đáp án. Giới hạn cần nói rõ: AI suy luận lỗ hổng dựa trên vị trí trong bài + câu trả lời của user, nên có thể đoán sai nếu user trả lời qua loa.
* **B (non-AI):** User cần hiểu đây là **tự đánh giá chủ quan**, hệ thống không chấm điểm hay dùng để xếp loại năng lực — chỉ dùng để quyết định có tua lại hay không.
* **C (non-AI):** User cần hiểu danh sách tiên quyết là **do giảng viên gắn tag sẵn** (tĩnh, không cá nhân hoá) — nếu tự thấy đã nắm vững thì có thể bỏ qua.

**Role and Agency**
* **A:** User chủ động trigger + trả lời 1 câu; AI mới Act (sinh chẩn đoán + tóm tắt). Mặc định AI **Don't Act** — không tự chen ngang bài giảng; chỉ Act sau khi được user "Ask" trước. Vì hậu quả khi sai chỉ là mất 1-2 phút đọc nhầm nội dung, dễ phát hiện (nội dung lệch chủ đề) và dễ phục hồi, nên không cần thêm bước xác nhận giữa chừng.
* **B:** Hoàn toàn **Don't Act** đối với AI — không có suy luận nào, chỉ là điều hướng logic cố định theo lựa chọn click của user.
* **C:** Không phải AI. Hệ thống hiển thị nội dung tĩnh tự động (không phải "hành động" có rủi ro suy luận), nên không nằm trong khung Act/Ask/Don't Act theo nghĩa AI.

**Evidence and Uncertainty**
* **A:** Cần hiển thị AI dựa trên **timestamp/vị trí trong bài giảng + câu trả lời chẩn đoán** của user. Khi không chắc, hệ thống nên nói rõ *"đây là một khả năng"* thay vì khẳng định chắc chắn, và cho phép chọn khái niệm khác.
* **B:** Không có uncertainty AI — evidence chính là lựa chọn tự báo cáo của user, minh bạch tuyệt đối.
* **C:** Evidence là tag tĩnh do người biên soạn gắn — nên ghi nguồn (*"Do giảng viên đề xuất"*) để user phân biệt với gợi ý cá nhân hoá.

**Control and Recovery**
* **A:** User xem trước tóm tắt, có nút *"Không đúng — chọn khái niệm khác"* và nút đóng/dismiss bất kỳ lúc nào; sau khi đóng, quay đúng vị trí đang dừng trong bài giảng.
* **B:** User có thể skip checkpoint nếu đã hiểu, chọn lại mức độ, không có gì bị mất vì chỉ là điều hướng.
* **C:** User có thể mở/đóng bảng tiên quyết tuỳ ý, không bắt buộc tương tác; có thể quay lại xem prerequisite map từ sidebar bất cứ lúc nào trong bài.
---
### 2. Human–AI Decision Table

| Human–AI decision | Option A — AI Tutor Diagnostic Refresher | Option B — In-line Self-Check Checkpoint | Option C — Pre-lesson Prerequisite Map |
|---|---|---|---|
| **User làm gì? AI làm gì?** | User bấm nút *"Tôi đang bị rối"* + trả lời 1 câu chẩn đoán 15s. AI phân tích ngữ cảnh bài giảng + câu trả lời, sinh câu hỏi chẩn đoán và tóm tắt đúng khái niệm bị hổng. | User tự chọn mức hiểu (*"Rõ/Hơi rối/Chưa hiểu"*) sau mỗi đoạn. Không có AI — hệ thống chỉ điều hướng tua lại đoạn tương ứng theo rule cố định. | User đọc lướt danh sách kiến thức nền ở đầu bài, tự bấm vào mục nào chưa nắm. Không có AI — hệ thống chỉ hiển thị metadata/tag đã biên soạn sẵn. |
| **AI Act / Ask / Don't Act? Vì sao?** | **Don't Act mặc định → Act khi được user trigger.** User đã "hỏi" bằng hành động bấm nút, nên AI có thể Act ngay (không cần thêm bước xin phép) vì hậu quả sai thấp, dễ phát hiện, dễ dismiss. | **Don't Act** — không có AI, chỉ logic UI dựa trên lựa chọn tường minh của user. | **Don't Act** — không có AI; nội dung tĩnh do con người biên soạn, không có rủi ro suy luận sai. |
| **User hiểu capability/limit bằng gì?** | Microcopy ngay tại nút/hộp thoại: *"AI đoán dựa trên đoạn bạn đang học + câu trả lời của bạn — có thể chưa chính xác 100%"*. | Label rõ *"Đây là tự đánh giá của bạn, không được chấm điểm hay lưu để xếp loại"*. | Ghi chú nguồn: *"Danh sách do giảng viên đề xuất cho bài này"* ngay cạnh danh sách. |
| **Evidence/uncertainty được thể hiện thế nào?** | Hiển thị *"vì bạn đang ở đoạn X và trả lời Y, có thể bạn đang hổng khái niệm Z"* + nút *"Không đúng, chọn khái niệm khác"* khi AI không chắc. | Không cần — evidence = lựa chọn trực tiếp của chính user, không có tầng suy luận nào để mập mờ. | Không cần suy luận — nhưng nên đánh dấu (badge) nếu tag do hệ thống tự động gắn sau này (chưa áp dụng ở bản này, 100% do người biên soạn). |
| **User kiểm soát và recovery thế nào?** | Preview tóm tắt trước khi đọc hết, nút *"thử lại/chọn lại"*, nút đóng bất kỳ lúc nào $\rightarrow$ quay đúng vị trí đang dừng trong bài giảng. | Có thể skip checkpoint, đổi lại lựa chọn, không mất tiến độ vì chỉ là điều hướng, không sửa nội dung học. | Có thể mở/đóng, bỏ qua toàn bộ danh sách; recovery: xem lại prerequisite map từ sidebar bất cứ lúc nào trong suốt bài, không giới hạn 1 lần đầu. |

---


# Track1_Day18 - Multiple Prototypes - Human–AI design

## CHẶNG 5: KỊCH BẢN PHỎNG VẤN

* **Warm-up / Opening:** *"Chào bạn, nhóm mình đang thử nghiệm 3 cách thiết kế giao diện hỗ trợ tự học trực tuyến, hoàn toàn không phải bài kiểm tra năng lực. Bạn hãy thoải mái thao tác và cứ nói to suy nghĩ trong đầu ra (Think Aloud) nhé, mình sẽ không can thiệp hay hướng dẫn trong lúc bạn làm."*
* **Context Check:** *"Gần đây khi tự học online hoặc xem video bài giảng, có lúc nào bạn gặp khái niệm toán/thuật toán lạ làm bạn bị dừng lại và mất mạch bài của mình không?"*
* **Outcome Task:** *"Bạn đang học bài Gradient Descent trên VLearn, hoặc trên trường, đến đoạn nhắc tới 'Đạo hàm riêng' thì thấy bị quên kiến thức nền. Bạn dùng các option (A, B, C) để lấy lại mạch hiệu bài và tiếp tục bài học."*
---
## CHẶNG 6: Test 3 người khác nhau 

### Feedback Note 1 — Đặng Đức Hòa 

| Tester / Context | Cao Nhật Minh (Sinh viên, thường xuyên tự học online các môn kỹ thuật, và bài học trên trường trong giảng đường nhiều sinh viên) |
|---|---|

| Observation | Note |
|---|---|
| **First action** | Cả 3 option đều thao tác dứt khoát không do dự: Ở A bấm ngay nút cứu trợ, ở B bấm chọn trạng thái ngay khi hiện, ở C bấm liên tục vào từng chip khái niệm — độ tương tác (engagement) tự nhiên cao nhất ở C. |
| **Chỗ dừng, do dự hoặc hiểu sai** | **Option A:** Bạn khựng lại thắc mắc: *"Ủa sao AI biết mình đang vướng cái gì mà tự nhiên quăng ra câu hỏi trắc nghiệm cố định này?"* — cảm giác AI chưa thực sự hiểu mình.<br>**Option B:** Thấy việc chọn *"Chưa hiểu"* rồi bị tua lại video không giải quyết được gốc rễ: *"Đã không hiểu rồi thì tua lại nghe tiếp vẫn không hiểu, cuối cùng vẫn phải mở tab ngoài hỏi Gemini"**.<br>**Option C:** Đọc tóm tắt nhanh thấy tiện, nhưng có lo ngại: *"Nếu bị hổng kiến thức quá nặng thì đọc tóm tắt 1 phút chắc không ngấm nổi"*. |
| **Evidence được đọc hay bỏ qua** | **A:** Có đọc kỹ tóm tắt AI trả về.<br>**B:** Bỏ qua nội dung recap tĩnh.<br>**C:** Đọc rất kỹ từng thẻ tóm tắt khái niệm. |
| **Cách tester sửa hoặc lấy lại control** | Cả 3 option đều tìm thấy và bấm nút quay lại bài học rất nhanh, nút bấm rõ ràng trực quan. |
| **Option được chọn** | **Option C** |
| **Lý do và trade-off** | Thích xem trước toàn bộ kiến thức nền để chủ động chuẩn bị tâm lý trước khi vào bài; nếu hổng nhẹ thì đọc lướt 1 phút là hiểu ngay, tiết kiệm thời gian hơn nhiều so với việc phải ngồi trả lời quiz của AI (A) hay tự chấm cảm giác của mình (B). |
| **Evidence chống lại kỳ vọng** | **Option A:** Tester kỳ vọng AI phải thông minh hơn, tức là phải hỏi xem bạn đang vướng ở đâu trước chứ không phải áp đặt câu hỏi có sẵn.<br>**Option B:** Không giúp chặn được việc chuyển tab, tester vẫn quay lại thói quen cũ là note keyword ra ngoài để tra Google/Gemini. |

**Phân tích 4 lớp:**
* **OBSERVED:** Tester chọn C; thao tác nhanh ở cả 3 bản; phàn nàn rõ ràng rằng A *"chưa lắng nghe đã hỏi"* và B *"không giải quyết được gốc rễ, vẫn phải bật tab ngoài hỏi Gemini"*.
* **INTERPRETED:** Luồng hỏi trắc nghiệm cố định của A bị người học cảm thấy máy móc, thiếu tính cá nhân hóa. Option B thất bại đúng điểm yếu cốt tử: chỉ ghi nhận cảm xúc chứ không cung cấp nội dung gỡ rối, khiến người học vẫn tốn chi phí chuyển ngữ cảnh (switching cost).
* **DECIDED — NEXT CHANGE:** Bổ sung bước AI hỏi mở ngắn gọn trước khi đưa quiz ở Option A; tính tới việc gộp phần giải thích của A vào nhánh *"Chưa hiểu"* của Option B.
* **STILL UNPROVEN:** Liệu tóm tắt ngắn 1 phút ở Option C có thực sự đủ cứu học viên khi họ gặp lỗ hổng kiến thức quá lớn hay không.

---

### Feedback Note 2 — Nguyễn Đức Anh

| Tester / Context | Dương Văn Vũ (Sinh viên IT, có thói quen dùng công cụ AI hỗ trợ khi code/học) |
|---|---|

| Observation | Note |
|---|---|
| **First action** | **A:** Bấm nút cứu trợ ngay và khẳng định nếu đang học dở thì sẽ chọn A vì *"cứu ngay tại thời điểm bị tắc"**.<br>**B:** Bấm chọn mức độ hiểu ngay.<br>**C:** Bấm mở liên tục các chip kiến thức, tỏ ra rất thích thú. |
| **Chỗ dừng, do dự hoặc hiểu sai** | **Option A:** Rất khó chịu khi bị bắt làm trắc nghiệm: *"Đang rối mà bắt chọn đáp án nữa thì mất thời gian quá, thay vì bắt làm bài test thì giải thích luôn khái niệm cho nhanh"**.<br>**Option B:** Nhận xét thẳng là self-check này hơi thừa thãi nếu không có phần giải thích đi kèm; đề xuất gộp luôn AI vào khi bấm *"Chưa hiểu"*.<br>**Option C:** Nhận xét nếu gặp bạn nào lười đọc chữ thì giao diện này không ăn thua vì họ thích có người giải thích từng bước hơn. |
| **Evidence được đọc hay bỏ qua** | **A:** Đọc phần giải thích nhưng lướt qua câu hỏi chẩn đoán.<br>**B:** Không chú ý nội dung tua lại.<br>**C:** Đọc chăm chú các thẻ khái niệm. |
| **Cách tester sửa hoặc lấy lại control** | Nút đóng và quay lại bài học ở cả 3 option đều dễ bấm, không bị kẹt. |
| **Option được chọn** | **Option A** *(Đồng thời đề xuất nên kết hợp cả 3 theo luồng: C ở đầu bài $\rightarrow$ B ở giữa chặng $\rightarrow$ A khi bị tắc)* |
| **Lý do và trade-off** | Option A đánh trúng nhu cầu cứu nguy tức thì ngay lúc đang học dở, nhưng yêu cầu AI phải giải thích thẳng thay vì bắt làm bài test vòng vo. |
| **Evidence chống lại kỳ vọng** | **Option A:** Tester không thích bước làm trắc nghiệm bắt buộc trước khi được cứu — điều này chứng minh ý tưởng AI cứu tại chỗ là đúng, nhưng luồng tương tác hiện tại đang tạo thêm rào cản (friction). |

**Phân tích 4 lớp:**
* **OBSERVED:** Tester chọn A vì tính tức thời nhưng chê gắt gao bước trắc nghiệm bắt buộc; chủ động gợi ý kết hợp luồng C (chuẩn bị) $\rightarrow$ B (dừng phản chiếu) $\rightarrow$ A (cứu nguy).
* **INTERPRETED:** Người học không hề từ chối AI, họ chỉ từ chối việc bị ép làm thêm bài tập khi đang rối não. Sự bức xúc nằm ở bước triển khai chi tiết chứ không phải ở cơ chế cốt lõi.
* **DECIDED — NEXT CHANGE:** Bỏ bước trắc nghiệm ép buộc ở Option A, cho phép AI đưa ngay tóm tắt cốt lõi kèm 1 câu hỏi mở gợi ý; xem xét kết hợp các trạng thái theo hành trình học.
* **STILL UNPROVEN:** Việc tích hợp cả 3 cơ chế theo chuỗi C-B-A có thực sự mượt mà hay sẽ khiến giao diện học tập bị rối rắm và quá tải công cụ.

---

### Feedback Note 3 — Nguyễn Đặng Kỳ Anh 

| Tester / Context | Phạm Khánh Linh (Sinh viên, thường xuyên học slide và tài liệu lý thuyết) |
|---|---|

| Observation | Note |
|---|---|
| **First action** | **A:** Bấm ngay nút trợ giúp.<br>**B:** Bấm chọn trạng thái nhưng nhận xét bấm xong không thấy giải quyết được gì.<br>**C:** Bấm tuần tự vào từng mục kiến thức tiên quyết trên thanh sidebar. |
| **Chỗ dừng, do dự hoặc hiểu sai** | **Option A:** Thắc mắc tương tự tester 1: *"Sao AI không hỏi mình đang kẹt ở từ nào mà đã vội kết luận?"* — muốn AI hỏi trước rồi mới đưa bài học.<br>**Option B:** Cảm thấy không có giá trị thực tế vì tua lại vẫn không hiểu, vẫn phải ghi chú từ khóa để cuối buổi ra hỏi chatbot bên ngoài.<br>**Option C:** Góp ý về phạm vi: *"Nếu bài lý thuyết mà tóm tắt hết sạch ở sidebar thì người học lười nghe giảng mất; chỉ nên tóm tắt theo từng slide/phân đoạn thôi"*. |
| **Evidence được đọc hay bỏ qua** | **A:** Có đọc phần tóm tắt.<br>**B:** Hoàn toàn lướt qua.<br>**C:** Đọc kỹ và so sánh với nội dung bài học. |
| **Cách tester sửa hoặc lấy lại control** | Thao tác đóng mở popup và quay về luồng video diễn ra mượt mà ở cả 3 phương án. |
| **Option được chọn** | **Option A** |
| **Lý do và trade-off** | Chọn A vì giải quyết vấn đề ngay tại chỗ giúp không bị đứt mạch học, với điều kiện AI phải chịu khó lắng nghe và hỏi người học trước khi đưa giải pháp. |
| **Evidence chống lại kỳ vọng** | **Option A:** Tiếp tục xuất hiện yêu cầu AI phải tương tác mở thay vì đưa câu hỏi chẩn đoán đóng.<br>**Option C:** Việc hiển thị toàn bộ kiến thức cùng lúc có thể làm giảm động lực theo dõi bài giảng chi tiết. |

**Phân tích 4 lớp:**
* **OBSERVED:** Tester chọn A vì khả năng xử lý tại chỗ; đồng thời chỉ ra Option B hoàn toàn vô dụng nếu không có nội dung cứu trợ; góp ý Option C nên chia nhỏ theo từng slide thay vì gom cả bài.
* **INTERPRETED:** Việc 2/3 tester độc lập (Minh, Linh) cùng phàn nàn về việc AI *"chưa hỏi đã trả lời"* khẳng định đây là một điểm nghẽn trải nghiệm (UX breakdown) thực sự của Option A.
* **DECIDED — NEXT CHANGE:** Thu gọn phạm vi hiển thị kiến thức tiên quyết của Option C theo từng phân đoạn bài giảng; nâng cấp Option A thành đối thoại gợi mở 2 chiều.
* **STILL UNPROVEN:** Liệu Option C chia theo slide có thực sự hiệu quả hơn cho các bài học thực hành so với bài học lý thuyết thuần túy hay không.

---

## GROUP FEEDBACK SYNTHESIS

| Tiêu chí | Feedback 1  | Feedback 2  | Feedback 3 | Pattern tổng hợp & Khác biệt |
|---|---|---|---|---|
| **First action** | Bấm dứt khoát cả 3, thao tác ở C nhiều nhất | Bấm ngay cả 3, hào hứng với C | Thao tác tự nhiên trên cả 3 phương án | **Pattern chung (3/3):** Cả 3 tester đều không gặp khó khăn trong việc tìm nút hay hiểu cách bấm (Discoverability đạt 100%). |
| **Breakdown chính** | A: AI tự biên tự diễn; B: vẫn phải ra ngoài hỏi Gemini | A: ép làm quiz gây bực mình; B: self-check vô nghĩa nếu thiếu nội dung | A: AI chưa chịu hỏi user; B: tua lại không giúp hiểu bài | **Pattern lỗi (3/3):** Option B thất bại hoàn toàn vì không cung cấp nội dung cứu trợ, người học vẫn bị dính chi phí chuyển tab.<br>**Pattern lỗi (2/3):** Option A gây ức chế do luồng hỏi-đáp trắc nghiệm áp đặt, thiếu tương tác lắng nghe. |
| **Cách lấy lại control** | Nút quay lại trực quan, dễ bấm | Nút phục hồi rõ ràng, không bị lạc | Thao tác đóng/mở mượt mà | **Pattern chung (3/3):** Đường lui và cơ chế lấy lại quyền kiểm soát (Control & Recovery) ở cả 3 option đều đạt chuẩn. |
| **Option được chọn** | **Option C** | **Option A** (đề xuất luồng C $\rightarrow$ B $\rightarrow$ A) | **Option A** | **Khác biệt:** 2/3 tester ưu tiên Option A vì tính tức thời (cứu đúng lúc); 1/3 chọn Option C vì muốn chủ động nắm tổng quan trước để không bị bất ngờ. |
| **Trade-off ghi nhận** | C nhanh nhưng lo ngại không cứu được lỗ hổng nặng | A tức thì nhưng friction luồng hỏi-đáp cao | A tốt tại chỗ nhưng cần AI thông minh hơn; C cần chia theo slide | Không có option nào hoàn hảo tuyệt đối: A mạnh về giải quyết tức thì nhưng tương tác còn thô; C mạnh về chuẩn bị nhưng thụ động nếu học viên lười đọc. |

---

### Next Change chốt:
> **Tái cấu trúc luồng tương tác của Option A:** Loại bỏ hoàn toàn bước trắc nghiệm ép buộc. Thay vào đó, khi người học bấm *"Tôi đang bị rối"*, AI sẽ hiển thị ngay một câu hỏi mở ngắn gọn (*"Bạn đang thấy cấn ở khái niệm nào trong đoạn này?"*) và đưa ra thẻ giải thích trọng tâm ngay lập tức. Đồng thời, lấy chính module giải thích này gắn vào nhánh *"Chưa hiểu"* của Option B để biến checkpoint tự đánh giá thành điểm cứu trợ thực chất. Đối với Option C, thu gọn phạm vi hiển thị theo từng phân đoạn video thay vì bung toàn bộ kiến thức cả bài.

### Evidence dẫn tới quyết định này:
1. **3/3 tester** đều xác nhận Option B hiện tại vô dụng vì không có nội dung giải thích, người học vẫn phải bỏ sang tab ngoài hỏi Gemini $\rightarrow$ Bắt buộc phải nhúng nội dung giải thích vào nếu muốn giữ Option B.
2. **3/3 tester** đều phản ánh luồng hiện tại của Option A gây cản trở: 2 người (Minh, Linh) cảm thấy AI chưa lắng nghe mình, 1 người (Vũ) bức xúc vì đang cần hiểu gấp lại bị bắt làm bài test trắc nghiệm.

### Still Unproven:
* Chưa kiểm chứng được việc nhúng AI vào nhánh *"Chưa hiểu"* của Option B có làm mất đi tính nhanh gọn, nhẹ nhàng ban đầu của giao diện tự đánh giá hay không.
* Chưa có số liệu thực tế chứng minh việc chia nhỏ Option C theo từng slide có giúp tăng tỷ lệ xem của những học viên có thói quen "lười đọc lý thuyết" hay không.

---

## AI SUPPORT LOG

### 1. Đặng Đức Hòa (`2A202601351`) — Option A (AI Tutor)
* **AI đã giúp tôi ở đâu?**  
  AI hỗ trợ viết mã HTML/JS cho khung hội thoại của AI Tutor trên prototype và sinh nhanh nội dung dữ liệu giả định (canned AI output) cho câu hỏi chẩn đoán và đoạn tóm tắt khái niệm *Đạo hàm riêng*.
* **AI sai, hời hợt hoặc làm các options giống nhau ở đâu?**  
  Ban đầu AI sinh ra đoạn giải thích quá dài dòng như một bài giảng hoàn chỉnh, đồng thời đề xuất bắt người học làm tận 3 câu trắc nghiệm phức tạp, làm mất hoàn toàn tính "cứu nguy nhanh tại chỗ" của Option A. 
  AI tutor của tôi bị lỗi hiển thị và bị không hợp lý ở chỗ khi chọn vào cần trợ giúp thì lại bắt người dùng trả lời luôn chưa hỏi người dùng cần biết thông tin gì, hay chưa hiểu thông tin gì. kể cả khi fix lỗi làm tận 3 câu trắc nghiệm thì vẫn đặt ra 1 câu hỏi để người dùng trả lời làm người dùng bị miss các kiến thức của bài học.
* **Tôi đã tự sửa hoặc quyết định lại điều gì?**  
  Tôi đã chủ động cắt gọt nội dung tóm tắt xuống còn 3 dòng cốt lõi, giới hạn chỉ còn 1 câu hỏi tương tác ngắn 15 giây, và sau khi test thực tế đã quyết định bỏ hẳn bước trắc nghiệm ép buộc để AI giải thích trực tiếp cho người học. hoặc hướng thứ 2 là có thể hỏi trước người dùng cần gì rồi mới đặt 1 câu hỏi hoặc khi có câu trả lời của người dùng thì mới trả lời.

---

### 2. Nguyễn Đức Anh (`2A202601063`) — Option B (In-line Self-Check)
* **AI đã giúp tôi ở đâu?**  
  AI giúp viết logic JavaScript cho điểm dừng Checkpoint tự động bật lên khi video chạy đến giây thứ 45 và điều hướng tua ngược video lại 15 giây khi người học chọn *"Chưa hiểu"*.
* **AI sai, hời hợt hoặc làm các options giống nhau ở đâu?**  
  AI có xu hướng gợi ý nhét thêm chatbot thông minh vào giải thích ngay trong Checkpoint của Option B, làm Option B bị trùng lặp cơ chế với option A, tôi muốn mỗi option đều khác nhau nhưng mà AI lại cứ muốn cả 3 option hỗ trợ cho nhau. THỰC RA TÔI MUỐN VỪA TUA LẠI CẢ VIDEO VÀ CẢ PHẦN GIẢI THÍCH NHANH Ở DƯỚI LUÔN, NHƯNG MÀ AI CHƯA GIÚP TÔI LÀM ĐƯỢC TUA NGƯỢC VIDEO.
* **Tôi đã tự sửa hoặc quyết định lại điều gì?**  
  Tôi kiên quyết giữ Option B là phương án thuần **Non-AI (UI check-in)** đơn giản với 3 nút bấm tường minh để kiểm tra đúng giả thuyết về hành vi tự phản chiếu của người học mà không bị nhiễu bởi yếu tố AI. Tôi xác định không cần AI vào option B

---

### 3. Nguyễn Đặng Kỳ Anh (`2A202601501`) — Option C (Prerequisite Map)
* **AI đã giúp tôi ở đâu?**  
  AI giúp thiết kế cấu trúc CSS thanh Sidebar, dàn các chip kiến thức tiên quyết và rà soát lại bảng Human–AI Decision Table để đảm bảo 3 options phân tách rõ ràng 3 option với nhau, mỗi option có 1 lợi thế ưu điển riêng, tuy không hoàn hảo nhưng cũng giúp tôi định hình rõ ràng hơn về cả 3 option này.
* **AI sai, hời hợt hoặc làm các options giống nhau ở đâu?**  
  AI viết phần tóm tắt ở Sidebar quá chung chung và tóm tắt của bài học quá là dài khiến nhiều người sẽ không đọc. Khi tôi yêu cầu lại thì lại giải thích quá chi tiết toàn bộ bài giảng ở đầu bài học dẫn đến người học khi đọc mỗi cái tóm tắt ở sidebar mà bỏ qua phần tóm tắt chi tiết ở dưới sẽ bị mất các kiến thức nền tảng hoặc quá trình suy luận của bài học.ngoài ra tôi cũng muốn AI có thể phân chia các chip kiến thức tiên quyết theo từng slide cụ thể thay vì trải dài cả bài.
* **Tôi đã tự sửa hoặc quyết định lại điều gì?**  
  Tôi đã sửa lại các thẻ tóm tắt thành dạng vi mô (micro-summary 1 phút), chỉ nêu định nghĩa nền tảng và công thức then chốt; đồng thời sau khi nhận feedback từ tester Linh, tôi đã yêu cầu AI chia các chip kiến thức tiên quyết theo từng slide cụ thể thay vì trải dài cả bài.


