# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất Thử nghiệm nhỏ dự án nội bộ EV-PromoAI trong 3 tháng trên 4 đơn vị vùng (Hà Nội, Nội Bài, TP.HCM, Đà Nẵng) với mức phân bổ nội bộ kết hợp 6.000.000 đồng/đơn vị/tháng (gồm 1.000 lượt, vượt hạn mức 4.200 đồng/việc), vì kịch bản cơ sở đạt NPV +617,3 triệu đồng (LTV ÷ CAC = 10,1 lần; hiệu quả nội bộ trang 6 đạt NPV +524,6 triệu đồng) nhưng kịch bản xấu hết tiền ở tháng 9 nên cần kiểm chứng thực địa trước khi mở rộng.

- **Điều kiện mở rộng toàn mạng:** Thí nghiệm đảo chiều Switchback A/B 3 tháng chứng minh cắt giảm `>= 3%` lãng phí quỹ khuyến mãi `205 triệu/ngày` (`>= 180 triệu/tháng` theo trang 6) và doanh thu phân bổ bình quân `>= 8.965.480 đ/đơn vị/tháng`.
- **Kế hoạch cắt giảm nếu rơi kịch bản xấu:** Từ tháng 4 thu hẹp giữ 2 trung tâm vùng lớn (Hà Nội, TP.HCM), hoãn tuyển và cắt giảm `30%` chi phí cố định xuống `105 triệu/tháng` để tránh cạn ngân sách ở tháng 9.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 1.251 đồng (gọi AI 51 đ, kiểm tra HITL 750 đ, hạ tầng/eval/tuân thủ 450 đ; phần chìm 2.373,4%) | Sheet 1, B24 |
| Biên lợi nhuận gộp | 77,5% (thường 83,3%, vùng lớn gói kết hợp 73,1%; gói không giới hạn tụt còn 16,6%) | Sheet 4, C7 |
| LTV ÷ CAC | 10,1 lần (LTV trên lợi nhuận gộp 151,6 triệu ÷ CAC 15,0 triệu; gắn bó 20,0 tháng) | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,9 lần (LTV 64,8 triệu ÷ CAC 22,5 triệu; churn 8%/tháng → ở lại 12,5 tháng) | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 2,0 tháng (hoàn vốn dự án: tháng 20; hiệu quả nội bộ trang 6: 12,1 tháng) | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 4,3 tháng (dự án chưa hoàn vốn trong 24 tháng) | Sheet 4, D12 |
| NPV 24 tháng | 617,3 triệu đồng (IRR 52,1%/năm; tiền mặt thấp nhất +650,0 triệu; trang 6 nội bộ NPV +524,6 triệu) | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -3.147,7 triệu đồng (tiền mặt thấp nhất -1.494,1 triệu; trang 6 xấu NPV -4.587,1 triệu) | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 9 (kịch bản cơ sở và lạc quan: không hết tiền trong 24 tháng) | Sheet 5, D47 |

Nguồn dữ liệu: dự án nhóm EV-PromoAI (Team P-052) — `specs/PRD.md`, `eval/results/model_arena_report.md`, `eval/results/omni_eval_v7_live_report.md`, `specs/ECONOMIC_BENCHMARK_EVIDENCE_T3_3.md` và trang `9_Số tham khảo`.

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất (Sheet 5, B66):** `Doanh thu bình quân giảm` — giảm `20%` làm NPV 24 tháng giảm `1.482,3 triệu` (xuống `-865,0 triệu`); nếu nhóm trung tâm vùng lớn (`57,1%` doanh thu, đang ở mức `74,4%` lương 1 chuyên viên) từ chối phí vượt hạn mức và bỏ đi (dòng 68), NPV tụt xuống `-1.337,5 triệu` (`-1.954,7 triệu`). Ngoài ra, nếu thí nghiệm Switchback A/B không chứng minh được hiệu quả giảm lãng phí khuyến mãi (trang 6 xấu `D9 = 0`), dự án không hoàn vốn (`NPV -4.587,1 triệu`, `Dừng`).
- **Luật xử lý (NẾU – TRONG – THÌ – KHÔNG THÌ):** NẾU doanh thu phân bổ bình quân dưới 8.965.480 đ/tháng hoặc biên gộp dưới 69,2% TRONG 2 tháng liên tiếp trên tối thiểu 4 đơn vị, THÌ tạm dừng mở rộng tỉnh mới, kiểm định lại Switchback A/B và chỉnh hạn mức gói; KHÔNG THÌ không hạ phí vượt dưới giá sàn 3.752 đ/việc hay mở gói không giới hạn (vốn đẩy tiền AI/doanh thu vùng lớn lên 83,4% mức nguy).
- **6 mức cảnh báo theo dõi hằng tuần (Sheet 5, dòng 72–77):** Doanh thu bình quân `< 8.965.480 đ`, biên gộp `< 69,2%`, CAC `> 21.696.821 đ`, đơn vị mới tháng đầu `< 3,4` (tối thiểu `4`), định phí `> 179.928.404 đ/tháng`, trần chia đối tác `> 8,3%` (cảnh báo đáng lo khi còn cách ngưỡng nguy `< 10%`). **Phụ trách:** Trưởng dự án AI và Trưởng nhóm Revenue Ops.
- **Giả định cần đo tiếp ngay sau buổi:** Mức giảm lãng phí quỹ khuyến mãi thực tế (`>= 3%`, tương đương `>= 180 triệu/tháng`) qua Switchback A/B 3 tháng trên 4 đơn vị thí điểm.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
