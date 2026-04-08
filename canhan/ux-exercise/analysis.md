# UX exercise — MoMo Moni AI

## Sản phẩm: MoMo — Moni AI Assistant (phân loại chi tiêu)

## 4 paths

### 1. AI đúng
- Người dùng thanh toán 50k tại The coffee house → hệ thống tự gán vào nhóm "Ăn uống"
- Nhãn hiển thị hợp lý nên user không cần can thiệp
- UI: hiển thị category kèm icon, không yêu cầu xác nhận

### 2. AI không chắc
- Người dùng chuyển khoản 200k với nội dung chung chung → AI không xác định rõ, thường đẩy vào "Khác"
- UI: không có prompt gợi ý, user phải tự mở giao dịch để sửa
- Vấn đề: thiếu cơ chế hỏi lại khi dữ liệu không đủ rõ (clarification step bị bỏ qua)

### 3. AI sai
- Người dùng thanh toán viện phí nhưng hệ thống lại gán vào "Mua sắm" hoặc "Dịch vụ"
- Sai sót chỉ lộ ra khi xem tổng hợp chi tiêu
- Cách sửa: mở transaction → chỉnh category → qua nhiều bước
- Vấn đề: không có tín hiệu cho thấy hệ thống học từ hành vi sửa của user

### 4. User mất niềm tin
- Sau nhiều lần tag sai, user không tin báo cáo chi tiêu tự động nữa
- Không có option "tắt auto-tag" hoặc "tag thủ công trước"
- Không có fallback rõ ràng ngoài việc sửa từng giao dịch

## Path yếu nhất: Path 3 + 4
- Sai rồi sửa rất tốn thao tác
- Không có feedback loop minh bạch
- Thiếu cơ chế thoát cho user khi họ không còn tin AI

## Gap marketing vs thực tế
- Marketing hứa hẹn một "Trợ thủ thông minh" (Proactive Assistant) có khả năng thấu hiểu hành vi.
- Thực tế trải nghiệm giống một "Bộ lọc dữ liệu" (Reactive Filter) hơn.
- Gap lớn nhất: Marketing tạo kỳ vọng về một AI có thể quản lý 100% tài chính, nhưng thực tế AI chỉ quản lý được 30% (những gì chi qua MoMo) và xử lý lỗi rất kém.

## Sketch

- As-is: Giao dịch → tag tự động → user xem → sai thì tự sửa
- To-be: Giao dịch → AI gán tag + tính confidence → thấp thì hỏi lại user → user chọn → hệ thống ghi nhớ