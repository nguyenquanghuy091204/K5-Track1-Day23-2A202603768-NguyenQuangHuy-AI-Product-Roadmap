# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Bộ đề chuẩn đạt ≥ 200 ca (2 người chấm khớp ≥ 90%), `all_fields_ok` trên mẫu Zalo thật ≥ 85%, `critical` = 0, thông báo tương tác AI đạt 100% | Đạt ngưỡng thì mở rộng thử Mức 0 sang toàn bộ ca trực thí điểm; chưa đạt thì sửa prompt và bổ sung ca lỗi trước khi mở | Trưởng nhóm sản phẩm và Quản lý tổng đài |
| Ngày 60 | Thời gian xử lý tin giảm ≥ 40% (phản hồi ≤ 2 phút), tỷ lệ tổng đài phải sửa < 15%, `all_fields_ok` ≥ 90%, `judge_score` ≥ 1,50/2,00, `critical` = 0 trên ≥ 500 hội thoại, đã hoàn tất phân loại rủi ro (Điều 9) | Đạt cổng thì bật Mức 1 (tự trả lời `hoi_lich`/`ngoai_pham_vi`); chưa đạt thì giữ Mức 0 và báo trước lãnh đạo nguy cơ trễ mốc ngày 90 | Trưởng nhóm sản phẩm và Quản lý tổng đài |
| Ngày 90 | AI tự xử lý ≥ 30% tin nhắn, đúng lịch chạy ≥ 98%, biên Mức 1 ≥ 55%, `critical` = 0, tổng đài sửa < 15% | Đi tiếp sang tầng Tiếp theo (Mức 2) / Sửa prompt và gia hạn thử 30 ngày / Đổi hướng hoặc dừng mở rộng và lùi về Mức 0 | Giám đốc vận hành Nhà xe Đồng Hành và Trưởng nhóm sản phẩm |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề hồi quy ≥ 200 ca (`all_fields_ok` ≥ 95%, `critical` = 0), tính lại chi phí mỗi việc (ngưỡng lệch > 15%) và kiểm lại rủi ro bị nuốt trong 5 ngày | Chuyển sang mô hình mới nếu đạt bộ đề và giữ biên ≥ 60%; cập nhật bảng lộ trình và theo dõi khiếu nại 14 ngày | Kỹ sư AI và Trưởng nhóm sản phẩm |
| Giá mô hình thay đổi | Chi phí mô hình tăng > 25% hoặc làm biên Mức 2 giảm xuống dưới 60% (hiện 76%) | Tối ưu prompt rút gọn token, chuyển mô hình nhẹ hơn cho nhóm `hoi_lich` (chạy lại bộ đề) hoặc điều chỉnh lộ trình lên Mức 2 | Trưởng nhóm sản phẩm và Bộ phận vận hành |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Zalo OA hoặc nền tảng đặt vé ra bot miễn phí đáp ứng ≥ 80% nhu cầu đặt vé cơ bản với tỷ lệ sai < 2% | Bỏ việc bị nuốt (hỏi đáp chung, tóm tắt cuối ngày), chuyển sang Mua/tích hợp sẵn và tập trung nguồn lực vào kho ghế riêng | Giám đốc vận hành và Trưởng nhóm sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Văn bản mới của Luật AI hoặc quy định bảo vệ dữ liệu cá nhân (NĐ 356/2025) có hạn hiệu lực trong ≤ 90 ngày, hoặc tỷ lệ ẩn danh log < 100% | Đẩy việc tuân thủ thành hạn cứng ưu tiên số 1 ở tầng Bây giờ; tạm lùi 1 mức tự động nếu chưa đủ bằng chứng tuân thủ trước hạn | Bộ phận pháp chế/vận hành và Trưởng nhóm sản phẩm |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | AI vi phạm từ khóa cấm, khẳng định "đã đặt/đã giữ chỗ" khi tổng đài chưa xác nhận (như nhóm ca `adversarial` `A06`, `A26` ở Day 21) khiến hành khách lỡ chuyến và mất hoàn toàn niềm tin | Điều kiện dừng | Bảng ba tầng (`3-lo-trinh-ba-tang.md`), dòng 8 tầng Bây giờ (`critical` ≥ 1 vào ngày 90 thì dừng mở rộng và lùi về Mức 0) và cổng Mức 1–3 ở `2-muc-tu-dong.md` |
| 2 | Lịch chạy 4 tuyến thay đổi theo mùa lễ Tết không được cập nhật đồng bộ vào prompt khiến AI chấp nhận giờ không tồn tại (như lỗi `A04`, `A16`, `A17` ở Day 21) | Việc tầng Bây giờ | Bảng ba tầng (`3-lo-trinh-ba-tang.md`), dòng 1 và dòng 6 tầng Bây giờ (mở rộng bộ đề ≥ 200 ca Zalo thật và bảng 4 tuyến 8 khung giờ cập nhật tự động) |
| 3 | Mô hình nền bị ngừng hỗ trợ, giá API tăng đột biến hoặc Zalo OA ra bot đặt vé miễn phí khiến biên lợi nhuận tụt dưới 60% | Rủi ro theo dõi | Lịch rà soát (`4-ra-soat.md`), Bảng A dòng 4, 5, 6 (rà soát theo sự kiện khi có mô hình mới, giá mô hình đổi, đối thủ/nền tảng ra tính năng tương tự) |
