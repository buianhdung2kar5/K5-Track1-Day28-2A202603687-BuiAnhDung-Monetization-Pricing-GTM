# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Log hội thoại cho biết cuộc nào trợ lý tự làm xong. Chưa chứng minh được phụ huynh đăng ký học là nhờ AI, điều kiện 24 giờ chưa đo thật |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | Trợ lý tự xong 70% số cuộc, 30% phải chuyển tư vấn viên (containment giả định theo đề bài A) |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. AI hay bịa giá của sản phẩm khác. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Fin AI Agent | Trợ lý AI trả lời khách hàng | Mỗi kết quả (outcome), gồm cả khi khách không hỏi thêm | 0,99 USD/kết quả, tối thiểu 49 USD/tháng gồm 50 kết quả | https://fin.ai/pricing | 15/12/2026 |
| Fchat (gói Chatbot) | Chatbot trả lời trên Facebook, Zalo, website | Gói tháng cố định, giới hạn 5.000 khách hàng | 299.000đ/tháng | https://fchat.vn/price | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Hybrid, đếm số cuộc hội thoại tư vấn hoàn thành, có phí nền mỗi tháng và tính thêm từng cuộc khi vượt hạn mức.
2. Attribution và autonomy, bằng chứng: cả hai ở mức trung bình; bằng chứng là log hội thoại và containment 70% của đề bài A.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: không tính theo lịch học thử vì chưa chứng minh được là nhờ AI; có phí nền vì trung tâm quen trả cố định hằng tháng, như với Fchat (giả định, chưa khảo sát).

## Nếu chọn hybrid

- Phần nền cố định mua được: hạn mức 1.200 cuộc hội thoại hoàn thành mỗi tháng.
