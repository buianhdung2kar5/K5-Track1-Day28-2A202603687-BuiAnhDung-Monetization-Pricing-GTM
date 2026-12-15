# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được. Xoá các dòng `<!-- … -->` khi đã viết xong cũng được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI cho trung tâm tiếng Anh | Phần mềm | Chủ trung tâm | Các phần mềm chatbot trả phí theo tháng |
| Câu B · nhận một phần việc đang có người làm | Tư vấn viên trực tin nhắn buổi tối và cuối tuần cho trung tâm tiếng Anh | Nhân sự | Chủ trung tâm | Lương 2 tư vấn viên ca tối và cuối tuần: 18.000.000đ/tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Chủ trung tâm đang chi 18.000.000đ/tháng từ túi nhân sự cho hai tư vấn viên ca tối. Tiền này đã nằm sẵn trong ngân sách, nên chuyển một phần sang trợ lý dễ hơn xin thêm ngân sách phần mềm mới.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn buổi tối (18h–23h) và cuối tuần |
| 2. Hôm nay ai làm | Hai tư vấn viên trực ca tối và cuối tuần |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 18.000.000đ/tháng tiền lương, cho khoảng 1.350 cuộc (45% của 3.000 cuộc, theo đề bài A) |
| 4. Ai duyệt khoản đó | Chủ trung tâm |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`. Thêm dòng nếu cần.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Xử lý ca khó, khiếu nại | Vẫn để người | Phàn nàn, hoàn phí, tình huống ngoài bảng thông tin |
| Tiếp phụ huynh muốn gặp người | Vẫn để người | Chuyển ngay khi được yêu cầu |
| Trả lời học phí, lịch khai giảng | Sản phẩm nhận | Theo bảng thông tin của trung tâm |
| Đặt lịch học thử | Sản phẩm nhận | Theo đề bài A |
| Duyệt ưu đãi, giảm học phí | Vẫn để người | Trợ lý không tự hứa giá ngoài bảng công bố |
| Tư vấn lộ trình, xếp khóa | Vẫn để người | Cần đánh giá trình độ thật của học viên |

## Định nghĩa một job

- Một job là: một cuộc hội thoại tư vấn mà trợ lý trả lời đến hết, không chuyển người, và phụ huynh không hỏi lại trong 24 giờ sau câu trả lời cuối.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Phụ huynh được trả lời xong ngay trong tối, trung tâm không phải cử người trực |
| Đếm tự động được không? Đếm bằng gì? | Được. Đếm từ log hội thoại: không có cờ chuyển người và không có tin nhắn mới trong 24 giờ |
| Viết thành câu chặt được không? | Được, như câu định nghĩa ở trên. Tỷ lệ 70% của đề chưa tính điều kiện 24 giờ: đây là giả định, sẽ đo lại bằng log chạy thử |
