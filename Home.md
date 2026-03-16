Welcome to the marker wiki!

Công cụ convert PDF → Markdown chính xác nhất cho RAG: dự án nguồn mở hơn 30k⭐ đang được dùng rất nhiều trong pipeline AI 🔥

Một trong những bước khó nhất khi xây RAG hoặc AI knowledge base là:
chuyển tài liệu như PDF, DOCX, PPT… thành text sạch và có cấu trúc.

Copy thủ công thường làm hỏng:
• bảng
• công thức
• layout nhiều cột
• header/footer lặp lại.

Dự án Marker được tạo ra để giải quyết vấn đề đó:
một hệ thống document parser có thể chuyển tài liệu thành Markdown, JSON, HTML hoặc chunks với độ chính xác cao. ￼

Ý tưởng chính

Marker phân tích layout của tài liệu rồi tái tạo lại nội dung dưới dạng có cấu trúc.

Hệ thống có thể:

• chuyển PDF, image, PPTX, DOCX, XLSX, HTML, EPUB
• giữ nguyên bảng, code block, link và công thức
• trích xuất hình ảnh từ tài liệu
• loại bỏ header/footer và các artifact. ￼

Điểm đặc biệt

Marker không chỉ là OCR đơn giản mà là pipeline AI cho document parsing:
1. OCR và trích xuất text
2. phát hiện layout và thứ tự đọc
3. chuẩn hóa từng block (table, paragraph, equation…)
4. render lại thành Markdown hoặc JSON. ￼

Ngoài ra có thể bật LLM mode để cải thiện độ chính xác khi xử lý bảng hoặc layout phức tạp. ￼

Ứng dụng thực tế

• chuẩn bị dữ liệu cho RAG
• chuyển paper nghiên cứu sang Markdown
• ingest tài liệu cho AI chatbot
• xây knowledge base từ PDF

Trong hệ sinh thái AI hiện nay, rất nhiều pipeline RAG đều bắt đầu bằng bước:

PDF → Markdown → chunk → embedding.

Và Marker đang trở thành một trong những công cụ mạnh nhất cho bước đầu tiên này.