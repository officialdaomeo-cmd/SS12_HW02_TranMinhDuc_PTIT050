# Prompts tạo tài liệu SRS cho tính năng eKYC

Dưới đây là danh sách các Prompt (câu lệnh) được sử dụng để cung cấp cho AI (ví dụ: ChatGPT, Gemini, Antigravity) nhằm sinh ra tài liệu SRS hoàn chỉnh từ dữ liệu Phân tích nghiệp vụ (Bài 01).

**Prompt 1: Khởi tạo phần Introduction và Overall Description**
```text
Đóng vai là một Senior Business Analyst. Dựa vào thông tin Phân tích nghiệp vụ của dự án số hóa quy trình mở thẻ bằng eKYC - ABC Bank, hãy viết Phần 1 (Introduction) và Phần 2 (Overall Description) cho tài liệu Software Requirements Specification (SRS) của tính năng eKYC. 
Yêu cầu cấu trúc bắt buộc: 
- Phần 1 gồm: Purpose (Mục đích tài liệu), Scope (Phạm vi hệ thống eKYC), Definitions & Acronyms (Các thuật ngữ như eKYC, OCR, Liveness Check...).
- Phần 2 gồm: Product Perspective (Góc nhìn sản phẩm), User Classes and Characteristics (Đặc điểm người dùng), Constraints (Các giới hạn về luật pháp, công nghệ).
```

**Prompt 2: Khởi tạo phần Specific Functional Requirements và Non-Functional Requirements**
```text
Tiếp tục tài liệu SRS trên, hãy viết Phần 3 (Specific Functional Requirements) và Phần 4 (Non-Functional Requirements).
Yêu cầu cấu trúc bắt buộc:
- Phần 3: Phải mô tả chi tiết các module chức năng: Đăng ký tài khoản, Upload & Đọc CCCD (OCR), Xác thực khuôn mặt, Kích hoạt tài khoản. Hãy dựa vào các Use Case và User Story từ dữ liệu phân tích nghiệp vụ.
- Phần 4: Phải chỉ rõ các tiêu chuẩn về: Security (Bảo mật dữ liệu cá nhân theo quy định), Performance (Thời gian phản hồi API, thời gian xử lý OCR, Liveness Check), Availability (Tính sẵn sàng của hệ thống ở mức 99.9%).
```

**Prompt 3: Tạo Visual Diagram bằng Mermaid**
```text
Dựa vào các Use Case trong luồng nghiệp vụ eKYC đã phân tích, hãy sinh mã Mermaid để vẽ Use Case Diagram (sơ đồ Use Case). Sơ đồ này sẽ được đặt vào Phần 5 của tài liệu SRS để mô tả luồng thao tác của User (Khách hàng) và System (Hệ thống eKYC, Core Banking). 
Lưu ý: Mermaid không có loại biểu đồ use case chuyên biệt, hãy sử dụng loại 'flowchart' với các node dạng hình tròn/viên thuốc để mô phỏng biểu đồ Use Case một cách trực quan nhất.
```
