# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821đ | cost, B40 |
| Giá sàn (3 ×) | 5.462đ mỗi cuộc | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000đ mỗi cuộc (theo nhân công, 12,6 triệu/tháng) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.800đ mỗi cuộc | price, B6 |
| Biên lãi gộp | 68,6% | price, B21 |
| Ngưỡng sống còn | 54,9% | price, B34 |
| Eval hiện tại | 70% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): tư vấn viên của trung tâm tự xử lý ca chuyển người, nên chi phí của mình chỉ gồm phần QA nội bộ, không gồm 900 cuộc chuyển mỗi tháng.

## Giá trần: chọn cách nào

- Lý do chọn: theo nhân công trần là 9 đến 12,6 triệu/tháng, theo giá trị là 32,4 đến 81 triệu/tháng; chọn theo nhân công vì chủ trung tâm tự kiểm được bằng bảng lương, còn học phí từ lịch học thử khó chứng minh là nhờ AI.

## Ngưỡng sống còn

- Một câu: containment phải đạt ít nhất 54,9% để giữ biên 60%, số hiện tại là 70% (giả định theo đề) nên còn dư khoảng 15 điểm; nếu chạy thật tụt dưới ngưỡng, việc đầu tiên là tăng containment bằng cách bổ sung bảng học phí, lịch học và xem lại ca chuyển người mỗi tuần.
