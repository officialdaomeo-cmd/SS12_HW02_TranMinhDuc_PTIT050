# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS)
## Dự án: Số hóa quy trình mở thẻ bằng eKYC - ABC Bank
**Ngày cập nhật:** 16/07/2026
**Phiên bản:** 1.0
**Tác giả:** Business Analyst Team

---

## Phần 1: Introduction (Giới thiệu chung)

### 1.1 Purpose (Mục đích tài liệu)
Tài liệu Software Requirements Specification (SRS) này nhằm mục đích đặc tả chi tiết các yêu cầu chức năng và phi chức năng cho tính năng mở tài khoản trực tuyến (eKYC) của ứng dụng ABC Bank. Tài liệu này đóng vai trò là cơ sở để đội ngũ Development tiến hành lập trình và đội ngũ QA xây dựng kịch bản kiểm thử (Test Case). Đồng thời, đây là tài liệu bàn giao (Handover) chính thức để đảm bảo sự đồng thuận giữa Ban Giám Đốc, BA và các bộ phận kỹ thuật về phạm vi sản phẩm.

### 1.2 Scope (Phạm vi hệ thống eKYC)
Phạm vi của tính năng eKYC bao gồm việc số hóa toàn bộ quy trình đăng ký và mở tài khoản thanh toán mới cho khách hàng trực tiếp trên ứng dụng di động, theo đúng định hướng "Zero manual operation".
Hệ thống eKYC sẽ bao phủ:
- Xác thực số điện thoại bằng OTP.
- Nhận diện và trích xuất dữ liệu từ giấy tờ tùy thân bằng công nghệ OCR.
- Xác thực thực thể sống (Liveness Check) và so khớp khuôn mặt (Face Matching).
- Tích hợp kiểm tra tự động các rủi ro gian lận, rửa tiền (Fraud/AML/Blacklist).
- Tích hợp với hệ thống Core Banking để tự động cấp phát số CIF và số tài khoản mà không cần nhân viên ngân hàng can thiệp.

### 1.3 Definitions, Acronyms and Abbreviations (Định nghĩa, Từ viết tắt)
- **eKYC (Electronic Know Your Customer):** Định danh khách hàng điện tử.
- **OCR (Optical Character Recognition):** Công nghệ nhận dạng ký tự quang học, dùng để trích xuất chữ viết/số từ hình ảnh giấy tờ tùy thân.
- **Liveness Check:** Thuật toán kiểm tra thực thể sống nhằm đảm bảo thao tác định danh được thực hiện bởi người thật tại thời gian thực, chống giả mạo bằng ảnh in, video.
- **Face Matching:** Quá trình so khớp khuôn mặt được chụp trực tiếp với ảnh chân dung trên mặt trước giấy tờ tùy thân.
- **CIF (Customer Information File):** Tệp thông tin khách hàng lưu trữ trong hệ thống lõi (Core Banking).
- **AML (Anti-Money Laundering):** Hệ thống/quy trình phòng chống rửa tiền.
- **Blacklist:** Danh sách đen chứa các thông tin (số điện thoại, CMND/CCCD, khuôn mặt) có lịch sử gian lận hoặc bị cấm mở tài khoản.
- **OTP (One Time Password):** Mật khẩu sử dụng một lần để xác thực.

---

## Phần 2: Overall Description (Mô tả tổng quan)

### 2.1 Product Perspective (Góc nhìn sản phẩm)
Tính năng eKYC là một phân hệ mới (module) được phát triển và tích hợp trực tiếp vào ứng dụng Mobile Banking hiện tại của ABC Bank. Tính năng này sẽ đóng vai trò như một luồng Onboarding số hóa 100%. Nó không hoạt động độc lập mà tương tác chặt chẽ với các hệ thống backend có sẵn:
- **Core Banking:** Để khởi tạo hồ sơ CIF và tạo tài khoản thanh toán sau khi định danh thành công.
- **Fraud Detection/AML System:** Để rà soát khách hàng trước khi quyết định cấp tài khoản.
- **SMS/Email Gateway:** Để gửi mã OTP xác thực và thông báo kết quả cuối cùng.

### 2.2 User Classes and Characteristics (Đặc điểm người dùng)
- **Khách hàng mới (Customer):** Là các công dân từ đủ 18 tuổi trở lên (theo ngày sinh trên CCCD), chưa từng có tài khoản tại ABC Bank. Do tệp khách hàng rất đa dạng về trình độ công nghệ, giao diện UI/UX yêu cầu phải cực kỳ trực quan, có hướng dẫn từng bước rõ ràng bằng tiếng Việt (đặc biệt ở bước chụp ảnh và quét khuôn mặt).
- **Quản trị viên / Giao dịch viên (Admin / Teller):** Là nhân viên ngân hàng. Với định hướng "Zero manual operation", nhóm người dùng này sẽ KHÔNG tham gia vào luồng hoạt động chuẩn (Happy path), mà chỉ can thiệp xử lý ở các trường hợp ngoại lệ (Exception Handling) khi quy trình tự động thất bại hoặc hệ thống cảnh báo rủi ro.

### 2.3 Constraints (Các giới hạn về luật pháp, công nghệ)
- **Giới hạn luật pháp:** Phải tuân thủ nghiêm ngặt quy định về bảo vệ dữ liệu cá nhân (Nghị định 13/2023/NĐ-CP) và các thông tư của Ngân hàng Nhà nước về mở tài khoản thanh toán bằng phương thức điện tử.
- **Giới hạn công nghệ:**
  - Tỷ lệ so khớp khuôn mặt (Matching Score) tối thiểu để hệ thống duyệt tự động là 85%.
  - Tính năng yêu cầu thiết bị di động của khách hàng có camera hoạt động tốt và kết nối internet ổn định để truyền tải hình ảnh/video độ phân giải cao.
- **Giới hạn nghiệp vụ:** Chỉ chấp nhận Căn cước công dân (CCCD) và Chứng minh nhân dân (CMND) của Việt Nam hợp lệ, chưa hết hạn.

---

## Phần 3: Specific Functional Requirements (Yêu cầu chức năng chi tiết)

### 3.1 Module Đăng ký tài khoản
- **REQ-01.01:** Hệ thống cho phép người dùng nhập số điện thoại để bắt đầu đăng ký.
- **REQ-01.02:** Hệ thống gửi mã xác thực OTP (gồm 6 chữ số) qua tin nhắn SMS tới số điện thoại vừa nhập.
- **REQ-01.03:** Hệ thống xác thực mã OTP người dùng nhập vào. OTP có hiệu lực trong vòng 3 phút.
- **REQ-01.04:** Hệ thống kiểm tra số điện thoại chưa từng được đăng ký trong hệ thống ABC Bank. Nếu đã tồn tại, hiển thị thông báo lỗi tương ứng.

### 3.2 Module Upload & Đọc CCCD (OCR)
- **REQ-02.01:** Ứng dụng tích hợp camera, cung cấp khung (frame) hướng dẫn để khách hàng chụp mặt trước và mặt sau của CMND/CCCD.
- **REQ-02.02:** Hệ thống tự động phân tích chất lượng ảnh (độ sáng, độ nét, chống lóa, phát hiện mất góc) và bật cảnh báo tức thì yêu cầu người dùng chụp lại nếu ảnh không đạt tiêu chuẩn.
- **REQ-02.03:** Hệ thống thực thi công nghệ OCR để trích xuất tự động các dữ liệu: Số CMND/CCCD, Họ và tên, Ngày sinh, Quê quán, Địa chỉ thường trú, Ngày hết hạn.
- **REQ-02.04:** Hệ thống hiển thị toàn bộ thông tin đã trích xuất dưới dạng biểu mẫu (form) để người dùng có thể kiểm tra và tự động khóa các trường quan trọng (Số CCCD, Họ tên) không cho chỉnh sửa tay.

### 3.3 Module Xác thực khuôn mặt
- **REQ-03.01:** Ứng dụng hiển thị màn hình hướng dẫn thao tác (chớp mắt, mỉm cười, quay đầu trái/phải) để chuẩn bị quay video/ảnh selfie định danh.
- **REQ-03.02:** Thực hiện **Liveness Check**: Hệ thống phân tích thời gian thực dữ liệu từ camera để loại bỏ các trường hợp giả mạo (đưa ảnh giấy, màn hình điện thoại/máy tính thay vì người thật).
- **REQ-03.03:** Thực hiện **Face Matching**: Hệ thống đối chiếu hình ảnh selfie vừa quét với ảnh chân dung cắt ra từ mặt trước của CCCD. Trả về tỷ lệ trùng khớp (Matching Score).
- **REQ-03.04:** Nếu Matching Score >= 85%, hệ thống cho phép qua bước tiếp theo. Nếu < 85%, báo lỗi và cho phép thực hiện lại tối đa 3 lần, sau 3 lần điều hướng sang luồng hỗ trợ thủ công.

### 3.4 Module Kích hoạt tài khoản
- **REQ-04.01:** Hệ thống truyền thông tin khách hàng (bao gồm dữ liệu OCR và ảnh khuôn mặt) sang hệ thống Fraud/AML để tự động đối chiếu với Blacklist.
- **REQ-04.02:** Hệ thống hiển thị các Điều khoản & Điều kiện (T&C) sử dụng dịch vụ. Cho phép khách hàng tích chọn "Đồng ý" hoặc ký chữ ký điện tử.
- **REQ-04.03:** Hệ thống tự động đóng gói dữ liệu và gọi API sang hệ thống Core Banking để khởi tạo khách hàng (tạo CIF) và sinh số tài khoản thanh toán lập tức.
- **REQ-04.04:** Hệ thống gửi thông báo kích hoạt thành công qua SMS và Email, bao gồm Số tài khoản và Hướng dẫn đăng nhập ứng dụng.

---

## Phần 4: Non-Functional Requirements (Yêu cầu phi chức năng)

### 4.1 Security (Bảo mật dữ liệu cá nhân)
- **SEC-01:** Tất cả dữ liệu hình ảnh, thông tin cá nhân (PII) truyền tải qua internet phải được mã hóa theo chuẩn bảo mật TLS 1.2 hoặc cao hơn.
- **SEC-02:** Dữ liệu nhạy cảm lưu trữ tại server (Data at rest) phải được mã hóa để phòng ngừa rò rỉ dữ liệu (tuân thủ PCI-DSS và Nghị định 13).
- **SEC-03:** Các phiên làm việc (Session) trên ứng dụng tự động hết hạn (Timeout) sau 5 phút không có tương tác để bảo vệ người dùng.

### 4.2 Performance (Hiệu năng)
- **PERF-01 (Thời gian OCR):** Quá trình xử lý và trích xuất dữ liệu OCR phải trả về kết quả trong thời gian tối đa **3 giây** cho mỗi mặt giấy tờ.
- **PERF-02 (Thời gian định danh khuôn mặt):** Luồng xử lý Liveness Check kết hợp Face Matching qua API từ bên thứ 3 không được vượt quá **3 giây**.
- **PERF-03 (API Response Time):** API tạo CIF và sinh số tài khoản kết nối sang Core Banking yêu cầu thời gian phản hồi không quá **1.5 giây**.

### 4.3 Availability (Tính sẵn sàng)
- **AVAIL-01:** Hệ thống eKYC phải đảm bảo thời gian hoạt động (Uptime) liên tục ở mức tối thiểu **99.9%**, phục vụ hoạt động mở thẻ 24/7.
- **AVAIL-02:** Trong trường hợp bảo trì hệ thống định danh lõi, ứng dụng phải hiển thị thông báo gián đoạn dịch vụ thay vì hiển thị lỗi kỹ thuật khó hiểu cho người dùng.

---

## Phần 5: Visual Diagram (Sơ đồ trực quan)

Sơ đồ Use Case dưới đây mô phỏng luồng thao tác của các tác nhân (Khách hàng, Hệ thống eKYC, Hệ thống lõi) trong toàn bộ quá trình mở tài khoản:

```mermaid
flowchart LR
    %% Định dạng các thành phần
    classDef actorStyle fill:#2c3e50,stroke:#fff,stroke-width:2px,color:#fff,shape:circle;
    classDef usecaseStyle fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff,shape:rect,rx:15;
    
    %% Khai báo Actors
    Customer(("👤 Khách hàng\n(Customer)")):::actorStyle
    CoreBank(("🏦 Core Banking &\nAML System")):::actorStyle
    
    %% Phân hệ eKYC (System Boundary)
    subgraph eKYC_System [Phân hệ eKYC - ABC Bank]
        direction TB
        UC1(["UC01: Đăng ký & Xác thực OTP"]):::usecaseStyle
        UC2(["UC02: Upload & Đọc CCCD (OCR)"]):::usecaseStyle
        UC3(["UC03: Quét khuôn mặt (Liveness check)"]):::usecaseStyle
        UC4(["UC04: So khớp khuôn mặt (Face Matching)"]):::usecaseStyle
        UC5(["UC05: Kiểm tra Blacklist/AML"]):::usecaseStyle
        UC6(["UC06: Khởi tạo CIF & Cấp tài khoản"]):::usecaseStyle
        UC7(["UC07: Gửi thông báo & Kích hoạt"]):::usecaseStyle
    end
    
    %% Mapping Actor với Use Cases
    Customer ---> UC1
    Customer ---> UC2
    Customer ---> UC3
    
    UC1 ---> UC2
    UC2 ---> UC3
    UC3 ---> UC4
    UC4 ---> UC5
    UC5 ---> UC6
    UC6 ---> UC7
    
    UC7 ---> Customer
    
    %% Mapping Hệ thống bên ngoài với Use Cases
    UC5 <---> CoreBank
    UC6 <---> CoreBank
```

> **Ghi chú về Biểu đồ:**
> Biểu đồ sử dụng cú pháp Flowchart của Mermaid để mô phỏng Use Case Diagram. Khách hàng thực hiện tuần tự các Use Case giao tiếp với Hệ thống eKYC. Hệ thống eKYC tự động xử lý nội bộ các bước OCR, Liveness Check và Face Matching, sau đó kết nối giao tiếp với hệ thống bên ngoài là Core Banking / AML System để thực hiện cấp tài khoản hoàn tất luồng thao tác.

---
**-- HẾT TÀI LIỆU --**
