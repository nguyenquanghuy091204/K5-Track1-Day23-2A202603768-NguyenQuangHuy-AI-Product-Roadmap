# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Thử nghiệm trợ lý AI đặt vé Zalo (`app-v2`) cho 1 ca trực Nhà xe Đồng Hành ở Mức 0–1 để tự xử lý ≥ 30% tin nhắn, tổng đài sửa < 15%, 0 lỗi nghiêm trọng; ngày 90 quyết định mở rộng Mức 2 đạt biên 76%. |
| 2. Ba việc chính | Bây giờ (0–3 tháng): chạy `app-v2` Mức 0→1, mở bộ đề ≥ 200 ca và hoàn tất phân loại rủi ro. Tiếp theo (3–6 tháng): kết nối kho ghế giữ chỗ tạm (Mức 2, biên 76%). Sau này (6–12 tháng): thử chốt đơn QR (Mức 3) khi Mức 2 giữ biên ≥ 60%. |
| 3. Cần gì | Ngân sách thử tối đa 15 triệu đ trong 3 tháng (~1.500 lượt/tháng); 1 kỹ sư AI, 1 quản lý sản phẩm và 2 tổng đài viên duyệt mẫu (~4 giờ/tuần); dữ liệu 200 ca Zalo đã ẩn danh và bảng 4 tuyến 8 khung giờ cập nhật tự động. |
| 4. Rủi ro lớn nhất | AI vi phạm từ khóa cấm (khẳng định đã đặt/giữ chỗ) hoặc nhận sai giờ chạy gây lỡ chuyến. Kiểm chứng sớm bằng bộ đề ≥ 200 ca trước ngày 30, bộ lọc regex cứng, và dừng ngay lùi Mức 0 nếu có ≥ 1 ca `critical`. |
| 5. Khi nào xem lại | Rà soát định kỳ ngày 30 (bộ đề ≥ 200 ca), ngày 60 (cổng Mức 1, báo sớm nếu trễ) và ngày 90 (quyết định lên Mức 2 hoặc dừng); rà soát ngay khi có mô hình mới, giá API tăng > 25%, nền tảng ra bot tương tự hoặc quy định mới. |

## B · Slide

- Link hoặc file slide: [Slide lộ trình lãnh đạo](slide-lanh-dao.pdf)

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Tầng Bây giờ bàn giao Mức 0, bộ đề ≥ 200 ca và hồ sơ tuân thủ vào ngày 60, hoàn tất thử nghiệm Mức 1 vào ngày 90. Tầng Tiếp theo (Mức 2 giữ chỗ tạm) chưa hứa ngày giao mà cam kết ngày 90 ra quyết định mở rộng nếu đạt đủ cổng Mức 1 (`all_fields_ok` ≥ 90%, tổng đài sửa < 15%, `critical` = 0 trên ≥ 500 hội thoại). Tầng Sau này (Mức 3 chốt đơn QR) chỉ triển khai khi Mức 2 giữ được biên ≥ 60% và tỷ lệ khiếu nại < 0,5%. |
| Nếu sai thì sao? | Dự án có điều kiện dừng rõ ràng: nếu vào ngày 90 có ≥ 1 ca `critical`, hoặc tổng đài phải sửa > 20%, hoặc AI tự xử lý < 20% trên ≥ 500 hội thoại thì dừng mở rộng, lùi ngay về Mức 0 để rà lại prompt và lịch chạy. Nếu có dấu hiệu không đạt cổng, em báo trước ngay ở mốc rà soát ngày 60; nhờ giới hạn thử nghiệm 1 ca trực (~1.500 lượt/tháng), tổng ngân sách và mức lỗ tối đa được khóa cứng ở 15 triệu đ (gồm ~9,8 triệu đ vận hành Mức 0 và ~5,2 triệu đ dựng bộ đề, tuân thủ). |
