# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn. Không viết "AI của chúng tôi rất chính xác". Thành thật về khoảng trống được điểm cao hơn bịa nội dung.

### 1. AI có bịa không, nói sai với khách thì sao?

Trợ lý chỉ trả lời từ bảng học phí và lịch học mà trung tâm đã duyệt. Câu nào ngoài bảng thì chuyển cho tư vấn viên. Mỗi tháng đọc lại 5% số hội thoại, và trung tâm có nút tắt trợ lý bất cứ lúc nào. Nếu trợ lý nói sai giá, trung tâm đính chính với phụ huynh và mình sửa trong 24 giờ.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Không. Tin nhắn, thông tin phụ huynh và học viên không được dùng để huấn luyện mô hình. Mình chỉ chọn nhà cung cấp API có điều khoản không huấn luyện trên dữ liệu khách (điều khoản cần kiểm lại trước khi ký). Log hội thoại lưu 90 ngày rồi xoá.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Mình báo trước 30 ngày. Trung tâm tải toàn bộ hội thoại và bảng thông tin dưới dạng file CSV, sau đó mình xoá dữ liệu và gửi xác nhận. Zalo OA và fanpage vẫn thuộc trung tâm, nên không mất kênh liên lạc với phụ huynh.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Bùi Anh Dũng lập bộ eval cho trợ lý tư vấn theo cách làm ở Day 21 (bài Day 21 là trợ lý đặt vé, không dùng lại số), hạn 31/12/2026 |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Bùi Anh Dũng viết bảng rủi ro và quyền dừng, hạn 31/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Bùi Anh Dũng viết luật dừng và cách rút lại, hạn 31/12/2026 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | File 3-cost-price.xlsx: chi phí 1.821đ mỗi cuộc, biên 68,6%, ngưỡng containment 54,9% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Bùi Anh Dũng dựng dashboard containment và lịch học thử, hạn 31/12/2026 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Bản mẫu 4 con số ở mục báo cáo tháng bên dưới |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền (như BIVA: vé, tiền, xếp hạng so với nhân viên), không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số cuộc tư vấn trợ lý trả lời xong | 2.100 cuộc | Phụ huynh được trả lời ngay trong tối |
| Lịch học thử được đặt | 180 lịch | Đầu vào trực tiếp của tuyển sinh |
| Học viên đăng ký sau học thử | Khoảng 54 học viên, 324 triệu học phí (chưa chứng minh được là nhờ AI) | Là doanh thu của trung tâm |
| Phí trợ lý so với lương ca tối | 12,18 triệu so với 18 triệu (chưa tính công xử lý 900 ca chuyển) | So được với khoản đang chi |
