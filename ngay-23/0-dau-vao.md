# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | — | Ước lượng chi phí mô hình, hạ tầng, giờ duyệt của tổng đài và giá trị mỗi lượt xử lý đơn vé ở NV3 mục B; để mức tự tin thấp (0,5) cho giả định kinh tế ở NV2 và đưa việc đo chi phí vận hành thực tế vào tầng Bây giờ. |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | [ngay-21/1-task.md](https://github.com/nguyenquanghuy091204/K5-Track1-Day21-2A202603768-NguyenQuangHuy/blob/main/ngay-21/1-task.md) — đặc tả 9 trường output (8 trường trích xuất + reply tối đa 2 câu), 4 tuyến 8 khung giờ cố định, 4 luật cấm và 6 ca biên | Dùng làm nguồn xây dựng danh sách việc theo giả thuyết ở NV1 và định nghĩa phạm vi hoạt động Mức 0–1 ở NV3. |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | [ngay-21/4-analysis.md](https://github.com/nguyenquanghuy091204/K5-Track1-Day21-2A202603768-NguyenQuangHuy/blob/main/ngay-21/4-analysis.md) và [ngay-21/5-decision.md](https://github.com/nguyenquanghuy091204/K5-Track1-Day21-2A202603768-NguyenQuangHuy/blob/main/ngay-21/5-decision.md) — v1 đạt 11/24 ca (45,8%), điểm reply 1,25/2,00, 0 lỗi nghiêm trọng; v2 đạt 24/24 ca (100%), điểm reply 2,00/2,00, 0 lỗi nghiêm trọng, 0 ca thụt lùi → Ship | Dùng làm căn cứ chấm mức tự tin ở NV2, đối chiếu điểm xuất phát cho cổng đánh giá NV3 và phân tích lỗi lịch chạy cho khám nghiệm trước ở NV4. |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Có | [ngay-21/2-dataset.csv](https://github.com/nguyenquanghuy091204/K5-Track1-Day21-2A202603768-NguyenQuangHuy/blob/main/ngay-21/2-dataset.csv) (Dataset v1.1 gồm 26 ca phủ 6 nhóm) và [ngay-21/3-rubric.md](https://github.com/nguyenquanghuy091204/K5-Track1-Day21-2A202603768-NguyenQuangHuy/blob/main/ngay-21/3-rubric.md) (Quality bar: all_fields_ok ≥ 85%, case_pass ≥ 85%, judge_score ≥ 1,50/2,00, critical = 0; hiệu chuẩn Judge đạt 7/8 = 87,5%) | Dùng làm cơ sở cho cổng đánh giá NV3; do bộ đề hiện mới có 26 ca (dưới 200 ca) nên bổ sung việc mở rộng bộ đề chuẩn lên ≥ 200 ca từ hội thoại Zalo thật vào NV1 và tầng Bây giờ. |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | — | Thêm việc chìm "Phân loại rủi ro AI (Luật AI Điều 9), thông báo khách đang tương tác với AI từ Mức 0 (Điều 11) và bảo vệ dữ liệu cá nhân (SĐT, họ tên khách)" vào danh sách việc NV1 và tầng Bây giờ (phải xong trước khi lên Mức 2). |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | — | Dùng lịch rà soát 30/60/90 và rà soát theo sự kiện ở NV4 (ngay-23/4-ra-soat.md); không cần thêm việc mới. |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số yêu cầu đặt vé và hỏi lịch của hành khách qua Zalo được trích xuất đúng thông tin và phản hồi an toàn trong ≤ 2 phút mỗi tuần (đơn vị: lượt yêu cầu/tuần).
- Chỉ số đầu vào 1: Tỷ lệ tin nhắn được AI trích xuất khớp đủ 8/8 trường có cấu trúc (`all_fields_ok`, %) trên bộ đề chuẩn và mẫu hội thoại Zalo thật.
- Chỉ số đầu vào 2: Tỷ lệ tin nhắn AI xử lý không cần nhân viên tổng đài sửa lại trước khi gửi khách (%).
- Chỉ số đầu vào 3: Số ca mắc lỗi nghiêm trọng khẳng định đã đặt/đã giữ chỗ/thành công khi nhân viên chưa xác nhận (`critical`, ca/tuần) và điểm chất lượng câu trả lời trung bình (`judge_score`, thang 0–2).
