# Prototype Instructions — Track 1 Day 18

Hướng dẫn chạy 3 prototype HTML tĩnh trong [day18-prototypes/](day18-prototypes/) để test theo task chung mô tả trong [three-option-design-sheet.md](three-option-design-sheet.md).

## 1. Cấu trúc file

```
day18-prototypes/
├── index.html      # Trang khởi động — chọn 1 trong 3 option
├── option-a.html   # AI Tutor Diagnostic Refresher
├── option-b.html   # Self-check sau mỗi đoạn
├── option-c.html   # Bản đồ khái niệm hiển thị sẵn
└── shared.css      # Style dùng chung cho cả 3 option
```

Không có build step, không có dependency ngoài, không gọi network (không `fetch`/API) — toàn bộ là HTML/CSS/JS thuần chạy phía client.

## 2. Cách chạy

**Cách nhanh nhất — mở trực tiếp bằng trình duyệt:**

1. Mở file `day18-prototypes/index.html` bằng trình duyệt bất kỳ (double-click, hoặc kéo thả vào cửa sổ browser).
2. Vì không có lời gọi mạng/module nào, mở qua đường dẫn `file://` là chạy đủ chức năng — không bắt buộc phải chạy local server.

**Cách khuyến nghị khi dùng VS Code — Live Server:**

1. Cài extension "Live Server" (nếu chưa có).
2. Chuột phải vào `day18-prototypes/index.html` → "Open with Live Server".
3. Ưu điểm: tự reload khi sửa file, tránh vài giới hạn nhỏ của trình duyệt với `file://` (ví dụ một số trình duyệt chặn `localStorage` trên `file://`).

**Cách thay thế — local server bằng Python (nếu có sẵn):**

```powershell
cd day18-prototypes
python -m http.server 5500
```

Sau đó mở `http://localhost:5500` trên trình duyệt.

## 3. Luồng test

1. Từ `index.html`, chọn 1 trong 3 thẻ Option A / B / C.
2. Mỗi option mở ra cùng một bài học "Gradient Descent — Đạo hàm riêng" nhưng critical interaction khác nhau theo bảng ở [three-option-design-sheet.md](three-option-design-sheet.md#3-divergent-variables):
   - **Option A:** nút "Tôi đang bị rối" → AI chẩn đoán → tóm tắt khái niệm.
   - **Option B:** câu hỏi tự đánh giá ("Rõ / Hơi rối / Chưa hiểu") sau mỗi đoạn.
   - **Option C:** panel "Kiến thức cần có" hiển thị sẵn ở đầu bài, bấm từng chip để xem tóm tắt.
3. Dùng nút "↩ Về danh sách" (góc trên) để quay lại `index.html` và thử option khác.
4. Dùng nút "🔄 Reset" để load lại trạng thái ban đầu của trang (xoá mọi tương tác đã làm trong phiên hiện tại).